# Part 7 — What changed?

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

Two things have happened since part 6.

First, you've found that the pallet mover saved a backup of its settings before it updated itself in part 5. The
backup is `backups/pallet_mover.json`, still on version 1.0.0, in m/s.

Second, the operations lead mentions they "nudged something" on the pallet mover to clear a backlog while you were
off shift. They can't remember what.

You'd like to know exactly what the operations lead changed.

## New ideas

- **Comparing** two settings files (Omni calls it **diff**, short for "difference"). Omni sorts the differences it
  finds into two kinds:
  - **Schematic changes** — differences in *how the settings are written*, because the files are on different
    versions of the model. Here, that's the switch to km/h.
  - **Semantic changes** — differences in *what the settings mean*: a different speed, a different shift time,
    another zone added.
- To tell them apart, Omni brings both files to the same version before comparing what they mean, using the
  model's migrations, just as composing did in part 6.

> **In the web app, you can't do this part yet:** comparing files with Omni isn't available there. To work through the
> steps, use the AI assistant or command line instructions. Both need the `omni` command: see the setup steps on the
> `main` branch. Or skip the steps and choose `part-8` from the branch selector.

## Steps

### 1. An ordinary comparison

First, see what an ordinary, line-by-line comparison makes of it. This is what you get comparing
`backups/pallet_mover.json` with `robots/pallet_mover.json` using a typical text comparison tool, such as
`git diff`. Lines starting `-` are only in the backup; lines starting `+` are only in today's file:

```diff
 {
-  "$schema": "omni:local/robot_model?schema=1.0.0",
+  "$schema": "omni:local/robot_model?schema=1.0.1",
   "name": "Pallet Mover",
   "zones": {
     "aisles": {
-      "06:00": 1.0,
-      "22:00": 1.0
+      "06:00": 5.4,
+      "22:00": 3.6
     },
     "dispatch": {
-      "06:00": 1.0,
-      "14:00": 1.5,
-      "22:00": 1.0
+      "06:00": 3.6,
+      "14:00": 5.4,
+      "22:00": 3.6
     }
   }
 }
```

Every speed has changed. Somewhere in there is the operations lead's change, but which one is it? The switch to
km/h changed every number, and that's all mixed in with whatever the operations lead did. You could convert each
one by hand to find out... or ask Omni.

### 2. Compare with Omni

**AI assistant**

> Use Omni to compare `backups/pallet_mover.json` with `robots/pallet_mover.json`.

**Command line**

```bash
omni diff backups/pallet_mover.json robots/pallet_mover.json
```

Omni's answer comes in two sections.

**Schematic changes** lists the speeds again, changing from m/s numbers to km/h numbers. That's the update from
part 5: it changed how every speed is *written*.

**Semantic changes** has just one entry:

```text
semantic changes
    "aisles": {
-      "06:00": 3.6,
+      "06:00": 5.4,
      "22:00": 3.6
```

That's the operations lead's change: they sped the pallet mover up in the aisles on the day shift. Omni shows it in
the units of today's file, km/h: 3.6 km/h to 5.4 km/h, which is 1.0 m/s to 1.5 m/s. Every other difference was the
switch to km/h, which changed how the settings are written but not what they mean.

### 3. Just the changes in meaning

Usually you only care about what changed in meaning. Ask for just that.

**AI assistant**

> Use Omni to compare `backups/pallet_mover.json` with `robots/pallet_mover.json`. Just show me what changed in
> meaning.

**Command line** — `--no-schematic` hides the schematic changes:

```bash
omni diff --no-schematic backups/pallet_mover.json robots/pallet_mover.json
```

Now there's only the one line that matters: the aisles at 06:00, from 3.6 to 5.4.

### 4. What's different in the section view?

Your section view from part 6, `generated/section.json`, was built before the operations lead's change, so it's out
of date. Compose a fresh one alongside it, then compare the two.

**AI assistant**

> Compose `section.json` to `generated/section-latest.json`, then use Omni to compare `generated/section.json` with
> `generated/section-latest.json`.

**Command line**

```bash
omni compose section.json --out generated/section-latest.json
omni diff generated/section.json generated/section-latest.json
```

Both section views have every robot at version 1.0.0, so there are no schematic changes. There's one semantic
change, in m/s this time, because that's what the section view uses:

```text
      "aisles": {
-        "06:00": 1,
+        "06:00": 1.5,
        "22:00": 1
```

### 5. Tidy up

Now you know what changed, bring the section view up to date. Compose `section.json` to `generated/section.json`
again, as in part 6, then delete `generated/section-latest.json`.

## Checkpoint

Validate the package.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should still report **6 passed**, and `generated/section.json` should now show the
pallet mover at 1.5 m/s in the aisles from 06:00.

## What you learned

- **Diff** compares two settings files, even when they're on different versions of a model, or in different units.
- **Schematic changes** are differences in how the settings are written, caused by moving between versions.
- **Semantic changes** are differences in what the settings mean.
- An ordinary line-by-line comparison mixes the two together. Omni separates them, so you can find the one real
  change hidden among many rewritten lines.

## Next

Save your work, then move on to part 8.

**Web app**

You have nothing to commit in this part. Choose `part-8` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 7", then switch to the `part-8` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 7"
git switch part-8
```

Not sure you got it right? Compare with the solution: `git diff part-7-solution`.
