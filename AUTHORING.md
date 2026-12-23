# Authoring notes

Notes for people maintaining this tutorial. Learners can ignore this file.

## Branches

- `main` — welcome page and setup. Every part branch is based on it.
- `part-N` — the starting state of part N, with `README.md` replaced by that part's instructions.
- `part-N-solution` — `part-N` plus the finished work. `part-(N+1)` is branched from `part-N-solution`.
- `part-8-ops-lead` — branched from `part-8`: the operations lead migrates the picker to 1.0.1 (km/h). Merged in
  part 8.
- `part-9-ops-lead` — branched from `part-3-solution`, so the pallet mover is still on 1.0.0, in m/s: the operations
  lead adds `goods_in` and `packing` zones to that old copy. Merged in part 9.

`part-8-solution` and `part-9-solution` contain merge commits.

If you change an earlier part, re-create the later branches (including the operations lead's branches) so they still
build on it. Rebuild each solution by following its README with the CLI, so that every output quoted in the README is
real.

## Every part README follows the same shape

1. Scenario example — what's happening in the depot.
2. New ideas — the concepts, in plain words.
3. Steps — each with **Web app**, **AI assistant (MCP)** and **Command line (CLI)** instructions.
4. Checkpoint — a `validate` (or other command) and the result you should see.
5. What you learned, and how to move on.

Web app instructions describe the staging app (staging.omni-clm.com), as tested in December 2026. A step it can't do
says **Not in the web app yet** and names the missing feature; where the app can't create the files a part needs, web
app readers use the solution branch instead. Update these notes, and the matching pages at
omniscient.co.uk/omni/docs/tutorial, when the app gains a feature.

README changes go on `main`, every `part-N` and every `part-N-solution`, but never on `part-8-ops-lead` or
`part-9-ops-lead`: readers merge those, so a README change there would conflict.

## Conventions

- Only YAML and JSON settings files are used, to keep things simple.
- In `omni.yaml` examples and solutions, write each target's `aliases` before its `type`. That is the order
  `omni track` writes, so learners' `git diff part-N-solution` shows only real differences.
- **Every robot file lists its zones A–Z** (`aisles`, `dispatch`, `goods_in`, `packing`). Omni sorts keys A–Z whenever
  it writes a file. If the pallet mover listed `dispatch` before `aisles`, part 5's migration would reorder it, and
  part 9's plain `git merge` would then conflict instead of going quietly wrong, which defeats part 9's point. The
  operations lead's part 9 zones (`goods_in`, `packing`) are inserted before `dispatch`, so git sees a clean
  insertion.

## The depot

| Robot | File | Format | Mistake planted in part 1 (fixed in part 2) |
|-------|------|--------|---------------------------------------------|
| Picker | `robots/picker.yaml` | YAML | a time of `25:00` |
| Shuttle | `robots/shuttle.yaml` | YAML | a zone called `inbound` |
| Pallet Mover | `robots/pallet_mover.json` | JSON | a speed of `4` in the aisles (meant `1.0`) |
| Sorter | `robots/sorter.json` | JSON | none |

Speeds are only ever 0.5, 1.0, 1.2, 1.5 or 2.0 m/s. These convert to km/h **and back again exactly**; a value such as
0.8 is avoided because it shows as `2.8800000000000003` km/h (see findings below).

Hand-written files keep one decimal place (`1.0`, `2.0`). Omni writes a whole number without it: `1.0` becomes `1`.
It's the same number, and part 5 says so.

## Versioning rule

Which part of the version goes up depends on how safely a config can be migrated between the two versions, not on
how big the change feels:

| Bump | Rule | Examples |
|------|------|----------|
| PATCH | Guaranteed migratable forward **and** backward, with nothing lost | `move` (when `additionalProperties` is `false`), `scale` |
| MINOR | Guaranteed migratable forward, but not backward | `add` with a default, `remove`, adding to an `enum` |
| MAJOR | Not guaranteed migratable forward | removing a value from an `enum`, tightening a limit |

This is the central message of part 4. A rename or a unit change would be MAJOR under conventional semver; with an
Omni model they are PATCHes, because the migration preserves what the settings mean across the change.

## The robot model, version by version

| Version | Part | Change | Migrator | Bump |
|---------|------|--------|----------|------|
| 1.0.0 | 3 | Base: `name` (one of the four robots), `zones` of zone → shift start time (`HH:MM`) → top speed, 0.5–2.0 m/s | — | — |
| 1.0.1 | 4 | Speeds in km/h (limits become 1.8–7.2) | `scale` gain 3.6 offset 0, scope `/zones/#.*/#.*` | patch |

The `offset` argument is optional: leaving it out gives identical output (checked with omni 2.2.1). It is kept in the
tutorial so the migration has the same shape as a unit change with an offset.

The model deliberately has a single migration, to keep the story simple. Part 4 explains MINOR and MAJOR bumps with
examples in words, but the tutorial never creates one.

How each part uses the versions:

- Part 5: only the pallet mover (the newest robot, with automatic updates on) moves to 1.0.1; the other robots stay on
  1.0.0 while you test the update on one robot first. Previews show an exact km/h → m/s round trip for the pallet
  mover (Omni writes `1.0` as `1`), and the picker in km/h.
- Part 6: `section.json` refers to every robot with `?at=1.0.0`, so composing it shows the pallet mover in m/s. The
  km/h view uses `?at=1.0.1`.
- Part 7: `backups/pallet_mover.json` holds the pallet mover at 1.0.0. Diffing it with today's file puts the km/h
  conversion under schematic changes, and finds the operations lead's one semantic change (aisles at 06:00,
  3.6 → 5.4 km/h).
