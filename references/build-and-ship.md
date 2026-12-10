# How we build and ship

The working order, the stack and the rules that both apps were built under.

## Contents

- The order of work
- The stack
- Principles of the code
- Testing without touching the owner's things
- Versions, README and changelog
- Publishing
- Whose name is on it

## The order of work

The owner set this order, and it holds for every feature, not only the first build:

1. **Browser first.** Build and change everything in the browser version. The owner's words: "Do all these changes to browser version first, then upon my approval do that to the application."
2. **Show it and get the verdict.**
3. **Desktop build**, only after approval.
4. **Test the desktop build** on scratch data.
5. **Commit and push each small update as it is done. Ask, then release.** Pushing a small update does not wait for a yes; the full rule is in SKILL.md under "Commit and push every small update". Every release and every version tag needs a yes of its own. An earlier yes does not carry over.

Before a large redesign of something the owner already likes, tag the liked version (DownBeat's `stage-1`) so going back is one step. Never delete such a tag.

## The stack

Start from this unless the app needs something else:

| Part | Choice |
| --- | --- |
| Interface | React and TypeScript (strict), bundled by Vite |
| Styling | Plain CSS or Tailwind, with the tokens as CSS variables |
| Motion | CSS first; a motion library where it earns its place |
| The hero | Canvas, or three.js when it is 3D |
| Desktop shell | Tauri 2 with a small Rust side |
| Windows download | MSI |
| Mac download | One universal DMG, for Apple Silicon and Intel |
| Checks and releases | GitHub Actions: a test build on every push, a release when a version tag is pushed |

Why Tauri: the apps run all day or handle large files, so low memory matters.

## Principles of the code

- **Everything runs on the owner's computer.** No accounts, no uploads, no paid API keys, no network requests. If a feature seems to need a service, find the way to do it locally first.
- **The page does the work, the shell stays small.** The Rust side opens the window, keeps one running copy, and does the few things a page cannot (saving a file, the tray, a global key).
- **One source of truth for what is shown.** DownBeat draws the preview and the export with the same function from the same plan, so what is seen is what is saved.
- **Heavy work off the main thread.**
- **Never write over the user's files or data.** Save beside, with a new name. Keep backups of saved state.
- **Remember choices, not content,** unless the app is for keeping content.
- **Comments say why, in plain words.** Read the existing files and match them.
- **A check for anything tuned by ear or eye.** DownBeat has `npm run check:beats`, eight made-up songs with known answers. Run such a check before and after a change. It guards against breaking things. It does not decide whether the result is good; the owner does.

## Testing without touching the owner's things

- Test in the browser with made-up data: code-painted pictures, a synthesised song, a seeded saved state.
- Test a desktop build only with scratch folders for its data and its browser profile. Never start the owner's installed app, and never close their running copy.
- Never leave a test build running when you finish. A tray app left running once made the owner install a new version and still see the old one.
- Tell the owner to quit the app before installing an update.
- Mute sound in tests.
- Keep the Rust build folder outside any synced folder, since it is several gigabytes.

## Versions, README and changelog

- Bump the version everywhere it lives before a release: `package.json`, the lock file, `Cargo.toml`, `Cargo.lock`, `tauri.conf.json`.
- The changelog says what changed for the person using the app, in plain words, one bold lead per change.
- The README has: a banner, one line saying what the app is, download links pinned to the current version, what is new, a demo, features, how to install on each platform, a user guide with pictures, known limits, how it is built, how to build it, and the project layout.
- Pictures and videos in the README are made from code-painted photos and synthesised music, never the owner's own photos or copyrighted songs. Retake them when the screen changes.
- Say honestly what has not been tested, such as a Mac build that has never run on a real Mac.

## Publishing

- Push to `main` runs a test build for Windows and Mac. Tag a version only when that is green.
- Pushing a `v*` tag builds both downloads and publishes the release. Each release holds exactly two files.
- Never move or delete a published tag.
- If both a local build and a published build carry the same version number, the installer may refuse to replace one with the other. Give the next change a new number.
- After a release, check that the download links in the README answer.

## Whose name is on it

The full rule is in SKILL.md under "Whose name is on the work", and it holds for every project, not only these apps. In short:

- Every small update is its own commit, pushed as soon as it works, so the developer's history shows all of their work.
- The project belongs to the developer, the person you are working with. Every commit is made under the git name and email already set on their machine, and every push goes to their own account.
- No commit message, pull request, tag, release note, README, changelog, comment or file names any tool or assistant as an author or helper. No co-author or "generated with" lines are added.
- Folders that belong to tools are kept out of the repository.
- The developer's email is private. It is never sent to any outside service beyond what git itself puts in a commit.
