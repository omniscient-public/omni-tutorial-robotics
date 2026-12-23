# Part 9 — Peak season

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

Black Friday is three weeks away, and the depot is getting ready for peak season:

- The operations lead has been planning **peak season for the pallet mover**: it will also work goods-in and
  packing, not just dispatch and the aisles. But they did it on their laptop, using an **old copy** of the pallet
  mover's settings from before its update: version 1.0.0, in **m/s**. Your pallet mover is on 1.0.1, in km/h. Their
  work is on the `part-9-ops-lead` branch.
- The forklift team wants to see the **peak-season speeds in km/h**.

This last part puts together everything you've learned. Each task says what to do and which part covered it, with
a hint. Try it yourself first; if you get stuck, open **Show me how**.

## Tasks

> **In the web app, explore the finished result.** This part starts with a merge the web app can't do yet. After task
> 2, choose `part-9-solution` from the branch selector and carry on there: it has the merged pallet mover. Don't
> commit anything on that branch.

### 1. Check that Omni is your merge driver

You'll need Omni to merge the pallet mover. The `.gitattributes` line from part 8 is already in the repository, but
the `git config` settings belong to your copy only.

In the web app, there's nothing to set up here: it can't merge with Omni yet. Read on to see the finished merge.

*Covered in: part 8, step 5.*

<details>
<summary>Show me how</summary>

**Web app**

The merge driver only applies to merges made with git, in your own copy of the repository.

