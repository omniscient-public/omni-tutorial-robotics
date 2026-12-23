# Part 1 — What have we got?

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

It's your first day running the online-orders section of the depot, where orders are picked and packed for home
delivery. Four robots work here, and each one has a settings file
that sets its top speed in each zone, shift by shift. The files are in the `robots` folder:

| Robot | File |
|-------|------|
| Picker | `robots/picker.yaml` |
| Shuttle | `robots/shuttle.yaml` |
| Pallet Mover | `robots/pallet_mover.json` |
| Sorter | `robots/sorter.json` |

Open a couple of them. They all say the same kind of thing — a robot name, then for each zone a list of shift start
times and top speeds in metres per second — but the robots come from different suppliers, so the files are written in
two different formats: YAML and JSON. Each robot only works in a couple of zones, so each file only lists those.

Right now they're just loose files. In this part you'll tell Omni about them.

## New ideas

- **Package** — a folder that Omni looks after. You turn a folder into a package once, and Omni then works with
  everything inside it.
- **Catalog** — the list of files a package looks after. It lives in a file called `omni.yaml` at the top of the
  package.
- **Tracking** — adding a file to the catalog. Omni only works with files it is tracking.
- **Config** — short for configuration: a settings file, like our robot files. (Later we'll meet other kinds of
  file Omni can track.)
- **Alias** — a nickname for a tracked file, such as `picker` instead of `robots/picker.yaml`. You'll use these
  from part 3 onwards.

## Steps

### 1. Turn the folder into a package

**Web app**

Open your fork on the `part-1` branch. The branch has no Omni catalog yet, so Omni shows an **Initialize Repository**
button. Click it.

**AI assistant**

> Make this folder an Omni package.

**Command line** — from the top of the repository:

```bash
omni init
```

A new file, `omni.yaml`, appears. Open it — the catalog is empty for now:

```yaml
catalogVersion: 1
```

### 2. Track the four robots

**Web app**

Click the gear icon and choose **Manage Tracked Files**. Tick the four files in the `robots` folder, one at a time: if
you click quickly, a tick can be lost. Check that all four are ticked before you finish.

**AI assistant**

> Track the four robot files in the `robots` folder.

**Command line**

```bash
omni track robots/picker.yaml
omni track robots/shuttle.yaml
omni track robots/pallet_mover.json
omni track robots/sorter.json
```

Open `omni.yaml` again. Each file is now listed, and Omni has worked out that each one is a `config`.

### 3. See what Omni is tracking

**Web app**

Look at the file tree. It shows the files Omni is tracking, grouped by folder, so you should see all four robots under
`robots`.

**AI assistant**

> List the files this Omni package is tracking.

**Command line**

```bash
omni list
```

The AI assistant and command line list all four robots under **Configs**.

### 4. Give each robot a nickname

Typing `robots/pallet_mover.json` gets tiresome. Give each file an alias: the name of its robot.

**AI assistant**

> In the Omni catalog, give each robot an alias that is its file name without the extension — for example
> `picker`.

**Web app and command line** — edit `omni.yaml` so it looks like the block below. In the web app, open the file and
choose the Raw view.

> **In the web app, save before you switch views.** The save button is at the bottom right of the editor. If you
> switch from Raw to Composed without saving, your edit is lost without a warning.

```yaml
catalogVersion: 1
targets:
  robots/pallet_mover.json:
    aliases:
      - pallet_mover
    type: config
  robots/picker.yaml:
    aliases:
      - picker
    type: config
  robots/shuttle.yaml:
    aliases:
      - shuttle
    type: config
  robots/sorter.json:
    aliases:
      - sorter
    type: config
```

## Checkpoint

Ask Omni to check the whole package.

**Web app**

Click the validation badge under the file tree. You should see **4 / 4 files validated**, and the badge should read
**Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **4 passed**.

Everything passed… but take a closer look at `robots/shuttle.yaml`. Which zone is `inbound`? And when does the
picker's night shift in packing start: at `25:00`? Omni said these files were fine because it hasn't been told what a
*correct* robot file looks like. That's what part 2 is about.

## What you learned

- A **package** is a folder Omni looks after; `omni init` creates one.
- The **catalog** (`omni.yaml`) lists the files Omni is **tracking**.
- Settings files are **configs**, and they can be YAML or JSON — Omni handles both.
- **Aliases** are nicknames for tracked files.
- `validate` can only catch mistakes once Omni knows the rules.

## Next

Save your work, then move on to part 2.

**Web app**

Commit your changes from the commit panel, then choose `part-2` from the branch selector at the top of the editor.

**AI assistant**

> Commit all my changes with the message "Finish part 1", then switch to the `part-2` branch.

**Command line**

```bash
git add -A
git commit -m "Finish part 1"
git switch part-2
```

Not sure you got it right? Compare with the solution: `git diff part-1-solution`.

In the web app, compare on GitHub instead: open
`github.com/<your-username>/omni-tutorial-robotics/compare/part-1-solution..part-1`. Differences in formatting don't
matter.
