# Search profile and space rules Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The collector records the Search profile and space of each Search sample, and rules can match a profile, or a profile and a space, with no dependence on file order.

**Architecture:** Two new nullable `samples` columns (schema 5) written by the Swift collector from one extra Apple Event per Search fetch. The Go brain reads them, and its matcher gets a second pass for profile rules that runs only when no other rule matched.

**Tech Stack:** Swift (collector, `swiftc`, SQLite C API), Go (brain, BurntSushi/toml, system libsqlite3).

**Spec:** `docs/superpowers/specs/2026-12-02-search-profile-space-rules-design.md` (owner-approved). Read it first.

**Paths:** relative to the worktree root. In Bash, write them as absolute paths (`$R/brain/test.sh` with `R` set to the root); do not start a command with `cd`.

## Global Constraints

- Public repo: no real person, client, profile or space names in code, tests, fixtures or commits. Use made-up names (`Work`, `Clients`, `Home`).
- `schema_version` is `"5"` in `collector/schema.sql`, `brain/internal/db/testschema.sql` and `db.SchemaVersion`.
- New columns: `space TEXT`, `profile TEXT`, after `call_app`. NULL unless a Search sample carries a URL; an empty name is NULL.
- Names match exactly and case-sensitively.
- A rules file without `profile` or `space` books exactly as today.
- Never run `collector/build.sh`, `brain/build.sh` without an output path, `launchctl`, or anything that touches `~/Applications`, `~/.local/bin`, `~/.config/stint` or the live database. Deploy waits for the owner's yes.
- Load the `core:test-audit` skill before writing or changing a test.
- Code comments: none by default; only a non-obvious why.
- Commits on `feature/search-space`, conventional messages, ending with the session's attribution lines.

## Review Focus

1. A profile rule that sits above site rules in the file never matches a non-Search sample and never beats a site rule (Task 3 test `TestProfileRuleNeverShadowsSiteRules`).
2. A Search sample with NULL profile (private tab, small window, old sample) matches no profile rule (Task 3 test `TestProfileRules` case "no profile").
3. A version-4 database with rows migrates once: rows kept, new columns NULL, `Schema.sql` applies after, the brain reads old rows with empty names (Task 4 migration test, Task 1 round-trip test).
4. A space with the same name as its profile, and names that differ only in case or spaces, match only their exact field (Task 3 test cases "space equals profile name", "case differs").
5. A failed name read keeps the URL, so site rules still match (Task 4 parse test "name error keeps url").

---

### Task 1: Brain reads the new columns

**Files:**
- Modify: `brain/internal/db/db.go` (`SchemaVersion`), `brain/internal/db/samples.go` (`sampleColumns`, `InsertSample`, `scanSamples`), `brain/internal/db/testschema.sql`, `brain/internal/attribute/types.go` (`Sample`), `collector/PureTests.swift` (version expectations)
- Modify: `collector/schema.sql` (columns, version, contract comment, per spec §Collector first bullet)
- Test: `brain/internal/db/db_test.go`

**Interfaces:**
- Produces: `attribute.Sample` gains `Space string` and `Profile string` ("" = NULL), after `CallApp`. `db.SchemaVersion = "5"`.

- [ ] **Step 1:** Edit `collector/schema.sql`: add `space TEXT,` and `profile TEXT` after `call_app` in `CREATE TABLE samples`; set the version to `'5'` in the comment and the INSERT; add one contract line under `samples.call_app`: `samples.space / samples.profile : the front Search window's space and profile names, set only on Search samples that carry a URL; NULL otherwise.`
- [ ] **Step 2:** Rebuild `testschema.sql` as its current header (every line above `-- stint schema, owned by the collector.`) plus a byte-for-byte copy of `collector/schema.sql`. Check: `diff <(sed -n '/^-- stint schema, owned by the collector/,$p' $R/brain/internal/db/testschema.sql) $R/collector/schema.sql` prints nothing.
- [ ] **Step 3: Write the failing test** `TestSamplesSpaceProfileRoundTrip` in `db_test.go`: insert one sample with `Space: "Clients", Profile: "Work"` and one with both empty; `ReadSamples` returns them with the same values (`""` for the second).
- [ ] **Step 4:** Run `zsh brain/test.sh ./internal/db/...`. Expected: FAIL (unknown field / schema version).
- [ ] **Step 5:** Implement: `SchemaVersion = "5"`; `sampleColumns` appends `COALESCE(space,''), COALESCE(profile,'')`; `scanSamples` scans them into `Space`, `Profile`; `InsertSample` binds `nullIfEmpty(s.Space), nullIfEmpty(s.Profile)`.
- [ ] **Step 6:** Move the existing version tests to schema 5: in `collector/PureTests.swift`, the two `schema_version` expectations become `"5"`; in `brain/internal/db/db_test.go`, `TestSchemaVersionCheck` uses `"6"` as its unknown version, and `TestCheckSchemaRefusesVersion3` becomes a test that refuses `"4"` and accepts `"5"`; in `brain/cmd/stint/main_test.go`, `TestRunRefusesUnknownSchemaButRecordsHealth` uses `"6"`.
- [ ] **Step 7:** Run `zsh brain/test.sh ./...` and `zsh collector/test.sh`. Expected: PASS, all packages and all checks.
- [ ] **Step 8:** Commit `feat(schema): samples.space and samples.profile, schema_version 5`.