> **Not in the web app yet:** merging with Omni. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Check whether git has the `omni` merge driver set up. If it hasn't, configure it to run `omni merge --base %O
> --local %A --remote %B --out %A`.

**Command line**

Check whether the merge driver is set up:

```bash
git config --get merge.omni.driver
```

If that prints nothing, set it up again:

```bash
git config merge.omni.name "Omni semantic merge"
git config merge.omni.driver "omni merge --base %O --local %A --remote %B --out %A"
```

</details>

### 2. Bring in the peak-season pallet mover

Merge the operations lead's `part-9-ops-lead` branch. Their pallet mover is on version 1.0.0, in m/s; yours is on
1.0.1, in km/h.

In the web app, see what happens when that branch is merged into yours: look at the merge on GitHub first, then at the
finished pallet mover on `part-9-solution`.

*Covered in: part 8.*

> **Hint:** with the AI assistant or command line, it's one `git merge` command. If Omni is your merge driver, there's
> nothing else to do.

<details>
<summary>Show me how</summary>

**Web app**

You can see why this merge needs Omni on GitHub. Open a pull request from `part-9-ops-lead` into `part-9`: go to
`github.com/<your-username>/omni-tutorial-robotics/compare/part-9...part-9-ops-lead` and click **Create pull
request**, checking the base repository is your fork, not `omniscient-public/omni-tutorial-robotics`.

GitHub finds no conflicts. But its **Files changed** tab shows `goods_in` and `packing` being added at 1.0 and 1.5,
m/s values written for version 1.0.0, while your pallet mover on `part-9` is on 1.0.1, in km/h. Don't merge it: close
the pull request without merging. This is the merge that goes quietly wrong without Omni, as explained below.

To see the merge Omni makes, choose `part-9-solution` from the branch selector in the web app.

> **Not in the web app yet:** merging with Omni. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Merge the `part-9-ops-lead` branch into this one with git.

Your assistant should tell you the branch merged with no conflicts.

**Command line**

```bash
git merge part-9-ops-lead --no-edit
```

You should see:

```text
Auto-merging robots/pallet_mover.json
Merge made by the 'ort' strategy.
```

</details>

Open `robots/pallet_mover.json` (in the web app, on `part-9-solution`). It's still on version 1.0.1, in km/h, and it
now has `goods_in` and `packing` as well, at 3.6 and 5.4 km/h. The operations lead wrote them as 1.0 and 1.5 m/s, for
version 1.0.0, and Omni converted them on the way in. The operations lead's change from part 7 (5.4 km/h in the
aisles) is still there too.

> Omni lists the zones in alphabetical order (aisles, dispatch, goods_in, packing). The order doesn't change what
> the settings mean.

Without Omni, this merge would have gone quietly wrong. The operations lead only *added* lines, so git would have
merged them without complaint, putting their m/s speeds into your km/h file: a pallet mover limited to 1.0 and
1.5 km/h, below the 1.8 minimum and slow enough to block goods-in. Only validation would have caught it.

### 3. Check everything follows the rules

*Covered in: part 2.*

<details>
<summary>Show me how</summary>

**Web app**

On `part-9-solution`, click the validation badge under the file tree. You should see **6 / 6 files validated**, and
the badge should read **Valid**.

**Command line**

```bash
omni validate
```

**AI assistant:**

> Validate the whole Omni package.

The AI assistant and command line should report **6 passed**.

</details>

### 4. What's changed since before peak?

Your section view from part 7, `generated/section.json`, shows the section before peak season. Compose a new
section view to `generated/section-peak.json`, then compare the two, showing only changes in meaning.

In the web app, there are no files to save or compare: look at the section view again, and find what's different now.

*Covered in: parts 6 and 7.*

<details>
<summary>Show me how</summary>

**Web app**

You can still see the peak-season section: on `part-9-solution`, open `section.json` and choose the **Composed** tab.
Look for the two changes below.

> **Not in the web app yet:** saving the composed result to a file, and Omni's semantic diff. To do this step
> yourself, use the AI assistant or command line instructions. Both need the `omni` command: see the setup steps on
> the `main` branch.

**Command line**

```bash
omni compose section.json --out generated/section-peak.json
omni diff --no-schematic generated/section.json generated/section-peak.json
```

**AI assistant:**

> Compose `section.json` to `generated/section-peak.json`. Then use Omni to compare `generated/section.json` with
> `generated/section-peak.json`, and just show me what changed in meaning.

</details>

You should find two changes in meaning:

- **Pallet Mover:** `goods_in` and `packing` have been added (on the command line, Omni marks whole new sections with
  `^`). That's the operations lead's peak-season plan.
- **Picker:** the aisles' day speed starts at 05:30 instead of 06:00. That's your change from part 8.

Look at the speeds: the section view shows them in m/s, even though the picker and the pallet mover files are both
in km/h. The section view asks for every robot at version 1.0.0, so Omni converts them on the way in.

### 5. A peak-season view for the forklift team

Make a copy of the peak-season section view in km/h, as YAML, at `generated/section-peak-kmh.yaml`. When you're
done, make sure `section.json` still asks for every robot at version 1.0.0.

In the web app, there's no file to save: look at the section view in km/h instead.

*Covered in: part 6, steps 4 and 5.*

> **Hint:** which version of the robot is in km/h?

<details>
<summary>Show me how</summary>

**Web app**

You can still see the section in km/h. On `part-9-solution`, open `section.json` in the Raw view, change every
`?at=1.0.0` to `?at=1.0.1` and save. Then open the **Composed** tab.

When you're done, right-click `section.json` in the file tree and choose **Rollback**.

> **Not in the web app yet:** saving the composed result to a file, or in another format. To do this step yourself,
> use the AI assistant or command line instructions. Both need the `omni` command: see the setup steps on the `main`
> branch.

**Command line**

Change every `?at=1.0.0` in `section.json` to `?at=1.0.1`, then:

```bash
omni compose section.json --out generated/section-peak-kmh.yaml
```

Then change `section.json` back to `?at=1.0.0`.

**AI assistant:**

> Compose `section.json` with every robot at version 1.0.1, as YAML, and save it to
> `generated/section-peak-kmh.yaml`. Leave `section.json` as it is.

</details>

The picker's aisles should read `05:30: 3.6`. In the web app, they should show `3.6` from `05:30`.

## Checkpoint

Validate the package one last time.

**Web app**

On `part-9-solution`, click the validation badge under the file tree. You should see **6 / 6 files validated**, and
the badge should read **Valid**. You looked at the solution branch, so there's nothing to commit.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **6 passed**. Then save your work:

```bash
git add -A
git commit -m "Ready for peak season"
```

Compare with the solution if you like: `git diff part-9-solution`.

## What you've learned

Congratulations, you've finished the tutorial! Here's everything you used along the way:

| Idea | What it's for | Part |
|------|---------------|------|
| **Package** and **catalog** | Telling Omni which files to look after | 1 |
| **Schema** and **validation** | Describing what a correct file looks like, and catching mistakes | 2 |
| **Model** and **versions** | Rules that can change over time, with every version on record | 3 |
| **Migrations** | Recording each change to the rules, and how to carry files across it | 4 |
| **Versioning by migratability** | PATCH, MINOR or MAJOR, depending on whether files can move forward and back | 4 |
| **Migrating** | Moving files between versions, forwards or back | 5 |
| **References** and **composing** | Building one consistent view from many files, in any version, units or format | 6 |
| **Semantic diff** | Seeing what really changed, separate from how it's written | 7 |
| **Semantic merge** | Combining people's changes, even across versions | 8, 9 |

The big idea running through all of it: because a model records exactly how its rules change, Omni can move
settings between versions **without changing what they mean**. Changing the units of every setting doesn't have to
break anything, and files on different versions can still be compared, combined and merged.

## Where next?

**Web app**

Try Omni on your own settings files:
[connect a GitHub repository](https://omniscient.co.uk/omni/docs/how-to/connect-a-github-repository) that has some,
open it in the web app and click **Initialize Repository**. Then click the gear icon, choose **Manage Tracked Files**
and tick the files you want Omni to look after.

**AI assistant**

In an empty folder, get Omni's own example package to explore:

> Generate Omni's example package in this folder.

Or try Omni on your own settings files, from the folder they're in:

> Make this folder an Omni package, and track the settings files in it.

**Command line**

In an empty folder, get Omni's own example package to explore:

```bash
omni example
```

Or try Omni on your own settings files, from the folder they're in. Track each file by its path:

```bash
omni init
omni track <file>
```

Find out more [about Omni](https://omniscient.co.uk/omni/).
