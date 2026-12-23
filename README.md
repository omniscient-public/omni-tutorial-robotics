# Part 6 — One view of the whole section

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

You'd like to see the speed limits for the whole section in one place: every robot's zones, side by side. But your
robots are spread across four files, in two formats, on two different versions, and one of them works in km/h.

In this part you'll create a single **section** file that refers to each robot's settings, and ask Omni to build the
full picture from it, with every robot on the same version so they can be compared.

## New ideas

- **Reference** — a setting whose value points at another tracked file, such as `omni:local/picker`, instead of
  containing the settings itself. You've already used one: every robot's `$schema` line refers to the model.
- **Composing** — building a complete file by replacing every reference with the contents of the file it points at.
  The original files aren't changed.
- **`?at=<version>`** — added to a reference, it means "give me that file, migrated to this version". Compare it with
  `?schema=<version>` from part 3:
  - `?schema=1.0.0` in a robot's `$schema` line says "*this* file follows the rules of version 1.0.0".
  - `?at=1.0.0` in a reference says "give me *that* file, as it would look at version 1.0.0".

## Steps

> **In the web app, use the finished section file.** You can't create files there yet, so choose `part-6-solution`
> from the branch selector: it already has `section.json`. You'll edit it to try each step, then undo your edits at
> the end. Don't commit anything on that branch.

### 1. Create the section file

Create a new file at the top of the repository, `section.json`, that refers to each robot by its alias:

```json
{
  "picker": "omni:local/picker",
  "shuttle": "omni:local/shuttle",
  "pallet_mover": "omni:local/pallet_mover",
  "sorter": "omni:local/sorter"
}
```

Then track it.

**Web app**

On `part-6-solution`, `section.json` is already there and already tracked. Each of its references also ends in
`?at=1.0.0`, which step 3 explains.

> **Not in the web app yet:** creating a new file. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Track `section.json` in Omni.

**Command line**

```bash
omni track section.json
```

### 2. Compose the section

Ask Omni to compose the section file. The AI assistant and command line save the result to `generated/section.json`;
the web app shows it on screen.

**Web app**

Open `section.json` in the Raw view and delete `?at=1.0.0` from each line, so it looks like the file in step 1. Save,
then open the **Composed** tab.

> **Save before you switch views.** The save button is at the bottom right of the editor. If you switch from Raw to
> Composed without saving, your edit is lost without a warning.

**AI assistant**

> Compose `section.json` and save the result to `generated/section.json`.

**Command line**

```bash
omni compose section.json --out generated/section.json
```

> Always give `compose` an `--out` on the command line. Without one, it replaces `section.json` itself with the
> composed result.

Look at the result: the Composed tab in the web app, or `generated/section.json`. Each reference has been replaced by
that robot's settings, so the whole section is in one place. Omni writes the robots, and each robot's zones, in A–Z
order, and writes `1.0` as `1`. Look at each robot's first zone:

| Robot | First zone |
|-------|------------|
| Pallet Mover | aisles: 06:00 → **3.6**, 22:00 → **3.6** |
| Picker | aisles: 06:00 → **1**, 22:00 → **0.5** |
| Shuttle | aisles: 06:00 → **1.5**, 10:00 → **1**, ... |
| Sorter | dispatch: 06:00 → **2**, 14:00 → **1.2** |

Is the pallet mover really allowed nearly twice the 2.0 limit? No: its file is on version 1.0.1, so its speeds are
in km/h, while the other robots are in m/s. Composing has copied each robot exactly as it is, so the numbers can't
be compared.

### 3. Put every robot on the same version

Add `?at=1.0.0` to each reference in `section.json`:

```json
{
  "picker": "omni:local/picker?at=1.0.0",
  "shuttle": "omni:local/shuttle?at=1.0.0",
  "pallet_mover": "omni:local/pallet_mover?at=1.0.0",
  "sorter": "omni:local/sorter?at=1.0.0"
}
```

**Web app**

In the Raw view, edit `section.json` so it looks like this. Save, then open the Composed tab again.

**AI assistant** — or ask:

> In `section.json`, make every reference give the robot at version 1.0.0.

Compose the section again, as in step 2. This time the pallet mover's dispatch zone reads 06:00 → **1**, 14:00 →
**1.5**, and its aisles read **1** and **1**: Omni migrated it from 1.0.1 back to 1.0.0 on the way in, converting
km/h to m/s. Every robot is now in m/s, and the whole section can be compared at a glance.

Open `robots/pallet_mover.json`. It's still in km/h, because composing never changes the files it reads from. The
pallet mover keeps the settings its new software understands, and you get a view of the section in the units you
understand.

### 4. The same section, in YAML

Composing can also write the result in a different format. With the AI assistant or command line, compose the section
again, this time to `generated/section.yaml`.

**Web app**

The finished file, `generated/section.yaml`, is in the `part-6-solution` branch on GitHub.

> **Not in the web app yet:** saving the composed result to a file, or in another format. To do this step yourself,
> use the AI assistant or command line instructions. Both need the `omni` command: see the setup steps on the `main`
> branch.

**AI assistant**

> Compose `section.json` as YAML and save the result to `generated/section.yaml`.

**Command line** — Omni picks the format from the file extension of `--out`:

```bash
omni compose section.json --out generated/section.yaml
```

Same section, same settings, written as YAML. The robots came from a mixture of YAML and JSON files; how they were
written makes no difference to what they mean.

### 5. A view for the forklift team

The forklift team lead wants to compare your robots' speeds with the forklifts', which are shown in km/h. Change every
`?at=1.0.0` in `section.json` to `?at=1.0.1` and compose it again.

**Web app**

Make the change in the Raw view and save, then open the Composed tab.

**AI assistant**

> Compose `section.json` with every robot at version 1.0.1, and save it to `generated/section-kmh.json`.

**Command line** — after changing `section.json`:

```bash
omni compose section.json --out generated/section-kmh.json
```

Every robot is now in km/h: 1.0 m/s is 3.6 km/h, and 2.0 m/s is 7.2 km/h. This time the picker, shuttle and sorter
were migrated forward, and the pallet mover was already there.

When you're done, **change `section.json` back to `?at=1.0.0`**. In the web app, right-click `section.json` in the
file tree and choose **Rollback**: every reference goes back to `?at=1.0.0`, and there's nothing left to commit.

## Checkpoint

Validate the package.

**Web app**

Click the validation badge under the file tree. You should see **6 / 6 files validated**: the model, the four robots
and the section, and the badge should read **Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **6 passed**: the model, the four robots and the section.

`section.json` should refer to every robot at `?at=1.0.0`. If you used the AI assistant or command line, your
`generated` folder should also contain `section.json`, `section.yaml` and `section-kmh.json`. In the web app, there
should be no changes waiting to be committed.

## What you learned

- A **reference** like `omni:local/picker` points at another tracked file.
- **Composing** replaces every reference with the contents of the file it points at, building one complete file.
  It never changes the original files.
- **`?at=<version>`** migrates a referenced file to that version as it's composed, so files on different versions,
  or in different units, come out consistent.
- Composing can write the result as **YAML or JSON**, whatever the originals were written in.

## Next

Save your work, then move on to part 7.

**Web app**

You have nothing to commit in this part. Choose `part-7` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 6", then switch to the `part-7` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 6"
git switch part-7
```

Not sure you got it right? Compare with the solution: `git diff part-6-solution`.