### Task 2: Rule keys and validation

**Files:**
- Modify: `brain/internal/config/config.go` (`Rule`, `validate`)
- Test: `brain/internal/config/config_test.go`

**Interfaces:**
- Produces: `config.Rule` gains `Profile string \`toml:"profile"\`` and `Space string \`toml:"space"\``.

- [ ] **Step 1: Write the failing tests.** Add to the `TestParseErrors` table (append rules to `valid` as the other cases do):
  - space without profile → `rules[2]: space needs profile`
  - profile with `app = "x"` (and, as separate cases, `url_regex`, `title_regex`, `cwd_prefix`) → `rules[2]: a profile rule cannot also have app, title_regex, url_regex or cwd_prefix`
  - two undated rules with `profile = "Work"` → `rules[2] and rules[3]: same profile and space can match the same day; give them from/until days that do not overlap`
  - two dated rules, same profile and space, windows `2026-11-01..2026-11-10` and `2026-11-10..2026-11-20` → same tie error

  New test `TestProfileRulesThatLoad`: these parse without error: a rule with only `profile`; `profile` + `space` + `subproject` + `from`; an undated and a dated rule with the same profile (dated wins at match time); two rules with the same profile and different spaces; two dated rules with the same names on `2026-11-01..2026-11-09` and `2026-11-10..2026-11-20`.
- [ ] **Step 2:** Run `zsh brain/test.sh ./internal/config/...`. Expected: FAIL.
- [ ] **Step 3:** Implement in `validate`, in this order per rule: "space needs profile" first, then the "needs at least one" check, which also accepts `Profile` and its message becomes `needs at least one of app, title_regex, url_regex, cwd_prefix, profile`; the two per-rule checks above; after the loop, a pairwise check over rules with `Profile != ""` and equal `Profile` and `Space`: a tie when both have no window, or both have one and they overlap (`Start`/`End` already derived; zero means unbounded). The dated-undated pair is not a tie.
- [ ] **Step 4:** Run `zsh brain/test.sh ./...`. Expected: PASS (the existing "a date window is not a condition" case still matches `rules[2]: needs at least one`).
- [ ] **Step 5:** Commit `feat(config): profile and space rule keys`.

### Task 3: Matching

**Files:**
- Modify: `brain/internal/rules/rules.go` (`Fields`, `Match`), `brain/internal/attribute/types.go` (`fields` → exported), `brain/internal/attribute/attribute.go` (call sites), `brain/cmd/stint/explain.go` (Fields built from the helper)
- Test: `brain/internal/rules/rules_test.go`

**Interfaces:**
- Consumes: `config.Rule.Profile`, `.Space` (Task 2); `attribute.Sample.Space`, `.Profile` (Task 1).
- Produces: `rules.Fields` gains `Profile string`, `Space string`. `attribute.RuleFields(s Sample) rules.Fields` replaces the unexported `fields`, and `explain.go` uses it.

- [ ] **Step 1: Write the failing tests.** `TestProfileRules` uses its own TOML with projects `work`, `clients`, `home` and these rules, in this file order:
  0. `project = "work"`, `profile = "Work"`
  1. `project = "clients"`, `subproject = "acme"`, `profile = "Work"`, `space = "Clients"`
  2. `project = "work"`, `subproject = "main"`, `profile = "Work"`, `space = "Work"`
  3. `project = "home"`, `profile = "Home"` (undated)
  4. `project = "clients"`, `profile = "Home"`, `from = "2026-11-01"`, `until = "2026-11-30"`
  5. `project = "home"`, `url_regex = 'bank\.example'` (a site rule, last in the file)

  Table cases:
  - "profile only": Profile `Work`, Space `Docs` → `work`, the profile rule's index
  - "profile and space beats profile": Profile `Work`, Space `Clients` → `clients` sub `acme`
  - "site rule wins": URL `https://bank.example/`, Profile `Work`, Space `Clients` → `home`, rule 5 (below every profile rule)
  - "no profile": Profile `""`, Space `""`, any URL without a site rule → no match
  - "space equals profile name": Profile `Work`, Space `Work` → `work` sub `main`
  - "case differs": Profile `work` → no match
  - "dated beats undated": Profile `Home`, TS inside November 2026 → `clients`; TS in December 2026 → `home`

  `TestProfileRuleNeverShadowsSiteRules`: a file whose first rule is `profile = "Work"` and whose second is `app = "com.example.editor"`: a sample `App: "com.example.editor"` with `Profile: "Work"` matches rule 1; the same sample with no profile matches rule 1; a Search sample with Profile `Work` and a URL the site rules do not cover matches rule 0.
  `TestNoProfileKeysUnchanged`: every case of the existing `TestMatchTable` gives the same result when its `Fields` also carry `Profile: "Work", Space: "Clients"` (the shared `rulesTOML` has no profile rules).
