# Part 5 — Updating a device

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

The update from part 4 has arrived. You want to try it on one robot before you roll it out, so the picker, shuttle
and sorter stay on version 1.0.0. But the pallet mover is the newest robot in the section, and it came with
automatic updates switched on: it's now running version 1.0.1, in km/h.

Its settings file needs to catch up. In this part you'll update it, then try moving files between the two versions
in both directions.

## New ideas

- **Migrating** a settings file — moving it from one version of its model to another, by running the model's
  migrations on it. Omni can migrate forward to a newer version or back to an older one.
- **Previewing** a migration — seeing what a file would look like at another version, without changing the file.

## Steps

### 1. Update the pallet mover

Migrate the pallet mover to version 1.0.1.

**Web app**

Open `robots/pallet_mover.json` and move the version slider from `1.0.0` to `1.0.1`.

**AI assistant**

> Migrate `robots/pallet_mover.json` to version 1.0.1, saving it in place.

**Command line**

```bash
omni migrate robots/pallet_mover.json --at 1.0.1
```

The command line reports where the file came from and where it went:

```text
✓ robots/pallet_mover.json [1.0.0] → robots/pallet_mover.json [1.0.1]
```

Open `robots/pallet_mover.json`. The `$schema` line now says `1.0.1`, and every speed has been converted to km/h:
1.0 m/s has become 3.6 km/h, and 1.5 m/s has become 5.4 km/h. The shift times haven't changed:

```json
{
  "$schema": "omni:local/robot_model?schema=1.0.1",
  "name": "Pallet Mover",
  "zones": {
    "aisles": {
      "06:00": 3.6,
      "22:00": 3.6
    },
    "dispatch": {
      "06:00": 3.6,
      "14:00": 5.4,
      "22:00": 3.6
    }
  }
}
```

Validate the package. You should see **5 passed** (in the web app, **5 / 5 files validated**). The robots are now on
different versions, and that's fine: each one is checked against the version it says it follows.

### 2. Going back, with nothing lost

The switch to km/h was a PATCH, so the pallet mover should be able to go back to m/s exactly. See what it
looks like at 1.0.0.

**Web app**

The web app has no separate preview: the slider changes the file itself. Move the slider to `1.0.0`, look at the
speeds, then **move it back to `1.0.1`**.

**AI assistant**

> Show me what `robots/pallet_mover.json` would look like at version 1.0.0, without changing it.

**Command line** — save the preview to a separate file, in a `previews` folder:

```bash
omni migrate robots/pallet_mover.json --at 1.0.0 --out previews/pallet_mover.json
```

At 1.0.0, it has exactly the speeds the pallet mover started with: 1.0 and 1.5. Metres per second to kilometres per
hour and back again, with nothing lost.

> Omni writes `1.0` as `1`. It's the same number.

### 3. What would the picker look like?

Now look at a robot going the other way: the picker, at version 1.0.1.

**Web app**

Open `robots/picker.yaml`, move the slider to `1.0.1` and look at the speeds. Then **move it back to `1.0.0`**, so
there's no change to the picker to commit.

**AI assistant**

> Show me what `robots/picker.yaml` would look like at version 1.0.1, without changing it.

**Command line**

```bash
omni migrate robots/picker.yaml --at 1.0.1 --out previews/picker.yaml
```

```yaml
$schema: omni:local/robot_model?schema=1.0.1
name: Picker
zones:
  aisles:
    06:00: 3.6
    22:00: 1.8
  ...
```

The picker's 1.0 m/s is 3.6 km/h, and its 0.5 m/s is 1.8 km/h. Your real picker file stays on 1.0.0, in m/s.

> Omni writes times without quotes (`06:00:` rather than `"06:00":`). Omni reads them back the same way; it's just
> a different way of writing the same thing.

### 4. Tidy up

If you saved any previews, you don't need them any more. Delete the `previews` folder.

The web app made no preview files, so there's nothing to delete. Check that the picker is back on `1.0.0` and the
pallet mover is on `1.0.1`.

## Checkpoint

Validate the package.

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

Your robots are now on:

| Robot | Version |
|-------|---------|
| Picker | 1.0.0, in m/s |
| Shuttle | 1.0.0, in m/s |
| Sorter | 1.0.0, in m/s |
| Pallet Mover | 1.0.1, in km/h |

## What you learned

- **Migrating** moves a settings file between versions of its model, forward or back, by running the model's
  migrations.
- You can **preview** a migration without changing the original file.
- Files on different versions of the same model can sit side by side, each checked against its own version.
- A PATCH version can be crossed in either direction with nothing lost.

## Next

The robots are now on different versions, in different units. In part 6 you'll bring them together into one
consistent view of the whole section.

Save your work, then move on to part 6.

**Web app**

Commit your changes from the commit panel, then choose `part-6` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 5", then switch to the `part-6` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 5"
git switch part-6
```

Not sure you got it right? Compare with the solution: `git diff part-5-solution`.

In the web app, compare on GitHub instead: open
`github.com/<your-username>/omni-tutorial-robotics/compare/part-5-solution..part-5`. Differences in formatting don't
matter.
