# Part 2 — Catching mistakes

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

Omni said the robot files were fine, but they aren't. At the end of part 1, Omni said all four robot files were fine.
They aren't:

- the picker's night shift starts at `25:00`, a time that doesn't exist,
- the shuttle's supplier calls goods-in `inbound`, a zone your depot doesn't have, and
- the pallet mover is allowed `4` m/s in the aisles, twice the safe limit, where people walk.

Omni missed these because nobody had told it what a correct robot file looks like. In this part you give it the
rules, and let it find the mistakes for you.

## New ideas

- **Schema** — a file that describes what a correct settings file looks like: which settings it must have, and
  which values are allowed. Omni uses the [JSON Schema](https://json-schema.org/) standard for this.
- **`$schema`** — a line at the top of a settings file saying which schema it should follow.
- **Validation** — checking a file against its schema. A file that follows every rule is **valid**.

## The rules for a robot

A schema has been written for you: `schemas/robot.schema.json`. You don't need to understand every line of
it, but here's what it says, in plain words:

| Rule | In the schema |
|------|---------------|
| A robot file has a `name` and `zones`, and nothing else. | `required` and `"additionalProperties": false` |
| The `name` is one of Picker, Shuttle, Pallet Mover or Sorter. | `enum` under `name` |
| `zones` is a list of zones, and each zone is `goods_in`, `aisles`, `packing` or `dispatch`. | `propertyNames` under `zones` |
| Each zone lists at least one shift. | `minProperties` |
| Shift start times are on the 24-hour clock, `00:00` to `23:59`. | `pattern` |
| Top speeds are numbers from 0.5 to 2.0 (m/s). | `minimum` and `maximum` |

The rule about speeds is set to safe limits for a depot shared with people: no robot should crawl so slowly it
blocks a zone, or move fast enough to hurt someone.

## Steps

### 1. Track the schema, with a nickname

Omni needs to track the schema, just like the robots. Give it the alias `robot_schema` so the robot
files can refer to it easily.

**Web app**

Click the gear icon, choose **Manage Tracked Files** and tick `schemas/robot.schema.json`. Then add the alias by
editing `omni.yaml` in the Raw view, as you did in part 1. The lines to add are below. The schema then appears in the
file tree, under `schemas`.

**AI assistant**

> Track `schemas/robot.schema.json` in Omni with the alias `robot_schema`.

**Command line**

```bash
omni track schemas/robot.schema.json
```

Then add the alias by editing `omni.yaml`, as you did in part 1:

```yaml
  schemas/robot.schema.json:
    aliases:
      - robot_schema
    type: schema
```

Run `omni list` (or ask your assistant to list the package). There's now a **Schemas** section as well as
**Configs**.

### 2. Tell each robot which rules to follow

Add a `$schema` line to the **top** of each robot file. `omni:local/robot_schema` means "the file in this
package with the alias `robot_schema`". YAML and JSON write it slightly differently:

`robots/picker.yaml` and `robots/shuttle.yaml`:

```yaml
$schema: omni:local/robot_schema
name: Picker
...
```

`robots/pallet_mover.json` and `robots/sorter.json`:

```json
{
  "$schema": "omni:local/robot_schema",
  "name": "Sorter",
  ...
}
```

**Web app**

Open each robot file in the Raw view, add the line as shown above, and save.

> When you save, the web app tidies how the file is written: `1.0` becomes `1`, times in YAML files lose their quotes,
> and the settings in JSON files are sorted A–Z. The settings mean the same as before.

**AI assistant** — you can ask instead:

> Make every robot file in this Omni package follow the schema with the alias `robot_schema`.

### 3. Find the mistakes

**Web app**

Look at the validation badge under the file tree. This time it reads **Invalid**, and three files have a red **!**
icon: the pallet mover, the picker and the shuttle. The schema itself and the sorter are fine.

Click the badge to see how many files are invalid, then click the underlined **Configs** to list them. To find out
what's wrong, open each file and look for the marked setting:

- **Pallet Mover:** hover over the marked `4`. The message says `MAXIMUM must be <= 2`.
- **Picker:** `25:00` isn't a time on the 24-hour clock.
- **Shuttle:** `inbound` isn't one of the allowed zones.

> **Tip:** for a bad *value*, such as the `4`, the web app marks the exact line and explains the problem. For a bad
> *name*, such as `inbound`, it currently puts the marker at the end of the file, with no explanation, so check the
> names against the rules above.

**AI assistant**

> Validate the whole Omni package and tell me what's wrong.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **3 failed** and **2 passed**: the schema itself and the sorter are
fine, and the other three robots each have a problem. Omni explains each one:

```text
FAIL robots/pallet_mover.json
MAXIMUM must be <= 2
> 6 |       "06:00": 4,

FAIL robots/picker.yaml
PROPERTYNAMES property name '25:00' is invalid

FAIL robots/shuttle.yaml
PROPERTYNAMES property name 'inbound' is invalid
```

> **Tip:** for a bad *value*, such as the `4`, the command line points at the exact line. For a bad *name*, such as
> `inbound`, it currently points at the top of the file, so read the message to see what to look for.

### 4. Fix them

Edit the three files. In the web app, use the Raw view and save each one:

- **Picker:** change `"25:00"` to `"22:00"`.
- **Shuttle:** change `inbound` to `goods_in`.
- **Pallet Mover:** change `4` to `1.0`.

Or ask your assistant:

> Fix the validation errors in the robot files: the picker's 25:00 should be 22:00, the shuttle's inbound
> should be goods_in, and the pallet mover's 4 should be 1.0.

## Checkpoint

Validate the package again.

**Web app**

Click the validation badge under the file tree. You should see **5 / 5 files validated**, and the badge should read
**Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **5 passed**.

### Try it yourself

Break a rule on purpose and see what Omni says. For example, in `robots/sorter.json`:

- set a top speed to `3`,
- add a zone called `"yard"`, or
- add a new setting such as `"colour": "blue"`.

Validate, read the message, then put it back. In the web app, start with the top speed: a bad value is the kind of
mistake it explains.

## What you learned

- A **schema** describes what a correct settings file looks like.
- Omni can track schemas, and give them **aliases**, just like configs.
- A **`$schema`** line connects a settings file to its rules. `omni:local/<alias>` refers to another file in the
  same package.
- **Validation** finds mistakes and explains them — but only once the rules exist.

## Next

Save your work, then move on to part 3.

**Web app**

Commit your changes from the commit panel, then choose `part-3` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 2", then switch to the `part-3` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 2"
git switch part-3
```

Not sure you got it right? Compare with the solution: `git diff part-2-solution`.

In the web app, compare on GitHub instead: open
`github.com/<your-username>/omni-tutorial-robotics/compare/part-2-solution..part-2`. Differences in formatting don't
matter.
