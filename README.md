# Part 3 — Describing a robot properly

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

Software updates are coming. All four robots now follow the rules, and Omni catches mistakes. But an email has
arrived from the company that makes the fleet software all four robots run: **software updates are coming**. Each
update will change what a robot's settings file looks like.

A schema can only describe one set of rules. Once updates start, some robots will be on the old rules and some
on the new, and we'll need to know which is which, and how to get from one to the other.

So before the updates arrive, you'll turn the schema into a **model**: the robot's rules, plus a version
number, plus (from part 4) a history of every change.

## New ideas

- **Model** — the rules for a kind of settings file, *and* how those rules change from version to version. A model
  is made of:
  - a **base schema** — the rules as they were at the start (the schema you already have),
  - a **base version** — the version number of those starting rules, and
  - a list of **migrations** — the changes made since. It's empty for now; you'll fill it in part 4.
- **Version** — a number like `1.0.0` that identifies one set of rules. Every settings file says which version of
  the model it follows.
- **Generating a schema** — asking the model for the plain rules of a particular version.

## Steps

> **In the web app, explore the finished result.** You can't create or delete files there yet, so you can't build the
> model yourself. Choose `part-3-solution` from the branch selector and follow along: it has everything these steps
> make. Don't commit anything on that branch.

### 1. Create the model

Create a new file, `models/robot.model.json`, with this content:

```json
{
  "$schema": "https://schemas.omni-clm.com/model/v1/schema",
  "name": "Robot",
  "description": "The settings for one robot.",
  "baseVersion": "1.0.0",
  "baseSchema": PASTE THE SCHEMA HERE,
  "migrations": []
}
```

Then replace `PASTE THE SCHEMA HERE` with the whole of `schemas/robot.schema.json`, from its opening `{` to its
closing `}`.

- The first `$schema` line tells Omni this file is a model.
- `baseVersion` says the rules in `baseSchema` are version `1.0.0`.
- `migrations` is empty: nothing has changed yet.

**Web app**

On `part-3-solution`, open `models/robot.model.json`. It opens in the Graphical view, with the message "Migration is
not supported in this file", which is what you should expect. Choose the Raw view to see it as text, with the whole of
the schema in `baseSchema`.

> **Not in the web app yet:** creating a new file. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant** — or ask:

> Turn `schemas/robot.schema.json` into an Omni model at `models/robot.model.json`, named Robot,
> with base version 1.0.0 and no migrations.

### 2. Track the model, with a nickname

Track the model alongside the schema, and give it the alias `robot_model`. For now the old schema stays
exactly where it is, and the robots keep using it through its own alias, `robot_schema`.

**Web app**

On `part-3-solution`, the model is already tracked: it's in the file tree, under `models`. Open `omni.yaml` to see its
alias, as in the block below.

**AI assistant**

> Track `models/robot.model.json` in Omni with the alias `robot_model`.

**Command line**

```bash
omni track models/robot.model.json
```

Then add the alias by editing `omni.yaml`, as you did for the schema in part 2:

```yaml
  models/robot.model.json:
    aliases:
      - robot_model
    type: model
```

Run `omni list` (or ask your assistant to list the package). Omni recognises the new file as a **model**, so there's
now a **Models** section as well as **Configs** and **Schemas**.

### 3. Check that the model's rules are the same as the schema's

Before switching anything over, make sure that version 1.0.0 of the model really is the same set of rules as the
schema you've been using. A model can produce the plain schema for any of its versions, so first ask it for
version 1.0.0.

**Web app**

> **Not in the web app yet:** generating a schema from a model. To do this step yourself, use the AI assistant or
> command line instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Generate the schema for version 1.0.0 of `models/robot.model.json` and save it to
> `generated/robot-1.0.0.schema.json`.

**Command line**

```bash
omni generate models/robot.model.json --schema 1.0.0 --out generated/robot-1.0.0.schema.json
```

Now compare the generated schema with the original. Omni's `diff` compares what two files *mean* rather than just
their text. You'll learn more about it in part 7.

**Web app**

> **Not in the web app yet:** comparing files with Omni. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Use Omni to compare `schemas/robot.schema.json` with `generated/robot-1.0.0.schema.json`.

**Command line**

```bash
omni diff schemas/robot.schema.json generated/robot-1.0.0.schema.json
```

You should see:

```text
schematic changes
No changes

semantic changes
No changes
```

The two are identical. Switching the robots over to the model won't change their rules at all.

### 4. Switch the robots over to the model

The robots point at `omni:local/robot_schema`. To switch them over, point them at the model's alias,
`robot_model`, instead.

A model can have many versions, so a robot also has to say which version it follows. Add `?schema=1.0.0` to the
end. In each of the four robot files, change the `$schema` line to:

```yaml
$schema: omni:local/robot_model?schema=1.0.0
```

```json
  "$schema": "omni:local/robot_model?schema=1.0.0",
```

Read it as: "follow the rules of version 1.0.0 of the file nicknamed `robot_model`".

**Web app**

On `part-3-solution`, open any robot file: its `$schema` line already points at the model. Skip the validation below:
you'll do it at the checkpoint.

**AI assistant** — or ask:

> Make every robot file follow version 1.0.0 of the `robot_model` model instead of the
> `robot_schema` schema.

Validate the package. You should see **6 passed**, with every robot now checked against the model:

```text
✓ robots/picker.yaml  (schema: models/robot.model.json?schema=1.0.0)
```

Try a version that doesn't exist, such as `?schema=1.2.0`, and validate. Omni tells you which versions there are:

```text
Target version not present: 1.2.0, available versions: 1.0.0
```

Put it back to `1.0.0`.

### 5. Retire the old schema

Nothing uses the old schema any more, and the model holds the same rules. Stop tracking it and delete it.

**Web app**

On `part-3-solution`, the old schema is already gone.

> **Not in the web app yet:** deleting a file. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Untrack `schemas/robot.schema.json` in Omni and delete it.

**Command line**

```bash
omni untrack schemas/robot.schema.json
git rm schemas/robot.schema.json
```

## Checkpoint

Validate the whole package.

**Web app**

Do this on the `part-3-solution` branch. Click the validation badge under the file tree. You should see **5 / 5 files
validated**: the model and the four robots, each one checked against version 1.0.0, and the badge should read
**Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **5 passed**: the model and the four robots, each one checked against
version 1.0.0:

```text
✓ models/robot.model.json
✓ robots/pallet_mover.json   (schema: models/robot.model.json?schema=1.0.0)
✓ robots/picker.yaml         (schema: models/robot.model.json?schema=1.0.0)
✓ robots/shuttle.yaml        (schema: models/robot.model.json?schema=1.0.0)
✓ robots/sorter.json         (schema: models/robot.model.json?schema=1.0.0)
```

## What you learned

- A **model** is a base schema, a base version and a list of migrations: the rules, and how they change.
- Settings files say which **version** of a model they follow, with `?schema=<version>`.
- Omni can **generate** the plain schema for any version of a model, and **diff** can confirm that two sets of
  rules are the same.
- Switching to the model changed nothing about the rules. You checked that before switching, and switched before
  deleting anything. The robots follow exactly the same rules as before, but now those rules have a version
  number, ready for the updates to come.

## Next

Save your work, then move on to part 4.

**Web app**

You have nothing to commit in this part. Choose `part-4` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 3", then switch to the `part-4` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 3"
git switch part-4
```

Not sure you got it right? Compare with the solution: `git diff part-3-solution`.
