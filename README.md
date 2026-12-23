# Omni tutorial: the robot depot

Welcome! This hands-on tutorial teaches you **Omni** by using it to look after the robots in one section of a
warehouse depot.

## The context

You've just taken over the online-orders section of a distribution depot, where orders are picked and packed for home
delivery. Four robots move stock between its zones: goods-in, the aisles, packing and dispatch. Each robot has a
small settings file that sets its top speed in each zone, shift by shift.

The robots came from different suppliers, so their files don't all look the same: some are YAML and some are JSON.
Some of them contain mistakes. Over the course of the tutorial, the fleet software supplier releases an update that
switches every speed from metres per second to kilometres per hour, and the operations lead starts changing the
settings too. Then peak season arrives.

Omni helps you keep all of this organised, correct and consistent.

## What is Omni?

Omni manages **settings files** (also called configuration, or config, files). It can:

- keep track of which settings files you have,
- check them for mistakes,
- describe what a correct file looks like, and how that changes from version to version,
- move files from one version to another — forwards and backwards,
- combine many files into one,
- show what really changed between two files, and
- merge two people's changes to the same file.

You don't need to be a programmer to follow along. If you can read a list of zones, shift times and speeds, you can
do this tutorial.

## Three ways to use Omni

Omni can be used in any of these three ways. Pick whichever suits you — or try more than one.

| Way | Good for | What you need |
|-----|----------|---------------|
| **Web app** | Anyone; nothing to install | A GitHub account, and access to Omni |
| **AI assistant (MCP)** | Asking for things in plain English | An AI assistant that supports MCP, such as Claude, and the `omni` command |
| **Command line (CLI)** | Developers who like a terminal | The `omni` command installed |

Access to all three is granted on request, so [request access](https://omniscient.co.uk/omni/#request-access) before
you start.

Parts 3, 4 and 6 to 9 have some steps the web app can't do yet. There you can look at the finished result, or switch
to one of the other two ways.

## Getting set up

### 1. Fork this repository

Click **Fork** at the top of this page on GitHub. This gives you your own copy to work in.
Untick **Copy the `main` branch only** before you create the fork: the tutorial's parts each live on their own branch,
so you need them all.

### 2. Connect your chosen way of working

**Web app**

Log in to the Omni web app at [staging.omni-clm.com](https://staging.omni-clm.com) with your GitHub account. Omni is
in limited access, so if this is your first time, [request access](https://omniscient.co.uk/omni/#request-access)
first.

Then give the Omni GitHub App access to your fork: see [Connect a GitHub
repository](https://omniscient.co.uk/omni/docs/how-to/connect-a-github-repository). Your fork appears in the
repository list on the Omni homepage. Click it to open it.

**AI assistant (MCP)** and **Command line (CLI)**

1. Request access. The Omni command line tool is in limited access:
   [request access](https://omniscient.co.uk/omni/#request-access) and we'll email you when it's ready.

2. Install Omni. Once you have access, run the command for your computer. On macOS or Linux:

   ```bash
   curl -fsSL https://install.omni-clm.com | OMNI_STAGING=1 bash
   ```

   On Windows, in PowerShell:

   ```powershell
   $env:OMNI_STAGING = "1"; irm https://install.omni-clm.com/install.ps1 | iex
   ```

   The installer then waits for you to download Omni from Google Drive:

   - **macOS or Linux:** your browser opens. Sign in with the Google account that was given access, and download the
     file.
   - **Windows:** open the Google Drive folder that was shared with you, and download the zip file the installer names.

   Save the file to your Downloads folder and keep the terminal open: the installer finds the file and finishes by
   itself. Then open a new terminal and check that it worked:

   ```bash
   omni --version
   ```

3. Clone your fork and open the folder:

   ```bash
   git clone https://github.com/<your-username>/omni-tutorial-robotics.git
   cd omni-tutorial-robotics
   ```

4. **AI assistant only:** connect Omni to your assistant. For Claude Code:

   ```bash
   claude mcp add omni -- omni mcp
   ```

   Other assistants: run `omni mcp --help` for their setup commands.

## How the tutorial works

The tutorial is split into **parts**. Each part lives on its own **branch** of this repository, and each one starts
from where the previous part finished. The instructions for a part are in the `README.md` on its branch.

| Part | Branch | What you'll learn |
|------|--------|-------------------|
| 1 | `part-1` | **What have we got?** Packages and tracking your files |
| 2 | `part-2` | **Catching mistakes** Rules (schemas) and validation |
| 3 | `part-3` | **Describing a robot properly** Models and versions |
| 4 | `part-4` | **A software update** Migrations: how a model changes over time |
| 5 | `part-5` | **Updating a device** Moving files between versions, forwards and back |
| 6 | `part-6` | **One view of the whole section** References and composing |
| 7 | `part-7` | **What changed?** Comparing files |
| 8 | `part-8` | **1 robot, 2 operators** Merging changes |
| 9 | `part-9` | **Peak season** Putting it all together |

To start a part, switch to its branch:

```bash
git switch part-1
```

(In the web app, choose the branch from the branch selector.)

### Stuck?

Every part has a matching `part-N-solution` branch showing what things should look like at the end. To compare your
work with it:

```bash
git diff part-1-solution
```

In the web app, compare the two branches on GitHub instead: open
`github.com/<your-username>/omni-tutorial-robotics/compare/part-1-solution..part-1`.

Because each part starts fresh from the previous part's solution, you can always move on — even if your attempt
didn't quite work out.

When you're ready, switch to `part-1` to begin.
