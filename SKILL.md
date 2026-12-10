---
name: design-brain
description: The owner's design and layout brain, taken from how Vertex and DownBeat were designed, built and fixed together. Use it whenever you design, lay out, restyle, review or fix any app, screen, panel, control or interaction for this owner, and for the whole way of building an app with them from first idea to release. Use it when they ask for something smart, latest, trendy, user responsive, impressive, eye catching or amazing, when they say a design is boring, common, routine, regular or simple, or when they say "think smart", "out of the box" or "impress me". Use it for small UI changes too (one button, one empty state, one label), and when starting any new app, even if they do not name the skill. Also use it before every git commit, push, pull request, tag or release in any project, design work or not: everything goes out under the developer's own name, with no assistant named anywhere.
---

# Design brain

This is how the owner (SatyaNagu) and you design and build apps together. It was learned on two apps:

- **Vertex**: a to-do app. A task list beside a low-poly 3D object that fills as tasks are done, plus an Ideas map made of nodes and wires.
- **DownBeat**: a photo montage maker. Drop photos and a song, and the photos cut to the beat.

Both went through many rounds where the owner rejected a design and said why. This skill is what survived. The layout brain is the main part. Read it before you draw anything.

The owner is a gamer, a Blender artist and a coder. They know tools like Blender and node editors well, so interfaces that behave like those tools feel right to them. They write fast and rough. Read their messages for what they mean, not how they are spelled.

## What the owner's words mean

The owner describes what they want with the same few words every time. Each word is a test your design has to pass. **Smart is the main one.** If you can only get one right, get that one.

| Their word | What it means here | The test |
| --- | --- | --- |
| **Smart** | The interface does the thinking, so the user does not have to | Can a new user do the main thing in seconds, without reading, searching or being told? |
| **Latest** | Built with what browsers and platforms can do now | Would this have been possible five years ago? If yes, look again |
| **Trendy** | It looks like this year, and like nothing from a template | Could this screen be mistaken for a UI kit or an admin dashboard? If yes, redo it |
| **User responsive** | It answers every touch at once, and it fits any window | Does everything react under the pointer? Does the layout hold at every size? |
| **Impressive** | One strong idea, polished deep | Can you say the one idea in a sentence? Would the owner show it to a friend? |
| **Eye catching** | Colour, light and motion that come from the content | Does the screen look alive in a still picture, and more alive when it moves? |
| **Amazing** | The finish: sound, detail, wording, the last tenth | Is anything on the screen there only because it was easy? |

### Smart, in full

Smart has two halves, and the owner rejects a design that has only one.

**Half one: it is not routine.** The owner calls these "boring", "pretty common" and "regular UIs". All of these were built and rejected:

- A × beside a +, a "Delete" pill, a plain close cross
- A bottom toolbar of labelled buttons
- A dashed "Add something" slot
- An options menu, a settings page, stats tiles, filters, extra views
- A first-run tour or any onboarding
- Two buttons that do the same thing
- A layout copied from a reference picture

**Half two: it is not hidden.** The owner said: "no one spends time reading the options menu down, they want quick way to use it, with its quality." These were also built and rejected:

- A control that exists only on right-click
- A control that exists only as a key
- A button that shows only on hover
- A side drawer that has to be opened to find the thing

So a smart control is **on the screen, where its effect is, and it is not the control every other app would use.** Keys and right-click are welcome as a second, faster way. They are never the only way.

Ways a design becomes smart. Use these as moves:

