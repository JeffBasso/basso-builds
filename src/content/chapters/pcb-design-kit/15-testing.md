---
project: pcb-design-kit
title: "Testing, and what the real machine taught us"
order: 15
date: 2026-11-13
summary: "Every pull request and every merge runs the whole kit test suite in a throwaway Windows Sandbox on the desktop, under Windows PowerShell 5.1. Most real fixes came right after first contact with the real desktop."
status: published
---

## Where the tests run

The tests used to run on GitHub's own Windows machines. Each run took about 25 minutes,
and on a private repo Windows minutes count double, so the bill climbed fast. Now they run
on the desktop itself, inside **Windows Sandbox**: a fresh, hidden, throwaway copy of
Windows for each run, started by the PC's self-hosted GitHub runner. They use no GitHub
minutes. GitHub's machine still runs the same checks, but only when started by hand.

What starts a run:

- every pull request, and `main` after each merge. A plain branch push doesn't, because
  it would only repeat its PR's run;
- a newer push to the same PR, or a newer merge, cancels the older run;
- merging or closing a PR cancels its run, so a run that no longer matters doesn't hold
  the one desktop runner.

## What a run does

Everything runs under **Windows PowerShell 5.1,** which is what the installer, launcher
and hooks actually run on:

| Step | What it checks |
|---|---|
| Book pipeline | Python tests with a fake API client, so no real calls and no spend |
| Lint | PSScriptAnalyzer, errors only |
| Pester | Every test file: guard and shell hooks, installer, launcher, nightly jobs, book panel, work queue and gates, SKiDL parity, board size, video, GitHub helpers |
| Installer, check-only | The installer's report mode on a clean Windows |
| Installer, update | A real update into the sandbox: rules, skills, hooks, launcher and the video environment |
| Video end to end | The episode chain on a short made-up recording, with the real FFmpeg, OCR and Python environment |
| Reference links | The free PDF links still download. A shortfall is a warning, not a failure |

The sandbox starts with nothing installed. A cache on the PC holds Python, Git, FFmpeg,
Tesseract, Pester and the rest, each checked for a newer version before a run and kept as
is if the check fails. Each Pester file runs in its own PowerShell process, three at a
time, with a 10-minute limit. The run always shuts the sandbox down, and the summary is
posted as a comment on a GitHub issue, so it can be read from a phone.

## Before a pull request

Every kit change is its own branch and pull request, and the full suite takes over ten
minutes. So before opening one, Claude runs the Pester files that cover what changed,
parse-checks every changed PowerShell script, and puts the results in the PR description.
The sandbox run then checks everything.

The installed kit updates itself after a merge: a watch checks every five minutes, lets
the running Claude Code sessions reach a stopping point, installs, and resumes them. It
doesn't wait for the tests. The same merge also starts a test run on the desktop, and
waiting for it held the first automatic update for half an hour.

## What first contact taught

The fixes cluster right after the kit met the real machine:

- **PowerShell 5.1 versus 7.** The guard hook read nothing from stdin under 5.1, which
  delivers piped input differently. `"$name:"` parses as a scope prefix. `.Count` on a
  single object is null.
- **5.1 started from somewhere else.** Started from PowerShell 7 or from Bash, 5.1
  inherits the wrong module path, and `Get-FileHash` and a few other built-in commands
  simply don't exist. The installer now hashes with .NET, and a test fails if any kit
  script calls a command that can go missing.
- **stderr treated as fatal.** `gh` reports "not logged in" on stderr, and a strict
  error setting killed the first real install. The same bug turned up in two more places.
- **Microsoft Store app paths.** The Claude desktop app was the Store version, so it's
  detected and started differently.
- **Dead downloads and version jumps.** Freerouting's old download was gone, and the new
  version needed Java 25.
- **Test side effects.** A test re-pointed the real desktop shortcut at a temp folder.
- **Tests that only passed at home.** A test set a variable in its own scope that the
  code under test never saw. It passed on the desktop, where the real Google Drive folder
  exists, and failed everywhere else.
- **The sandbox fights back.** Smart App Control is on inside Windows Sandbox even when
  it's off on the PC, and some minutes it blocked unsigned tools like Git and FFmpeg. The
  sandbox is thrown away after each run, so the run switches it off inside. All the Pester
  files in one process sometimes died silently, which is why each file now gets its own.
- **One-way flags.** A re-scanned book stayed on "needs you" forever.
- **How people really behave.** Pull requests merged within a minute, and queued test
  runs for already-merged PRs kept the runner busy for hours.

