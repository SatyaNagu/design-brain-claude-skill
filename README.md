<p align="center">
  <img src="assets/banner.svg" alt="Design brain. A Claude skill for designing apps on one screen: a hero, a few choices and a working strip." width="100%">
</p>

# Design brain

A Claude skill that teaches Claude how to design, lay out and build an app the way two real apps were designed: on one screen, around one hero, with every control in sight and none of them the one a template would use.

**[Download design-brain.zip (v1.1.0)](https://github.com/SatyaNagu/design-brain-claude-skill/releases/download/v1.1.0/design-brain.zip)** · [All releases](https://github.com/SatyaNagu/design-brain-claude-skill/releases) · [Changelog](CHANGELOG.md)

## Contents

- [What it is](#what-it-is)
- [What changes when it is installed](#what-changes-when-it-is-installed)
- [When Claude uses it](#when-claude-uses-it)
- [What is inside](#what-is-inside)
  - [The seven words](#1-the-seven-words)
  - [Smart, in full](#2-smart-in-full)
  - [The layout brain](#3-the-layout-brain)
  - [The look and the motion](#4-the-look-and-the-motion)
  - [How an app gets built and shipped](#5-how-an-app-gets-built-and-shipped)
  - [How to take feedback](#6-how-to-take-feedback)
  - [The check before showing anything](#7-the-check-before-showing-anything)
  - [The record](#8-the-record)
  - [Whose name is on the work](#9-whose-name-is-on-the-work)
- [Install](#install)
- [Use it](#use-it)
- [Make it your own](#make-it-your-own)
- [Known limits](#known-limits)
- [What is in this repository](#what-is-in-this-repository)
- [How a release is made](#how-a-release-is-made)
- [Licence](#licence)

## What it is

A skill is a folder of instructions that Claude reads when a task calls for it. This one holds a design sense. It was learned on two apps:

- **Vertex**, a to-do app. A task list sits beside a low-poly 3D object that fills as tasks are done, and an Ideas map is made of nodes and wires.
- **DownBeat**, a photo montage maker. Drop in photos and a song, and the photos cut to the beat.

Both apps went through many rounds where a design was built, shown, rejected, and the reason was said out loud. The skill is what survived those rounds. It is not a style guide written in advance. Every rule in it is there because a design without it was thrown out.

It covers the whole job:

- what the words in a request ("smart", "trendy", "impress me") really ask for
- how to lay out a screen, step by step
- the colours, type, panels, motion and sound
- the order of work from first idea to a published release
- how to read short feedback and what to do about each kind
- a record of what was tried and what won, problem by problem
- whose name goes on the work: yours, and only yours, on every commit and push

## What changes when it is installed

Without the skill, a request like "design a to-do app, make it impressive" tends to get the usual answer: a sidebar, a top bar, a grid of cards, a settings page, a first-run tour, a row of labelled buttons.

With the skill, Claude works differently:

| Without it | With it |
| --- | --- |
| Several pages, tabs and a settings window | One screen. A second place only when the content really is a different place |
| Every part of the screen the same weight | One hero, named first, with the largest and best part of the window |
| A toolbar of buttons away from what they change | Each control on the thing it changes |
| A × beside a +, a "Delete" pill | Deleting takes a deliberate act: hold, drag out, cut the wire |
| Features hidden in right-click menus and keys | Every control visible. Keys and right-click are only a second, faster way |
| A tour or instructions on the empty screen | The empty screen is the app already working on stand-in content |
| A menu of three design options to pick from | One direction, said in a sentence, then built for real |
| A mock-up or a description | A working page, shown with a real screenshot or video |
| Neutral grey or black, decoration for its own sake | A tinted night, with colour, light and motion that come from the content |
| "Warning: 12 items excluded" | A plain sentence: "12 left out" |
| Commits with a co-author line naming an assistant | Commits under your own git name, with no assistant named anywhere |

## When Claude uses it

Claude picks the skill up by itself. It does not have to be named. It comes in when you:

- design, lay out, restyle, review or fix any app, screen, panel, control or interaction
- start a new app, and for the whole way of building it from first idea to release
- ask for something **smart, latest, trendy, user responsive, impressive, eye catching** or **amazing**
- say a design is **boring, common, routine, regular** or **simple**
- say **"think smart"**, **"out of the box"** or **"impress me"**
- ask for a small change too: one button, one empty state, one label
- commit, push, open a pull request, tag or release in any project, design work or not

## What is inside

The skill has one main file, [SKILL.md](SKILL.md), and three reference files that Claude opens only when the task needs them. This keeps the main file short enough to read every time.

### 1. The seven words

The same few words come up in every request. The skill turns each into a test a design has to pass.

| The word | What it means | The test |
| --- | --- | --- |
| **Smart** | The interface does the thinking, so the user does not have to | Can a new user do the main thing in seconds, without reading, searching or being told? |
| **Latest** | Built with what browsers and platforms can do now | Would this have been possible five years ago? If yes, look again |
| **Trendy** | It looks like this year, and like nothing from a template | Could this screen be mistaken for a UI kit or an admin dashboard? If yes, redo it |
| **User responsive** | It answers every touch at once, and it fits any window | Does everything react under the pointer? Does the layout hold at every size? |
| **Impressive** | One strong idea, polished deep | Can you say the one idea in a sentence? |
| **Eye catching** | Colour, light and motion that come from the content | Does the screen look alive in a still picture, and more alive when it moves? |
| **Amazing** | The finish: sound, detail, wording, the last tenth | Is anything on the screen there only because it was easy? |

Smart is the main one. If only one can be got right, it is that one.

### 2. Smart, in full

Smart has two halves, and a design with only one of them is rejected.

**It is not routine.** Built and rejected: a × beside a +, a bottom toolbar of labelled buttons, a dashed "Add something" slot, an options menu, a settings page, stats tiles, filters, a first-run tour, two buttons that do the same thing, a layout copied from a reference picture.

**It is not hidden.** Also built and rejected: a control that exists only on right-click, only as a key, only on hover, or only inside a drawer that has to be opened first.

So a smart control is on the screen, where its effect is, and it is not the control every other app would use.

The skill gives eight moves for getting there, each with a real example:

1. **Show the state where the eye already is.** A play button with a ring that fills as the video plays.
2. **Appear when needed, be gone when not.** "Fit all 36 photos" shows only when photos are being left out.
3. **One thing, two jobs.** A fade control: click turns it on or off, drag sets its length.
4. **Take the meaning from the product's own idea.** Vertex is about a point in 3D space, so it has sockets, wires and coordinates.
5. **The app decides what it can.** Every choice the app makes well is a control that is never drawn.
6. **Borrow from tools the user already knows.** Drag a number to change it, as in Blender.
7. **Say it once, then be quiet.** After an update, one note says what changed, and it never comes back.
8. **Show, do not explain.** The empty screen plays a demo instead of showing instructions.

### 3. The layout brain

This is the main part of the skill. Fourteen rules, worked through in order for any new screen, and used as the checklist when a layout feels wrong.

| # | Rule | In short |
| --- | --- | --- |
| 1 | One screen | No pages, no tabs, no settings window |
| 2 | Find the hero and give it the room | Name the one thing the app shows, and make everything else serve it |
| 3 | Three zones at most | The hero, the few choices, the working strip |
| 4 | Count the decisions | One visible control for each decision the user truly has to make, then cut the list again |
| 5 | Put each control where its effect is | On the thing it changes, not in a bar somewhere else |
| 6 | One way in for each action | A key that does the same thing is fine. A second button is not |
| 7 | Big targets, well apart | Nothing destructive beside something constructive |
| 8 | Direct handling over forms | If it can be dragged, let it be dragged. Text boxes are the last resort |
| 9 | Nothing opens by itself | Nothing pops up, slides in or starts unasked |
| 10 | The layout follows the content and the window | Rearrange, do not only shrink, and animate the change |
| 11 | State in plain words, as a sentence | "8 come round again", "3 tasks left" |
| 12 | Real data has to look as good as the demo | Test with full, awkward, real-sized data |
| 13 | Plan the clean screen | If controls can be hidden, decide what must stay |
| 14 | The empty state is the app working | Stand-in content already playing, and a short title saying what to drop in |

### 4. The look and the motion

In [references/look-and-motion.md](references/look-and-motion.md), with exact values.

- **Colour.** A plum-tinted night, never neutral black or grey. Lilac `#b4a5ff` is the resting accent, rose `#ff4f7b` the warm one, and orange `#ffa24a` means focus and nothing else. The main accent is taken from what the app is showing, so the interface changes colour with its content.
- **Type.** Figtree for body text, and one characterful variable display font per app. Fonts are bundled so the app works offline. Numbers that change use tabular figures so they do not jump.
- **Panels and light.** Glass that needs no blur: a faint white gradient over a half-clear dark fill, a one-pixel light inner edge and a deep soft shadow. Large radii. The window is lit by the content on screen.
- **Motion.** One easing for presses and arrivals, `cubic-bezier(0.23, 1, 0.32, 1)`. Every press answers. Things move only because something happened. Calm passages stay calm, fast ones must not strobe, and reduced motion is respected.
- **Sound.** Made in code with no audio files, where it fits the app, with one key to mute.
- **What "latest" means in practice.** View transitions, `@property`, container queries, `dvh` units, variable fonts, Canvas, WebGL, Web Audio, WebCodecs and Web Workers, each checked on both Windows and Mac.
- **What to avoid.** Stat-card grids, sidebars of sections, top bars of menus, gradients that mean nothing, many accents at once, and anything that looks like a UI kit.

### 5. How an app gets built and shipped

In [references/build-and-ship.md](references/build-and-ship.md).

The loop:

1. **Listen for the idea.** A feeling and a few words, not a spec.
2. **Propose one direction.** Not a menu of options.
3. **Build it for real in the browser first.** A working page, not a mock-up.
4. **Show it working.** A real screenshot, or a video for anything that moves or sounds.
5. **Take the verdict.**
6. **Lock what is loved.** Tag the liked version before changing anything.
7. **Then desktop, then publish.** Every small update is committed and pushed as it is done. Every release needs a yes of its own.

The file also holds the starting stack (React, strict TypeScript, Vite, Tauri 2, MSI for Windows, one universal DMG for Mac, GitHub Actions), the principles of the code (everything runs on the user's own computer, the page does the work, one source of truth for what is shown, never write over the user's files), how to test without touching the user's installed app or data, and the rules for versions, README, changelog and publishing.

### 6. How to take feedback

Verdicts are short, and each kind calls for a different response.

| The verdict | What it means | What Claude does |
| --- | --- | --- |
| "Love it", "amazing now" | Keep it | Tags it and builds on it |
| "Boring", "common", "routine", "simple" | The idea is ordinary | Throws the idea out and finds a smart one. Does not tweak |
| "Think smart", "out of the box", "impress me" | An idea not seen before is wanted | Goes back to the eight moves, starting from the product's own meaning |
| "I don't like it", "remove it" | Gone | Removes it cleanly and fully, with no switch left behind |
| "It got worse, undo" | The last change failed | Reverts exactly. A better score on its own check does not outrank the eye |
| A screenshot with "look at this" | Something real is wrong | Reproduces it with the same data and fixes the cause |
| A correction halfway through | The request was misread | Stops, says the rule back in one plain sentence, gets a yes, then builds |

### 7. The check before showing anything

Twelve questions Claude answers before it shows a design. If an answer is no, it fixes that first. Among them: can the one strong idea be said in a sentence, is every control visible, does each control sit on the thing it changes, was it tested with full, messy, real-sized data, and is it being shown running.

### 8. The record

In [references/what-we-learned.md](references/what-we-learned.md). Two tables, one per app, with a row for each design problem: what was tried and rejected, what was said about it, and what won. There are about 35 rows. A few of them:

| Problem | Tried and rejected | What won |
| --- | --- | --- |
| Adding a feature to a map | A bottom action bar, a dashed "Add a feature" slot, a + on hover | A socket on every node: pull a wire out to grow a feature |
| Deleting a feature | A × on the node, a "Delete" pill, a right-click menu only | Scissors on the wire, and a bin tab on the feature |
| Showing the version | Plain text | Written as vertex coordinates in the corner, rolling to the plain version on hover |
| The end fade of a video | A checkbox and a number field | One control: click for on or off, drag for seconds |
| Export progress | A separate bar | The export button itself fills |
| The empty screen | Instructions | A stand-in beat already playing stand-in pictures |

The file ends with two short lists: patterns that keep winning and patterns that keep losing. When Claude meets a problem that looks familiar, it starts from the row that won.

### 9. Whose name is on the work

This part is not about design. It holds for every project, whenever anything is committed, pushed, tagged or released.

The developer is whoever is using the skill. The project is theirs, and it goes out under their name. That means you, not the author of this skill.

| Rule | What Claude does |
| --- | --- |
| Use the git identity already on the machine | Reads `git config user.name` and `user.email` and commits under them. Never changes them, never overrides them, never makes one up. If none is set, it asks |
| Push with the developer's own sign-in | Pushes to the account or organisation the project belongs to, and to no one else's |
| Name no assistant, anywhere | No `Co-Authored-By` line, no "Generated with" line, and no tool named as author or helper in a commit, pull request, tag, release note, README, changelog or comment |
| Keep tool folders out | `.claude/` and folders like it go in `.gitignore` |
| Check before every push | Reads the author and full message of every outgoing commit, and fixes any that break the rules before they are published |

A project that is about a tool may still name it as its subject, as this page does. What is never written is that a tool did the work.

**Every small update is committed and pushed.** The developer's work should show in the repository as it happens, so the history and the commit count show everything they did.

| Rule | What Claude does |
| --- | --- |
| One small update, one commit | Commits each change on its own as soon as it works, and does not save several up into one large commit |
| Push straight after committing | Pushes to the branch being worked on in the developer's own repository, without waiting for a yes |
| Every commit is a real change | No empty commits, no change made only to have something to commit, and no single change cut into pieces to raise the count |
| Each commit leaves the project working | With a plain message that says what changed |
| A rejected change is undone with a new commit | Uses `git revert`, and never rewrites what was pushed |
| Still ask first | Before a release or version tag, a force push, anything that deletes, the first push of a new repository, a push that makes private work public, and any push to a repository that is not the developer's own |

A skill is read only when a task calls for it, so the skill also offers, once and with your yes, to turn the added lines off in Claude Code's own settings. That covers the commits made while the skill is not in use. To do it yourself, see [Keep your name on every commit](#keep-your-name-on-every-commit).

## Install

The skill is one folder named `design-brain`. Put it where Claude looks for skills.

### Claude Code, for every project

Download the zip from the link at the top and unpack it so the folder ends up here:

| System | Folder |
| --- | --- |
| Windows | `%USERPROFILE%\.claude\skills\design-brain` |
| Mac and Linux | `~/.claude/skills/design-brain` |

Or clone the repository straight into place.

Windows (PowerShell):

```powershell
git clone https://github.com/SatyaNagu/design-brain-claude-skill.git "$env:USERPROFILE\.claude\skills\design-brain"
```

Mac and Linux:

```bash
git clone https://github.com/SatyaNagu/design-brain-claude-skill.git ~/.claude/skills/design-brain
```

Start a new session afterwards. To update a cloned copy later, run `git pull` in that folder.

### Claude Code, for one project only

Put the same folder inside the project instead:

```
your-project/.claude/skills/design-brain/
```

### The Claude apps

In the Claude desktop or web app, open the settings, go to Skills, and upload `design-brain.zip` as it is. Do not unpack it first.

### Check it is there

Ask Claude: "Which skills do you have?" `design-brain` should be in the list.

### Keep your name on every commit

The skill keeps assistant names out of your commits whenever it is in use. To make that hold for every commit Claude Code makes, in every project, add this to your user settings file:

| System | File |
| --- | --- |
| Windows | `%USERPROFILE%\.claude\settings.json` |
| Mac and Linux | `~/.claude/settings.json` |

```json
{
  "attribution": { "commit": "", "pr": "" }
}
```

If the file already holds other settings, add the `attribution` line beside them. On Claude Code 2.1.281 or later, `"attribution": false` does the same and also drops the session link.

Use the user file, not a project's `.claude/settings.json`. A project file is committed with the project, which would put a tool's folder in your repository.

Your name and email come from git itself. Check them once:

```bash
git config --global user.name
git config --global user.email
```

## Use it

Ask the way you would normally ask. A few requests that bring the skill in:

- "Design a habit tracker. Think smart, impress me."
- "This screen is boring and common. Redo it."
- "Lay out a one-screen music player."
- "Review this layout and tell me what is wrong with it."
- "The delete button is too close to add. Fix it in a smart way."
- "Start a new desktop app with me for sorting photos."

What to expect back: one direction said in a sentence or two, a working page in the browser, and a real picture or video of it running. Then say what you think. Short verdicts are enough, and the skill tells Claude how to read each one.

## Make it your own

The skill was written for one person's taste. It speaks to Claude about "the owner", and its examples are that person's two apps. It works as it is if you like the same things: one screen, direct handling, a dark tinted look, no tours and no settings pages.

To fit it to yourself, fork the repository and change:

- **The description at the top of `SKILL.md`.** It decides when Claude picks the skill up. Put your own trigger words there.
- **"What the owner's words mean".** Replace the seven words with the ones you use, and write a test for each.
- **`references/look-and-motion.md`.** Your palette, your fonts, your easing.
- **`references/build-and-ship.md`.** Your stack and your rules for pushing and releasing.
- **`references/what-we-learned.md`.** Start it empty and add a row each time a design is rejected and a better one wins. This file is where the skill gets its judgement, so it is worth keeping up.

The layout brain and the eight moves are general. Most people will want to keep them.

## Known limits

- **It is one person's taste, not a universal rule.** It will steer Claude away from dashboards, admin panels and multi-page apps. If that is what you need, this is the wrong skill.
- **It is aimed at apps.** Desktop and browser apps with one main screen. It has little to say about marketing sites, documents or slides.
- **The look is dark.** There is no light theme in it.
- **The stack is a starting point.** React, Vite and Tauri are named because both apps used them. The layout rules do not depend on them.
- **It guides, it does not check.** The skill is instructions. Nothing in it runs or tests a design, and the result is still judged by your eye.
- **Small updates are pushed without asking.** With this skill installed, Claude pushes each small commit to your own repository as it goes. If you want to approve every push, remove the "Commit and push every small update" part of `SKILL.md`.
- **The name rule reaches only what Claude writes.** The setting covers commits and pull requests made through Claude Code. It does not change what other tools add, and it does not rewrite commits that are already published.
- **Not checked in the Claude apps for this release.** It was made and used in Claude Code. The upload route uses the same folder, but has not been tried with this version.

## What is in this repository

```
design-brain-claude-skill/
├── SKILL.md                      The skill: the words, the layout brain, the loop, the checks
├── references/
│   ├── look-and-motion.md        Colour, type, panels, motion, sound, exact values
│   ├── build-and-ship.md         The order of work, the stack, testing, versions, publishing
│   └── what-we-learned.md        What was tried, what was said, what won
├── assets/
│   └── banner.svg                The picture at the top of this page
├── .github/workflows/
│   └── release.yml               Packs the zip and publishes a release when a version tag is pushed
├── CHANGELOG.md                  What changed in each version
├── LICENSE                       The MIT licence
└── README.md                     This page
```

Only `SKILL.md` and `references/` are the skill. The release zip holds those and the licence, inside a `design-brain` folder.

## How a release is made

1. Add the new version's notes to `CHANGELOG.md` under a `## vX.Y.Z` heading.
2. Point the download link at the top of this page to the new version.
3. Commit and push to `main`.
4. Tag that commit and push the tag:

   ```bash
   git tag v1.1.0
   git push origin v1.1.0
   ```

The workflow packs `design-brain.zip`, takes that version's notes from the changelog and publishes the release. A published tag is never moved or deleted.

## Licence

[MIT](LICENSE). You may use the skill, change it, fork it and share it, as long as the copyright and licence notice stay with it.