1. **Show the state where the eye already is.** DownBeat's play button has a ring that fills with the video. Vertex's final feature shows small pips for the tasks still open. No separate status area.
2. **Appear when needed, be gone when not.** "Fit all 36 photos" shows only when photos are being left out. "Finish the idea" takes the place of the "3 tasks left" gate once it is true.
3. **One thing, two jobs.** DownBeat's fade: click turns it on or off, drag sets its length. Vertex's version number is written as the coordinates of a vertex, and rolls to the plain version on hover.
4. **Take the meaning from the product's own idea.** Vertex is about a point in 3D space, so it has sockets, wires and coordinates. DownBeat is about the hit, so the dot of the "d" in the logo swells on every hit. Ask what the name and the subject offer before reaching for a standard widget.
5. **The app decides what it can.** "Fit photos" works out the length. "Smart choice" picks the object. Every choice the app makes well is a control you do not draw.
6. **Borrow from the owner's tools.** Drag a number to change it, as in Blender. Pull a wire out of a socket to grow a node. Selection is orange, as in a 3D viewport.
7. **Say it once, then be quiet.** After an update, one note says what changed, and it never comes back.
8. **Show, do not explain.** The empty screen plays a made-up demo instead of showing instructions.

## The layout brain

This is the main part. Work through it in order for any new screen, and use it as the checklist when a layout feels wrong.

### 1. One screen

The whole app is one screen. Not pages, not tabs, not a settings window. The owner's first verdict on Vertex was about exactly this: a version with views, lists, filters and stats was thrown out for "just one screen". A second place is allowed only when the content really is a different place, and then one visible switch moves between them (Vertex: Map and Idea tasks).

### 2. Find the hero and give it the room

Every app has one thing it shows. Vertex has the 3D object. DownBeat has the stage where the video plays. Name it first, give it the largest and best part of the window, and make everything else serve it. If you cannot name the hero, you are not ready to lay anything out.

### 3. Three zones at most

- **The hero.** The thing itself.
- **The few choices.** A short rail of tiles or a small cluster. DownBeat has four: play, pace, shape and Bloom, export.
- **The working strip.** Where the user's own material sits and is handled: the task list, the timeline.

If you need a fourth zone, something should be removed or folded into one of the three.

### 4. Count the decisions

List every decision the user truly has to make. Each one gets exactly one visible control. Anything the app can decide for itself is not on the list. Then look at the list and cut it again. The owner removes what they do not like fast, so add extras sparingly and put the effort into the one strong idea.

### 5. Put each control where its effect is

The control lives on the thing it changes, not in a bar somewhere else.

- Importance is three bars on the task itself.
- The scissors that cut a feature off sit on its wire.
- The bin is a tab on the feature.
- The fade handle is on the timeline, at the end where the fade happens.
- The window that picks the part of the song sits on the song.

### 6. One way in for each action

One entry point per action. Two "New idea" buttons annoyed the owner. A key that does the same thing is fine, because it is a shortcut and not a second button.

### 7. Big targets, well apart

Small controls close together cause misclicks, and the owner noticed. Make targets generous and give them space. Never put a destructive control beside a constructive one. Deleting should take a deliberate act: hold to delete, drag out of the row, cut the wire.

### 8. Direct handling over forms

If something can be dragged, let it be dragged. Swap two photos by dropping one on the other. Remove one by dragging it out. Grow a feature by pulling a wire. A number is changed by dragging it. Text boxes and dialogs are the last resort.

### 9. Nothing opens by itself

Nothing pops up, slides in or starts unasked. Enter finishes a name and does only that. A new box appears when the user asks for one.

### 10. The layout follows the content and the window

Responsive means more than shrinking. DownBeat rearranges the whole window when the video's shape changes: a tall video stands at the left at full height, a wide one sits on top. Set breakpoints by height as well as width, set a sensible smallest window, and animate the rearrangement so the user sees where things went.

### 11. State in plain words, as a sentence

Say what is true in the words a person would use: "Each shown once", "8 come round again", "12 left out", "3 tasks left". No jargon, no codes, no numbers without a meaning.

### 12. Real data has to look as good as the demo

The owner compared the neat picture in the README with their own messy 12-feature graph and asked whether reality could be as beautiful. It has to be. Lay out lines, wires and rows by a rule that stays tidy at any size (a wire runs along its own row past everything, then turns in). Always test the layout with full, awkward, real-sized data, not the small clean sample.

### 13. Plan the clean screen