Each fix landed with a test or a CI check where one was possible. Pester is pinned at
5.7.1, because version 6's test cleanup fails on git's read-only files.

## Update, Dec 5: runners that forget everything

A test machine with a memory is a machine that lies to you. The desktop's sandbox already
starts clean, but it makes my desktop the bottleneck. So there are now two new pools of
GitHub Actions runners on a separate Proxmox host in my own lab. The kit's pull-request checks
now run there, with a fallback to GitHub's machines (the Dec 7 update below). The full Windows
suite above still runs in the desktop's sandbox.

| Pool | What one job gets | How it resets |
|---|---|---|
| Windows | A Windows 11 VM that takes exactly one job | Shuts down and rolls back to a clean snapshot |
| Linux | A fresh unprivileged pod on a small two-VM k3s cluster | Pod deleted after the job; the jobs VM returns to a snapshot nightly and is replaced weekly |

Both sit on their own network segment. They can reach the internet and nothing else at home, and
nothing connects in to them. That isn't taken on faith: a throwaway probe VM tries the things that
must be blocked, and each target is first shown to be answering, so a check can't pass because
something was switched off. The nightly job repeats it.

### Two ways to do it

The case for one Linux VM is a good one: it's simpler, there's less to patch, and every job
still gets its own unprivileged pod on a host that's short of memory. It lost on who can read
what. The runners need a GitHub token, and a job is code I'm in the middle of testing. On one VM,
the token shares a machine with that code. So one VM holds the token and runs no jobs, another
runs jobs and can't read it, and a single network port is open between them. The price of that
wall was about 2 GB of memory. To fit it all, the lab's other cluster went from 12 GB to 8 GB,
and a Windows image rebuild pauses the Linux runners first and starts them again afterward.

### What broke

The first live run found five faults on the Windows side, among them an installer that reinstalled
Windows in a loop, clocks running in the wrong time zone, and a failure that sat waiting on an error
window nobody could see. The Linux side found seven, including a restarted VM whose old "ready"
status was mistaken for the new one. It now waits for a fresh heartbeat. A separate review of the
Linux work then found seven important problems that the live run hadn't, such as a runner that kept
failing to start while reporting itself as merely paused.

Then the deliberate abuse. The Windows controller was killed in the middle of swapping in a new
image, once before the commit and once after. Before, the old image came back. After, the new one
stayed. Neither left a stray disk. A good swap took about 10 minutes; a deliberately broken one
took 22 to be rejected, and with one Windows VM the pool takes no jobs while that happens.

If you're building one, test the "can't" as hard as the "can," and kill your own controller before
the power company does it for you.

I thought the hard part of a runner was running the job; it turns out it's forgetting it ever did.

## Update, Dec 7: the jobs moved in

Free runners are only free if something notices when they're down. The kit's repo is private, so
every minute on GitHub's machines comes out of a monthly allowance, and the lab runners cost
nothing. Six of the kit's pull-request jobs now run on them: the Python tests, the bootstrap check,
the browser extension's tests and bundle, the host scripts and a static check of the platform code.
Only my own runs go there. A bot's run, or a pull request opened by anyone else, stays on GitHub.

The fallback is the work queue's watch, every five minutes. It asks the lab how each pool is doing.
A pool down for five minutes, or pausing for an image rebuild, sends its jobs back to GitHub until
it recovers. If the watch can't confirm the repo is still locked down, it sends every job back at
once. It checks that the repo is private, that forks can't run workflows, that everyone who can
push is a maintainer, and that no deploy key can push. Jobs already queued for a pool that went
down can't be moved, so the watch opens one issue on my turn listing them, and never cancels
anything itself.

### The numbers

Medians of three runs of each job on each side, same commit, caches off:

| Job | Lab total | GitHub total |
|---|---|---|
| Python tests | 3 m 26 s (44 s of it a runner starting) | 2 m 34 s |
| Bootstrap check | 25 s | 38 s |
| Host scripts | 26 s | 31 s |
| Extension tests | 20 s | 18 s |

So the lab isn't faster across the board. Wait, then why move a job that's slower? Because while
the repo is private, free beats 50 seconds. Once it goes public, GitHub's minutes are free too, and
a job stays in the lab only if it's faster there. The runners come off the repo before it goes public.

### What broke

The security scan was meant to move too. Its dependency check hung until the 15-minute limit in 2
of 6 lab runs and in none on GitHub, cause not yet known, so it stays on GitHub until it stops hanging.

The cheapest test minute is the one the lab runs, as long as the lab admits when it's down.
