# Bloodline

Your GitHub pull requests, issues and workflow runs in one window, for Linux. Written in [Blood](https://github.com/anomalyco/blood) and drawn on the GPU.

- Every repository you can write to at once, or one at a time, without the ones you hide
- Pull requests with their checks, conflicts, files, diff and conversation: merge, approve, comment, close, reopen
- Issues: read, comment, close, reopen, add
- Workflow runs with their jobs and steps, and the log of what failed, opened at the first error: run again or cancel
- Start a workflow by hand, on any branch or tag, with a form for the inputs it asks for
- Colors from the current [Omarchy](https://omarchy.org) theme

It runs the [GitHub CLI](https://cli.github.com), `gh`, for everything, so it uses that sign-in and never sees your token. Merging, approving, closing, cancelling and starting a workflow ask first. A merge names the commit you were looking at, and GitHub refuses it if someone has pushed since.

## Build

Needs Linux on x86-64, `gh` signed in (`gh auth login`), [Blood](https://github.com/anomalyco/blood) 0.0.20, `clang`, `git`, `curl` and `unzip`.

    bin/build      # build/bloodline; the first run downloads the dependencies into vendor/
    bin/install    # also adds it to ~/.local/bin and the app launcher

## Keys

| Key | Does |
|---|---|
| `↑` `↓` or `j` `k` | Select |
| `[` `]` | Previous or next repository |
| `1` `2` `3` | Pull requests, issues, workflows |
| `/` or `Ctrl+F` | Filter by title, number, author, branch, label or repository |
| `s` | Closed ones, or only failed runs |
| `d` | Diff, or the failed log |
| `Page Up` `Page Down` | Scroll the side panel |
| `c` | Comment. `Enter` sends it |
| `m` `a` `x` | Merge, approve, close or reopen |
| `f` | Run the failed jobs again |
| `n` | New issue in the selected repository, or, among the workflows, run one |
| `h` | Hide the repository shown, or the selected item's; again to unhide it |
| `o` | Open on GitHub |
| `r` `q` | Refresh, quit |

Pointing at a repository in the sidebar offers to hide it too. Hidden ones are left out of the lists, counts and searches for all repositories, and wait under “hidden” at the sidebar's end. Their names are kept in `~/.config/bloodline/hidden`, one per line.

It refreshes every 90 seconds, or every 15 while a listed workflow is running. Lists show the newest 100, and the combined workflow list covers the 12 repositories you pushed to last.

## Code

`app/gh.blood` holds the requests and commands, `state.blood` handles input, `launch.blood` is the form that starts a workflow, `flow.blood` reads what a workflow file asks for, `hidden.blood` keeps repositories out of the way, `text.blood` lays out Markdown, diffs and logs, and `view.blood` draws. Run the tests with `blood test app`.

## License

[MIT](LICENSE)
