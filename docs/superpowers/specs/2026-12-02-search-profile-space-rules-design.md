# Search profile and space rules: design

## Why

Search (`com.officecommun.search`) groups tabs into profiles, and each profile into spaces. Today a Search
sample carries only the title and the URL, so time on a site without a rule is booked by carry-over or left
unattributed. The owner keeps one profile per large client and one space per smaller project inside a shared
profile, so the profile and the space name the project directly.

## Goals

- The collector records the profile and the space of the front Search window with each Search sample.
- A rule can match a profile, or a profile and a space.
- Which profile or space rule wins never depends on where it sits in `rules.toml`.

## Non-goals

- Other browsers (Wavebox, Chrome) do not change.
- The stretch pop-up does not offer "always this space"; its rows stay by host. Possible later.
- No backfill: samples written before the new collector have no profile or space.
- No fix for Search time without a URL (a front window with no current tab, a private tab, an Apple Event
  time-out). The profile and space have the same gaps. Search's small window (a link from another app) gets
  its page, space and profile from an agreed upstream Search change; stint needs no change for it.
- No sub-project taken from the space name. A rule names its sub-project with `subproject`.

## Anti-goal

A rules file without `profile` or `space` keys books exactly as today.

## Owner decisions

1. Record both the profile and the space. A rule can match a profile, or a profile and a space.
2. Store them in two new `samples` columns, not inside the title.
3. A rule with a profile and a space beats a rule with only that profile, wherever each one sits in the file.
4. Site rules win "only if that site has a rule": every rule without `profile` is tried first, in file order,
   as today. Profile rules apply only when none of those matches.

## Lead calls (owner to check)

- `space` needs `profile`. A space name can repeat across profiles (a space can share its profile's name), so
  there are two ranks only: profile + space, then profile alone.
- A profile rule carries only `project`, `subproject`, `from`, `until` besides `profile` and `space`; no `app`,
  `title_regex`, `url_regex` or `cwd_prefix`. This keeps the two tiers apart.
- Names match exactly, case-sensitive, as Search reports them.
- Within one rank, a dated rule beats an undated rule with the same names, so a one-rule correction of past
  days still works. Two rules that can still both match (same rank, same names, both undated, or dated with
  overlapping windows) are a rules-file error that names both rules. A broken rules file stops every run: any
  `stint` command prints the error at once, `brain.err.log` holds it, and the menu bar warns after 30 min.
- `intervals.rule_id` stays the rule's index in the file.

## Design

### Collector

- `schema.sql`: `samples` gets `space TEXT` and `profile TEXT`; `schema_version` becomes `"5"`. The contract
  comment says: set only on Search samples that carry a URL, NULL otherwise; an empty name is stored as NULL.
  The columns go after `call_app`, so a migrated table and a new one have the same column order.
- Migration on open, before `Schema.sql` runs: add each missing column with `ALTER TABLE samples ADD COLUMN`,
  found with `PRAGMA table_info(samples)`, in the same way as the existing calls v4 rebuild. When `samples`
  does not exist yet (a new database), nothing runs and `CREATE TABLE` makes the columns. A failure is a
  `migrate:` error and the store closes.
- Fetch: the URL path stays as today. After it reads the URL, Search's script reads both names with one
  `properties of w` (a live probe returned both), inside its own `try`. Use the raw codes `«class wSpc»` and
  `«class wPrf»`: the word `space` clashes with an AppleScript constant. A failure of that read gives nil
  names, keeps the URL, starts no backoff and is logged once per collector run. Names come only with a URL:
  no current tab or an empty URL gives nil for all three, as today. One cache entry holds the three values
  with the existing 15 s TTL, so they always come from the same moment. Wavebox and Chrome give nil names.
- Apple Events: the worst case goes from three events (about 3 s, `main.swift` comment) to four (about 4 s).
  Update that comment.
- `Sample` gets `space` and `profile`. `writeKind` writes a new row when either changes. The INSERT binds them,
  and `--dump` prints them.
- `Info.plist`: the Automation text also names the profile and space names.

### Brain

- `db`: `SchemaVersion = "5"`; `sampleColumns` and `InsertSample` include both columns; `testschema.sql`
  matches the collector schema.
- `attribute.Sample` and `rules.Fields` get `Space` and `Profile`. Build `Fields` from a sample in one place
  (today `attribute/types.go` and `cmd/stint/explain.go` each build it).
- `config.Rule` gets `profile` and `space` keys, with the validation above. The "needs at least one
  condition" check accepts `profile`.
- `rules.Matcher.Match`:
  1. Rules without `profile`, in file order, first match wins (today's loop, unchanged).
  2. If none matched: rules whose `profile` equals the sample's profile (NULL never matches), whose `space`
     is unset or equals the sample's space, and whose day window holds the sample. A rule with `space` beats
     one without; within a rank, a dated rule beats an undated one. The load-time tie check makes the pick
     unique.
- `stint explain` prints the profile and space of a sample; `describeRule` prints `profile=` and `space=`.
- `README.md` Configuration: the two keys, the two tiers, dated-beats-undated (it replaces "put it above"
  for profile rules), the tie error, names frozen at sample time, and that any `stint` command shows a load
  error at once after an edit. `rules.example.toml`: one commented example with made-up names.

### Consequences

- A learned host rule (the pop-up's "always") is a site rule, so it beats every profile rule in every profile.
- Names are frozen at sample time. After a rename, add a rule for the new name and keep the old one: samples
  taken before keep the old name, also in a recompute, so an edited rule would unbook those days.
- New rules reach back only to the day the new collector started, through `stint recompute --since`.
- Private tabs and the no-URL gaps carry over, as today.

## Rollout

1. After the merge and the owner's yes, the session follows README "Rebuild after a code change": stop,
   rebuild and restart the collector (schema 5), then run `brain/build.sh` at once. Both build scripts
   install, so nothing is built before the yes. One schema-mismatch health push can come between the steps.
2. Only then add profile rules: an old brain rejects the unknown keys and stops every run.
3. Check: `stint explain` on a fresh Search sample shows the profile, the space and the matched rule. This is
   also how the owner reads the exact names before writing a rule.

## Tests

Load the `test-audit` skill before writing them.

- Go: the two tiers and the rank, dated beating undated, NULL names, a site rule beating a profile rule;
  validation (space without profile, mixed conditions, ties); a file without the new keys books as before;
  the columns round-trip through `db`.
- Swift `PureTests`: `writeKind` on a space or profile change; `schema_version` 5; the migration adds the
  columns to a version-4 database once, is a no-op on the next open, and skips a new database; parsing the
  fetch result, including a failed name read that keeps the URL.

## Left to the builder

- How the script packs the three values.
- Error texts.
