# Part 8 — 1 robot, 2 operators

> New here? Start with the welcome page on the `main` branch to get set up.

## Scenario example

You and the operations lead have both been busy with the picker:

- **You** want its day speed in the aisles to start at 05:30 instead of 06:00, when the early pickers arrive.
- **The operations lead** has installed the update on the picker, the next stage of your rollout, so its settings
  file is now in **km/h**, like the pallet mover's.

You each made your change on your own copy of the settings. The operations lead's update is waiting on the
`part-8-ops-lead` branch. Now the two have to be brought together.

## New ideas

- **Branch** — a separate line of changes to the same files. You're working on `part-8`; the operations lead made
  their change on `part-8-ops-lead`.
- **Merging** — combining the changes from two branches. A merge looks at three versions of a file:
  - the **base**: the file as it was before either of you changed it,
  - the **local** version: yours, and
  - the **remote** version: the one being merged in, the operations lead's.
- **Conflict** — when a merge can't work out how to combine the changes by itself, and asks a person to decide.
- **Semantic merge** — merging by what the settings *mean*, rather than line by line. Omni understands that your
  change and the operations lead's are about different things: *when* the day speed starts, and *which units* the
  file uses. And it knows how to translate one version of the file into another, so it can combine them.
- **Merge driver** — a tool that git hands files to when merging them. You'll make Omni the merge driver for the
  robot files.

This part uses `git`, the tool that keeps track of the tutorial's branches, as well as Omni. If you're using an AI
assistant, it can run the `git` commands for you.

## Steps

### 1. Make your change

In `robots/picker.yaml`, in the aisles, change `"06:00": 1.0` to `"05:30": 1.0`:

```yaml
zones:
  aisles:
    "05:30": 1.0
    "22:00": 0.5
```

Save it as a commit on your branch:

```bash
git commit -am "Start the picker's day speed at 05:30"
```

**AI assistant** — or ask:

> In `robots/picker.yaml`, change the aisles' 06:00 to 05:30, keeping the speed at 1.0, and commit it with the
> message "Start the picker's day speed at 05:30".

**Web app**

On the `part-8` branch, open `robots/picker.yaml` in the Raw view, make the change and save. Then commit it from the
commit panel with the message "Start the picker's day speed at 05:30".

> The web app saves this line as `05:30: 1`, without quotes and with `1.0` as `1`. It's the same time and the same
> speed.

### 2. See the operations lead's change

**Web app**

On GitHub, open `github.com/<your-username>/omni-tutorial-robotics/compare/part-8...part-8-ops-lead` to see what the
operations lead changed in `robots/picker.yaml`.

**AI assistant**

> Show me the latest commit on the `part-8-ops-lead` branch with git.

**Command line**

```bash
git show part-8-ops-lead
```

The operations lead migrated the picker to version 1.0.1, just as you did for the pallet mover in part 5. The
`$schema` line now says `1.0.1`, and every speed has been converted to km/h: 1.0 became 3.6, and 0.5 became 1.8.

To git, that's a change to almost every line in the file.

### 3. Try an ordinary merge

Merge the operations lead's branch into yours:

```bash
git merge part-8-ops-lead
```

**AI assistant** — or ask:

> Merge the `part-8-ops-lead` branch into this one with git.

**Web app**

On GitHub, open a pull request from `part-8-ops-lead` into `part-8`: go to
`github.com/<your-username>/omni-tutorial-robotics/compare/part-8...part-8-ops-lead` and click **Create pull
request**. Check the base repository is your fork, not `omniscient-public/omni-tutorial-robotics`.

GitHub reports that the branch has conflicts that must be resolved. Click **Resolve conflicts** to see both versions
of the aisles between conflict markers, as git shows them below.

Git stops with a conflict:

```text
CONFLICT (content): Merge conflict in robots/picker.yaml
Automatic merge failed; fix conflicts and then commit the result.
```

Open `robots/picker.yaml`:

```text
$schema: omni:local/robot_model?schema=1.0.1
name: Picker
zones:
  aisles:
<<<<<<< HEAD
    "05:30": 1.0
    "22:00": 0.5
=======
    06:00: 3.6
    22:00: 1.8
>>>>>>> part-8-ops-lead
  packing:
    06:00: 3.6
    22:00: 1.8
```

Git merges line by line. Where only the operations lead changed a line, it took their version: the `$schema` line
and packing. Where you both changed the aisles, it has put both versions between markers, `<<<<<<<` to `>>>>>>>`,
and wants you to choose.

> If you used the web app, your conflict on GitHub also covers `packing`. You didn't change its speeds, but the web
> app rewrote those lines when it saved the file, and a line-by-line merge can't tell the difference.

### 4. Resolve it by hand, and see what goes wrong

The obvious way to resolve it is to keep your aisles, since the operations lead didn't mean to change the times.
Edit the aisles to keep just your two lines, deleting the markers and the operations lead's lines:

```yaml
  aisles:
    "05:30": 1.0
    "22:00": 0.5
```

Now validate the picker.

**Web app**

Don't commit this resolution on GitHub. Read on to see why: keeping your lines would put m/s speeds into a km/h file.

> **Not in the web app yet:** validating a merge result with Omni. To do this step yourself, use the AI assistant or
> command line instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Validate `robots/picker.yaml` with Omni.

**Command line**