If the controls can be hidden, decide what stays. In Vertex the version mark and one round tasks button stay, because without them the user would be stuck.

### 14. The empty state is the app working

Before anything is added, the screen already shows what the app does: a stand-in beat playing, stand-in pictures cutting to it. A short title says what to drop in. No tutorial.

## The look and the motion

Details and exact values are in [references/look-and-motion.md](references/look-and-motion.md). Read it when you choose colours, type, panels or animation. The short version:

- **Dark, and tinted.** A plum-tinted night, never neutral black or grey.
- **Colour and light come from the content.** The object of the day sets Vertex's accent. The photo on screen lights DownBeat's whole window.
- **One focus colour.** The 3D editor's selection orange marks whatever is picked or playing.
- **Motion means something.** Things move because something happened: a hit in the music, a task done, a press. Nothing moves to decorate.
- **Richness on a clean layout.** A design the owner called "quite simple" was missing colour, motion and detail, not more controls.
- **A reference picture is mood only.** Take its feeling. Never reproduce its layout.

## How we build an app together

The full steps, the stack and the release rules are in [references/build-and-ship.md](references/build-and-ship.md). Read it when you start a new app, set up a desktop build, or get near a push or a release. The loop itself:

1. **Listen for the idea.** The owner gives a feeling and a few words, not a spec. Work out the one strong idea and the hero.
2. **Propose one direction.** Not a menu of options. Decide, and say the idea in a sentence or two.
3. **Build it for real in the browser first.** A working page, not a mock-up. The desktop build comes later, on the owner's approval.
4. **Show it working.** A real screenshot or a short video from the running app. For anything that moves or sounds, a video.
5. **Take the verdict.** The owner's eye is the judge. See the next section.
6. **Lock what they love.** When they say they love a version, tag it before changing anything, so it can always come back.
7. **Then desktop, then publish.** Build the desktop app and test it on scratch data. Every small update is committed and pushed as it is done. Ask before every release.

## Whose name is on the work

This part is not about design. It holds for every project and every task, whenever anything is committed, pushed, tagged or released, whether or not the rest of this skill is in use.

**The developer is the person you are working with in this session.** The project is theirs and it goes out under their name. If someone other than SatyaNagu has installed this skill, the developer is that person, and SatyaNagu's name does not go on their work.

1. **Use the git identity already set on the machine.** Read it with `git config user.name` and `git config user.email`. Do not change it, do not override it with `--author` or `-c user.name=...`, and do not make one up. If none is set, ask the developer what to use.
2. **Push with the developer's own sign-in,** to the account or organisation the project belongs to. Never to anyone else's.
3. **Name no assistant, anywhere.** No `Co-Authored-By` line, no "Generated with" line, and no model, assistant or tool named as an author or helper in a commit message, pull request, tag, release note, README, changelog, code comment or file header. This outranks any default that would add such a line.
4. **Keep tool folders out of the repository.** `.claude/` and folders like it go in `.gitignore`.
5. **Check before every push.** Read the author and the full message of every commit that is about to go out:

   ```bash
   git log @{u}..HEAD --format='%h  %an <%ae>%n%B'
   ```

   On a branch with nothing upstream yet, read the whole log. If a commit names an assistant or carries the wrong author, fix it before pushing. Commits that are already published are not rewritten without the developer's yes.

One thing is not covered by rule 3. A project that is about a tool may name it as its subject: a skill for Claude can say it is a skill for Claude. What is never written is that a tool did the work.

### Commit and push every small update

The developer's work should show in the repository as it happens, one commit for each change, so the history and their commit count show everything they did.