- [ ] **Step 2:** Run `zsh brain/test.sh ./internal/rules/...`. Expected: FAIL.
- [ ] **Step 3:** Implement `Match`: pass 1 is today's loop, skipping rules with `Profile != ""`; when it finds nothing, pass 2 keeps rules with `Profile != ""`, `Profile == f.Profile`, `f.Profile != ""`, `Space == "" || Space == f.Space`, and a window that holds `f.TS`, and returns the best by (has space, has a window). `Subproject` is the rule's fixed one.
- [ ] **Step 4:** Rename `fields` to `RuleFields` (adds `Profile`, `Space`), update its callers, and make `explain.go` call it instead of building `rules.Fields` itself.
- [ ] **Step 5:** Run `zsh brain/test.sh ./...`. Expected: PASS.
- [ ] **Step 6:** Commit `feat(rules): profile and space rules, after site rules and order-free`.

### Task 4: Collector schema, migration and pure helpers

**Files:**
- Modify: `collector/Pure.swift` (`Sample`, `writeKind`, `sampleJSON`, new helpers)
- Test: `collector/PureTests.swift`

**Interfaces:**
- Consumes: `collector/schema.sql` from Task 1.
- Produces:
  - `Sample` gains `var space: String? = nil` and `var profile: String? = nil` after `callApp` (defaults keep every existing initializer call compiling).
  - `struct BrowserRead: Equatable { var url: String; var space: String?; var profile: String? }`
  - `Pure.samplesColumnsSQL = "SELECT name FROM pragma_table_info('samples')"`: one column, the names; used by the test below and by `Store.open`.
  - `Pure.samplesV5Migration(columns: [String]) -> String?`: `columns` are the names that query returns. Returns nil for an empty list (no table yet: `CREATE TABLE` makes the columns) or when both exist; otherwise one `ALTER TABLE samples ADD COLUMN <name> TEXT;` per missing column, `space` first.
  - `Pure.searchFieldSeparator: Character = "\u{1F}"`, and `Pure.parseSearchRead(_ raw: String) -> (read: BrowserRead, nameError: String?)?`: `raw` is four fields `url␟space␟profile␟nameError`; nil when there are not exactly four fields or the URL is empty; empty or whitespace-only names and an empty `nameError` become nil.