```bash
omni validate robots/picker.yaml
```

It fails:

```text
FAIL robots/picker.yaml
MINIMUM must be >= 1.8
> 5 |     "05:30": 1.0
```

(The `0.5` on the next line fails in the same way.)

The file says it's on version 1.0.1, which is in km/h, but your aisles lines are still in m/s. You've just set the
picker to crawl at 1.0 km/h, about 0.3 m/s, slow enough to block the aisle. Thankfully, the rules from part 2
caught it. To fix it by hand, you'd have to convert your speeds yourself, and that's an easy mistake to make, or to
miss.

Abandon this merge, putting everything back as it was before step 3:

```bash
git merge --abort
```

In the web app, leave GitHub's conflict editor without committing, and close the pull request without merging it.

### 5. Make Omni the merge driver

Tell git to hand robot files to Omni when merging them. It takes two parts.

**Web app**

GitHub merges pull requests line by line and can't use Omni as its merge tool. Making Omni the merge driver is done
with git, in your own copy of the repository.

> **Not in the web app yet:** merging with Omni. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**Command line**

First, tell git that robot files use a merge driver called `omni`, by adding this line to the end of the
`.gitattributes` file at the top of the repository:

```text
robots/* merge=omni
```

Commit it:

```bash
git commit -am "Merge robot files with Omni"
```

Second, tell git what the `omni` merge driver does:

```bash
git config merge.omni.name "Omni semantic merge"
git config merge.omni.driver "omni merge --base %O --local %A --remote %B --out %A"
```

Git fills in `%O`, `%A` and `%B` with the base, your version and the other version.

**AI assistant** — or ask for all of this at once:

> Make Omni the git merge driver for the files in `robots`: add `robots/* merge=omni` to `.gitattributes` and
> commit it, then configure the `omni` merge driver to run
> `omni merge --base %O --local %A --remote %B --out %A`.

> The `.gitattributes` line is part of the repository, so it's shared with anyone who clones it. The `git config`
> settings only apply to your copy, so everyone who wants to merge with Omni runs those two commands themselves.

### 6. Merge again

**Web app**

Merging the pull request on GitHub would give you the conflict from step 3 again, because GitHub doesn't use Omni as
its merge tool. To see what Omni's merge produces, choose `part-8-solution` from the branch selector. Read on, but
don't commit anything on that branch.

> **Not in the web app yet:** merging with Omni. To do this step yourself, use the AI assistant or command line
> instructions. Both need the `omni` command: see the setup steps on the `main` branch.

**AI assistant**

> Merge the `part-8-ops-lead` branch into this one with git.

**Command line**

```bash
git merge part-8-ops-lead --no-edit
```

This time there's no conflict:

```text
Auto-merging robots/picker.yaml
Merge made by the 'ort' strategy.
```

Open `robots/picker.yaml`:

```yaml
$schema: omni:local/robot_model?schema=1.0.1
name: Picker
zones:
  aisles:
    05:30: 3.6
    22:00: 1.8
  packing:
    06:00: 3.6
    22:00: 1.8
```

Both changes are there. The picker is on the operations lead's update, in km/h, **and** its day speed starts at
05:30 in the aisles. Look at the speed: `3.6`. Omni brought your change across the version change, converting your
1.0 m/s to 3.6 km/h on the way.

That's what makes this a *semantic* merge. Git saw two sets of edited lines. Omni saw two changes in meaning, a new
time and a change of units, and because the robot model records exactly how to translate a file between versions,
it could apply your change in the operations lead's units.

Validate the package. You should see **6 passed** (in the web app, on `part-8-solution`, **6 / 6 files validated**).

### When Omni can't decide

Sometimes two people really do want different things: the safety lead sets the aisles at 06:00 to 0.5 m/s to
protect people on foot, and the operations lead sets the same time to 1.5 m/s to keep stock moving. No tool can
know which of them is right. Omni reports:

```text
Failed to automatically resolve merge conflicts
```

and git marks the file as conflicted, for the two of them to sort out. Omni only merges automatically when the
changes can be combined without anyone losing what they asked for.

## Checkpoint

Validate the package.

**Web app**

Do this on the `part-8-solution` branch, which has the merged picker. Click the validation badge under the file tree.
You should see **6 / 6 files validated**, and the badge should read **Valid**.

**AI assistant**

> Validate the whole Omni package.

**Command line**

```bash
omni validate
```

The AI assistant and command line should report **6 passed**.

`robots/picker.yaml` should be on version 1.0.1, with the aisles at `05:30: 3.6` and `22:00: 1.8`.

## What you learned

- **Merging** combines two sets of changes to the same file, using three versions: the **base**, the **local** and
  the **remote**.
- An ordinary merge works line by line. A change of version rewrites almost every line, so it conflicts with nearly
  any other change, and resolving it by hand means translating between versions yourself.
- **`omni merge`** merges by meaning. It can combine a change to the settings with a change of version, carrying
  your change into the new version, units and all.
- A **merge driver** makes git use Omni automatically for the files you choose.
- When two changes really do clash, Omni leaves the decision to you.

## Next

Your work is already committed. Move on to part 9, the last part. In the web app, choose `part-9` from the
branch selector. Otherwise:

```bash
git switch part-9
```

Not sure you got it right? Compare with the solution: `git diff part-8-solution`.