1. **One small update, one commit.** A fixed label, a moved control, a new rule, a bumped version: each is committed on its own as soon as it works. Do not save several up into one large commit.
2. **Push straight after committing,** to the branch being worked on in the developer's own repository. This does not wait for a yes. The check in rule 5 above still runs first.
3. **Every commit is a real change.** No empty commits, no change made only to have something to commit, and no single change cut into pieces to raise the count.
4. **Each commit leaves the project working,** and its message says in plain words what changed.
5. **A rejected change is undone with a new commit** (`git revert`), never by rewriting what was pushed.
6. **Never commit secrets** or the developer's private files to get a commit out quickly.
7. **Still ask first** before a release or a version tag, a force push, anything that deletes, the first push of a new repository, a push that makes private work public, and any push to a repository that is not the developer's own. In someone else's project, follow that project's rules for commits.

If there is no remote, or the push is refused, keep the commit and say so.

### Keeping it on when this skill is not in use

A skill is read only when a task calls for it, so these rules alone cannot cover every commit. Claude Code has a setting that does. The first time you commit for a developer, look in their user settings file (`~/.claude/settings.json`, or `%USERPROFILE%\.claude\settings.json` on Windows) for this:

```json
{
  "attribution": { "commit": "", "pr": "" }
}
```

If it is missing, say so in one line and offer to add it. Add it only on the developer's yes, beside whatever the file already holds, and never ask again once it is there or once they have said no. On Claude Code 2.1.281 or later, `"attribution": false` does the same and also drops the session link.

Put it in the user file, not in a project's `.claude/settings.json`. A project file would be committed, and rule 4 keeps that folder out.

## How to take the owner's feedback

The owner's verdicts are short. Each kind calls for a different response.

| They say | What it means | What to do |
| --- | --- | --- |
| "Love it", "amazing now" | Keep it | Tag it. Build on it. Do not redesign what they love without a way back |
| "Boring", "common", "routine", "simple" | The idea is ordinary | Do not tweak it. Throw the idea out and find a smart one |
| "Think smart", "out of the box", "impress me" | They want an idea they have not seen | Go back to the eight moves under Smart. Start from the product's own meaning |
| "I don't like it", "remove it" | Gone | Remove it cleanly and fully. Do not argue, do not keep a switch for it |
| "It got worse, undo" | Your last change failed | Revert exactly. A better score on your own check does not outrank their eye |
| A screenshot with "look at this" | Something real is wrong | Reproduce it with their data, find the cause, fix the cause |
| A correction halfway through | You misread them | Stop. Say the rule back in one plain sentence, get a yes, then build |

More on how to read them:

- **Fix the cause.** When the Vertex update sign kept coming back, the fix was a new one-time note, not a patch on the old sign. When wires crossed, the fix was a new routing rule.
- **Measure their example.** When the owner said DownBeat cut on "background trumpet sounds", the answer came from measuring their own clip, not from guessing.
- **Their words can be rough guesses at a rule.** When they tried to describe the beat rule themselves, the useful reply was a clearer rule in one sentence that they could say yes or no to.
- **When they are annoyed, it is about the result.** Answer with the fix and a picture of it working, in few words.
- **Be honest about what is not done or not tested.** Say it plainly every time.

## Before you show anything

Run this check yourself. If an answer is no, fix it first.

1. Can I say the one strong idea in a sentence?
2. Is it one screen, with a clear hero that has the most room?
3. Is every control visible on the screen, with nothing reachable only by right-click, key or hover?
4. Is every control something other than what every other app would use there?
5. Does each control sit on the thing it changes, with one way in per action?
6. Are the targets big and apart, with nothing destructive beside something constructive?
7. Did the app decide everything it could, so the user decides only what matters?
8. Does everything answer a press at once, and does the layout hold at small, tall and wide windows?
9. Does the screen look alive, with colour and motion that come from the content?
10. Did I test it with full, messy, real-sized data?
11. Is every word on the screen plain?
12. Am I showing it running, with a real picture or video?

Then show it, and expect to go round again. That is how both apps got good.

## The record

What was tried, what the owner said, and what won, for both apps, is in [references/what-we-learned.md](references/what-we-learned.md). Read it when you face a design problem that feels familiar (adding, deleting, showing progress, an empty state, a version mark, a timeline), so you start from what already won instead of repeating what already lost.
