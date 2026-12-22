# Git Atlas

**Learn Git visually, from your first commit to interactive rebase.**

Git Atlas is an interactive Git course that runs in the browser. You type commands in a simulated terminal, watch the commit graph change, and your goals are ticked off as you reach them. Nothing you do touches your real files.

![A Git Atlas lesson: the mission on the left, the commit graph and terminal on the right](docs/screenshot.png)

## Get started

The whole course is one HTML file, with no installation, build step or dependencies.

```bash
git clone https://github.com/superwo/git-atlas.git
```

Then open `git-atlas/git-atlas-interactiv.html` in a modern browser. It also works offline.

## What's inside

- **47 lessons and 8 quizzes** in 8 modules, from beginner to expert
- **98 extra exercises**, each with its own goals and stars
- **In-depth theory** for every lesson, with diagrams and common pitfalls
- **A Git simulator** with conflicts, remotes, stash, bisect and an interactive rebase editor
- **A searchable list** of Git and terminal commands, with explanations
- **A free sandbox** for experimenting without goals
- **Three languages:** English, Italian and Romanian
- **Light and dark themes**, on desktop and mobile

## The course

| # | Module | Topics |
|---|---|---|
| 1 | First steps | The three areas and your first commit |
| 2 | Branches | Parallel lines of work |
| 3 | Integration & conflicts | Merge, rebase, conflicts |
| 4 | Navigating history | HEAD, relative references, amend |
| 5 | Undo & recovery | reset, revert, reflog, stash |
| 6 | Rewriting history | cherry-pick, interactive rebase, `--onto` |
| 7 | Collaboration & remotes | push, fetch, pull, force-with-lease |
| 8 | Expert: releases & diagnostics | tag, bisect, hotfix, challenges |

Finish a lesson in the optimal number of moves to earn three stars. Commands that only inspect the repository, such as `git status` and `git log`, are free.

## Shortcuts

| Key | Action |
|---|---|
| `/` | Focus the terminal |
| `Tab` | Complete commands, branches and files |
| `↑` / `↓` | Command history |
| `Ctrl`+`K` | List of all Git commands |
| `T` | Theory for the current topic |
| `Alt`+`←` / `→` | Previous / next lesson |
| `?` | Help |

Type `undo` in the terminal to reverse your last move. It is a lab helper, not a real Git command.

## Your progress

Progress is saved in your browser. Use **Export** and **Import** in the sidebar to back it up or move it to another browser. Completed lessons and stars are shared between languages, while unfinished labs are kept separately for each one.

## How the simulator differs from Git

- It compares whole files, not individual lines, so some conflicts appear that Git would resolve by itself.
- Commit IDs are short (`C0`, `C1`, and `C2'` for a copy) to keep the graph readable.
- Some commands and options are not simulated. The command list shows which ones work.

## Development

Everything lives in `git-atlas-interactiv.html`: styles, simulator, course content and interface, in plain JavaScript. Edit the file and reload the page.

Text is translated where it is used, with `$t(english, romanian, italian)`. If the Italian text is left out, English is used. Static HTML is in English, with translations in `data-ro` and `data-it` attributes.