- [ ] **Step 1: Write the failing tests** (in `PureTests`' existing `expect` style):
  - `writeKind`: a change of `space` alone, and of `profile` alone → `"sample"`; same names → nil.
  - `sampleJSON` includes `"space"` and `"profile"` (null when nil): update the existing "dump JSON shape" expectation to the new sorted-key string.
  - `parseSearchRead`: `"https://a.example/␟Clients␟Work␟"` → url, `Clients`, `Work`, no error; "name error keeps url": `"https://a.example/␟␟␟-1728:Can't get"` → url kept, nil names, error `-1728:Can't get`; `"https://a.example/␟ ␟Work␟"` → space nil; `"␟Clients␟Work␟"` → nil; `"https://a.example/"` → nil.
  - Migration, on an in-memory database: `samplesV5Migration(columns: [])` → nil; create a version-4 `samples` table (today's columns) with one row, run the returned SQL, then `Schema.sql`; the row survives with NULL `space` and `profile`; `samplesV5Migration` over the names from `samplesColumnsSQL` → nil on this second open.
- [ ] **Step 2:** Run `zsh collector/test.sh`. Expected: compile error or failed checks.
- [ ] **Step 3:** Implement the interfaces above.
- [ ] **Step 4:** Run `zsh collector/test.sh`. Expected: `N/N checks passed`.
- [ ] **Step 5:** Commit `feat(collector): space and profile in the sample model, schema 5 migration`.

### Task 5: Collector reads and writes the names

**Files:**
- Modify: `collector/main.swift` (`Store.open`, `insertRow`, `BrowserURL`, `Collector.sample`), `collector/Info.plist` (`NSAppleEventsUsageDescription`)

**Interfaces:**
- Consumes: everything Task 4 produces.

- [ ] **Step 1:** `Store.open`: before the calls probe, read the names with `Pure.samplesColumnsSQL` (column 0 of each row), and when `Pure.samplesV5Migration` returns SQL, run it; any failure goes through the existing `migrateError` path. The INSERT gets `space, profile` as parameters 9 and 10, bound with `bindText`.
- [ ] **Step 2:** `BrowserURL`: `latest` holds `(read: BrowserRead, fetchedAt: Date)`; `Outcome.url(String)` becomes `.read(BrowserRead)`; `url(for:)` becomes `read(for:) -> BrowserRead?` with the same TTL and scheduling. For Wavebox and Chrome the script is unchanged and the result becomes `BrowserRead(url:, space: nil, profile: nil)`. For Search the script keeps today's three events, then reads `properties of w` inside its own `try`, takes `«class wSpc»` and `«class wPrf»` (missing value → ""), and returns the four fields joined with `character id 31`; its `on error` returns the URL with empty names and `errNum:errMsg` as the fourth field. In `fetch`, after today's `INCOGNITO` and `ERR:` handling, a Search value goes through `Pure.parseSearchRead`: nil → `.none`, else `.read(read)`. A non-nil `nameError` is logged once per collector run (`log("search names failed: …")`) and starts no backoff. Update the class's "three Apple Events, ~3 s" comments to four and ~4 s.
- [ ] **Step 3:** `Collector.sample()`: for a browser, set `url`, `space`, `profile` from `browser.read(for:)`.
- [ ] **Step 4:** `Info.plist`: the Automation text becomes `stint reads the active tab URL of Wavebox, Chrome and Search, and the profile and space names of Search, to attribute your time to projects. Nothing leaves this Mac.`
- [ ] **Step 5: Compile without installing.** Run:
  ```
  T=$(mktemp -d); zsh $R/collector/gen-schema.sh $T/Schema.swift && swiftc -O -o $T/stint-collector $R/collector/main.swift $R/collector/Pure.swift $T/Schema.swift -framework AppKit -framework CoreAudio -framework IOKit -lsqlite3 && echo OK
  ```
  Expected: `OK` with no new warnings. Then `zsh $R/collector/test.sh` passes. Do not run the script against the live Search: the lead checks it at deploy (spec Rollout step 3).
- [ ] **Step 6:** Commit `feat(collector): record Search's profile and space with each Search sample`.

### Task 6: Explain and docs

**Files:**
- Modify: `brain/cmd/stint/explain.go` (sample lines, `describeRule`), `README.md` (Configuration), `rules.example.toml`
- Test: `brain/cmd/stint/main_test.go`

**Interfaces:**
- Consumes: Tasks 1–3.

- [ ] **Step 1: Write the failing test:** in the existing explain test flow, a Search sample with `Profile: "Work"`, `Space: "Clients"` and a matching profile rule prints `profile` and `space` lines in the existing `"  %-8s %s"` format (`  profile  Work`, `  space    Clients`) and `matches  rule N: project=… profile=Work space=Clients`.
- [ ] **Step 2:** Run `zsh brain/test.sh ./cmd/...`. Expected: FAIL.
- [ ] **Step 3:** Implement: the explain field list gets `{"profile", s.Profile}`, `{"space", s.Space}` after `url`; `describeRule` adds ` profile=` and ` space=` after `cwd_prefix`.
- [ ] **Step 4:** README Configuration: one bullet for `profile` / `space`: Search only; profile rules run after every other rule; profile + space beats profile; a dated rule beats an undated one with the same names, so the "put it above" fix does not apply to profile rules; two rules that can still both match stop every run, and any `stint` command shows the error at once; names are frozen at sample time, so after a rename add a rule for the new name and keep the old one; `stint explain` shows the exact names. `rules.example.toml`: one commented example with made-up names.
- [ ] **Step 5:** Run `zsh brain/test.sh ./...` (the example file still parses). Expected: PASS. Build to a scratch path: `zsh brain/build.sh $(mktemp -d)/stint`. Expected: `built …`.
- [ ] **Step 6:** Commit `feat(brain): explain shows profile and space; docs`.

## After the tasks

- A simplify pass, then a whole-branch code review in a fresh subagent; fixes in one batch.
- Merging `feature/search-space` into `main` and pushing it are the owner's decisions; the push publishes the spec and plan.
- Deploy only with the owner's yes, in the spec's Rollout order.