- Part 8: you move the picker's day speed in the aisles to 05:30 at 1.0.0 while the operations lead migrates the picker
  to 1.0.1. A plain `git merge` conflicts, and keeping your lines gives 1.0 km/h, which `validate` rejects
  (`MINIMUM must be >= 1.8`). With Omni as the git merge driver the merge succeeds: 1.0.1, `05:30: 3.6`.
- Part 9: the operations lead's m/s pallet mover edit (on 1.0.0) merges into your km/h pallet mover (1.0.1) via the
  driver, and their speeds are converted. A plain `git merge` succeeds silently and puts m/s values into the km/h
  file; `validate` then reports 6 errors.

## Things found while testing

All of the above was run end to end with the CLI. Things that affect how the tutorial is written are listed below.
Findings marked "found with omni 2.1.0, rechecked with 2.2.1" were confirmed again in this tutorial's recorded
outputs; the others were found with omni 2.1.0 and not rechecked.

- **Regex scope segments need a `#` prefix.** `/zones/#.*/#.*` works (found with omni 2.1.0, rechecked with 2.2.1:
  part 5's migration converts every speed). `/zones/.*/.*` (the form the MCP `model_guide` text describes) matches
  nothing and the migration silently does nothing.
- **Floating point in `scale`.** 0.8 m/s × 3.6 gives `2.8800000000000003` km/h. Hence the restricted speeds above.
- **`omni track` (CLI) has no option for aliases**; the MCP `track` tool does. CLI and web users add aliases by
  editing `omni.yaml`.
- **`omni generate` (CLI) requires `--out`.**
- **A relative `$schema` path is relative to the config file**, not the package root, including `omni:relative/…`.
- **Migrated YAML output drops the quotes on time keys** (`06:00: 3.6`). Omni reads them back correctly, but a YAML
  1.1 parser would read `06:00` as a number. (Found with omni 2.1.0, rechecked with 2.2.1.)
- **`validate` points at line 1 for bad keys** (`inbound`, `25:00`) rather than the line with the mistake. For a bad
  value (`4`) it points at the right line. (Found with omni 2.1.0, rechecked with 2.2.1.)
- **Schema `description` text is not touched by migrations**, so it must not mention units.
- `compose` sorts keys alphabetically in its output. (Rechecked with 2.2.1: composed zones come out A–Z.)
- **Omni sorts keys A–Z whenever it writes a file** (`migrate`, `compose`, `merge`), which is why every robot file
  lists its zones A–Z (see Conventions). Found with omni 2.2.1.
- With no schema, `validate` passes every config — used at the end of part 1 as a hook into part 2. (Found with
  omni 2.1.0, rechecked with 2.2.1.)
- **A config whose `$schema` names a model without `?schema=` still validates**, even when the model has several
  versions, and it isn't clear which version is used. The tutorial always pins the version.
- **`omni diff` of two schema files** compares them as data. Part 3 uses it to show the generated 1.0.0 schema is
  identical to the original ("No changes" twice), and part 4 uses it to show each version's rule changes. (Rechecked
  with 2.2.1 for part 3.)
- **`migrate --out` must be inside the package**; a path outside it is refused.
- **`compose` and `migrate` without `--out` overwrite the source file** on the CLI. The READMEs always give `--out`
  for `compose`.
- **Migrated JSON has no newline at the end of the file.**
- **`omni merge` works as a git merge driver** (`omni merge --base %O --local %A --remote %B --out %A`), including
  on git's extensionless temporary files, for both YAML and JSON, and across versions: the result takes the local
  file's version. (Rechecked with 2.2.1 for parts 8 and 9.)
- **When `omni merge` can't resolve a clash** (both sides change the same value), it says only
  `Failed to automatically resolve merge conflicts`, with no detail of which setting clashed, and exits 1. As a merge
  driver it leaves the local version in the file, with no conflict markers; git still marks the file as conflicted.
  (Found with omni 2.1.0, rechecked with 2.2.1.)
- **`diff` marks a whole added section with `^`**, and the surrounding context lines can be confusing (part 9).
  (Found with omni 2.1.0, rechecked with 2.2.1.)
- `merge` sorts keys alphabetically, so the zones end up in alphabetical order.
- **`validate` prints the limit as `<= 2`**, not `<= 2.0` (found with omni 2.2.1), so the part 2 README quotes `<= 2`.
