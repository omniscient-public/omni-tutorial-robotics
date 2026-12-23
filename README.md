# Part 4 — A software update

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

The fleet software supplier wants robots and forklifts to share one dashboard, and forklifts show their speed in
km/h. It has announced an update, version **1.0.1**: from now on, robot speeds are in **kilometres per hour**
instead of metres per second.

Ordinarily, that would be bad news. Changing the units a setting is measured in is what software people call a
**breaking change**: every number in every existing settings file suddenly means something different. A robot set
to `1.5` would go from a brisk walking pace, 1.5 m/s, to a crawl, 1.5 km/h. Every file would have to be fixed by
hand, and old and new files couldn't be mixed.

In this part you'll record the update in the robot model as a **migration**, and see that with Omni, it breaks
nothing. Your robots don't change yet: they stay on version 1.0.0 until part 5.

## New ideas

- **Migration** — one update to a model: the version it leads `to`, a `description`, and a list of `steps`.
  Migrations are listed oldest first, and each one starts from the version before it.
- **Step** — one change within a migration. A step has:
  - a `functionName`: which kind of change it is (Omni calls these **migrators**),
  - a `scope`: where in the file the change happens,
  - `args`: the details of the change, and
  - a `description`, for people reading the model.
- **A step changes the rules *and* the settings.** Each step describes how to change the rules (the schema) *and*
  how to change a settings file to match. That's what will let Omni update your robots in part 5.
- **Meaning is kept.** Because the model records exactly how to translate a file from one version to the next,
  "the picker's top speed in the aisles is 1.0 m/s from 06:00" in version 1.0.0 and "3.6 km/h from 06:00" in
  version 1.0.1 are the *same setting*, written two ways. Omni can move a file between them, in either direction,
  without changing what it means.
- **Version numbers** have three parts: `MAJOR.MINOR.PATCH`. Usually the MAJOR number goes up for any change that
  would break existing files. In Omni, files don't have to break: they can be moved. So which part goes up depends
  on one question: *can a robot file always be moved to the new version, and back again?*

  | Bump | When | Example |
  |------|------|---------|
  | **PATCH** (`1.0.0` → `1.0.1`) | Every file can always move forward **and** back, with nothing lost. | renaming a setting |
  | **MINOR** (`1.0.0` → `1.1.0`) | Every file can always move forward, but moving back might lose something. | adding a new setting with a default value: going back would lose it |
  | **MAJOR** (`1.0.0` → `2.0.0`) | Some files might not be able to move forward at all. | removing a zone from the allowed list: a robot that works there can't follow the new rules |

  This isn't about how *big* a change feels. It's about whether files can move safely between versions.

## Steps

### 1. Add the migration

Add this migration to the `migrations` list in `models/robot.model.json`, between the `[` and `]`:

```json
    {
      "to": "1.0.1",
      "description": "Top speeds are now in km/h instead of m/s.",
      "steps": [
        {
          "description": "Convert every top speed from m/s to km/h.",
          "functionName": "scale",
          "scope": "/zones/#.*/#.*",
          "args": {
            "gain": 3.6,
            "offset": 0
          }
        }
      ]
    }
```

**Web app**

Open `models/robot.model.json` in the Raw view, add the migration above, and save.

> Saving sorts the whole file A–Z, so your migration's lines may end up in a different order from the ones above. It
> means the same.

**AI assistant** — or ask:

> Add a migration to the robot model for version 1.0.1 that converts every top speed in `zones` from m/s to km/h.

The `scale` migrator converts numbers: it multiplies by `gain`, then adds `offset`. Kilometres per hour is metres
per second × 3.6, so 1.0 m/s becomes 3.6 km/h. The offset is 0 because 0 m/s is also 0 km/h. Some conversions need
one: Fahrenheit is Celsius × 1.8 + 32, so its offset would be 32.

The **scope** says where the speeds are: three levels down, inside `zones`, then a zone, then a shift start time.
Read it one part at a time:

| Part of the scope | Means |
|-------------------|-------|
| `/zones` | go into `zones` |
| `/#.*` | then into **every** zone. `#` marks a pattern, and `.*` matches anything |
| `/#.*` | then into **every** shift start time, and convert the speed there |

So one step converts every speed in every zone.

### 2. See how the rules changed

Generate the schema for version 1.0.1, and compare it with the schema for 1.0.0 that you generated in part 3.

**Web app**

> **Not in the web app yet:** generating a schema from a model and Omni's semantic diff. To do this step yourself, use
> the AI assistant or command line instructions. Both need the `omni` command: see the setup steps on the `main`
> branch.

**AI assistant**

> Generate the schema for version 1.0.1 of the `robot_model` model to `generated/robot-1.0.1.schema.json`, then
> compare it with `generated/robot-1.0.0.schema.json`.

**Command line**

```bash
omni generate omni:local/robot_model --schema 1.0.1 --out generated/robot-1.0.1.schema.json
omni diff generated/robot-1.0.0.schema.json generated/robot-1.0.1.schema.json
```

Look closely. You didn't write any new limits, but they've changed:

```text
-          "minimum": 0.5,
+          "minimum": 1.8,

-          "maximum": 2,
+          "maximum": 7.2,
```

The `scale` step converted the **rules** as well as the speeds: 0.5–2.0 m/s is 1.8–7.2 km/h, so a robot still can't
crawl or speed.

### 3. Which version number?

Every speed can be converted to km/h and back again exactly, and the limits are converted too, so a file that
follows the rules before the change still follows them after it, in either direction. Forward and back, with
nothing lost: a **PATCH** bump, `1.0.0` → `1.0.1`.

## What just happened?

| | Usually | In Omni |
|-|---------|---------|
| Switching to km/h | **MAJOR**: every number in every file changes meaning, and every file breaks | **PATCH**: the migration converts every speed, and the limits, forward and back |

A change that would normally break every robot file has become a safe, reversible update. That's the key idea of an
Omni model: the rules can change shape, but because every migration says how to carry a file across, **what the
settings mean is preserved** from one version to the next.

## Checkpoint

Validate the whole package.

**Web app**

Click the validation badge under the file tree. You should still see **5 / 5 files validated**, and the badge should
read **Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should still report **5 passed**.

The model now has two versions, 1.0.0 and 1.0.1. Your robots all still say `?schema=1.0.0`, so they're still
checked against the original rules, and they still pass. Adding a version to a model never breaks the files that
use an older one.

## What you learned

- A **migration** records one update to a model. Its **steps** say what changes, using **migrators** such as
  `scale`.
- A step's **scope** says where it applies, and `#.*` matches every key at that level.
- Every step changes the **rules** and says how to change the **settings** to match. `scale` even converts the
  limits for you.
- A change that would normally **break** every file, such as changing units, becomes a safe, reversible update,
  because the migration carries each file across with its **meaning preserved**.
- **Version numbers** say how safely files can move between versions: PATCH if they can always go forward and
  back with nothing lost, MINOR if they can always go forward, MAJOR if some might not be able to move forward.

## Next

Your robots are still on 1.0.0. In part 5 one of them gets the update.

Save your work, then move on to part 5.

**Web app**

Commit your changes from the commit panel, then choose `part-5` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 4", then switch to the `part-5` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 4"
git switch part-5
```

Not sure you got it right? Compare with the solution: `git diff part-4-solution`.

In the web app, compare on GitHub instead: open
`github.com/<your-username>/omni-tutorial-robotics/compare/part-4-solution..part-4`. Differences in formatting don't
matter.
