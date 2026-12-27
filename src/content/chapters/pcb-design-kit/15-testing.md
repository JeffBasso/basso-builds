---
project: pcb-design-kit
title: "Testing, and what the real machine taught us"
order: 15
date: 2026-11-13
summary: "Pull-request checks run on throwaway runners in my own lab, and the whole kit test suite runs nightly in a fresh Windows Sandbox on the desktop. Most real fixes came right after first contact with the real machine."
status: published
---

## Where the tests run

The tests used to run on GitHub's own Windows machines. Each run took about 25 minutes,
and on a private repo Windows minutes count double, so the bill climbed fast. Now the full
suite runs on the desktop itself, inside **Windows Sandbox**: a fresh, hidden, throwaway
copy of Windows for each run, started by the PC's self-hosted GitHub runner. It uses no
GitHub minutes. GitHub's machine still runs the same checks, but only when started by hand.

It runs **once a night, on `main`.** It used to run on every pull request and every merge,
but it was the heaviest thing the desktop did, it competed with the work queue's sessions,
and it found few real bugs. A night with nothing new is skipped. A red night opens one
issue on my turn, naming the failed tests, and the next green night closes it. Pull
requests are checked by smaller jobs on the lab's runners (below).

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
The nightly sandbox run then checks everything.

The installed kit updates itself after a merge: a watch checks every five minutes, lets
the running Claude Code sessions reach a stopping point, installs, and resumes them. It
doesn't wait for the full suite.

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
run there (the Dec 7 and Dec 26 updates below). The full Windows suite above still runs in the
desktop's sandbox.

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

That day's fallback was the work queue's watch, every five minutes: a pool that was down sent its
jobs back to GitHub until it recovered. That turned out to be a leak, and the Dec 26 update below
replaces it. The watch still checks that the repo is locked down: it's private, forks can't run
workflows, everyone who can push is a maintainer, and no deploy key can push. If that check finds
a problem, nothing runs on the lab's runners, and I get an issue.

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

## Update, Dec 26: a busy runner is no excuse

A fallback that fires whenever your runners are busy isn't a fallback, it's a bill. One
evening on Dec 21, a single timeout sent every job to GitHub's paid minutes. So the rule
flipped: tests, scans and builds now **wait** for a lab runner, however long it's busy or off
(GitHub fails a job that has waited 24 hours). The jobs that needed root or Docker moved in
too, onto throwaway Linux VMs.

| Runner | At once | What it takes |
|---|---|---|
| Linux pods | 3 | Python tests, scans, static checks |
| Small pods | 3 | Tiny jobs, such as the queue's acknowledgements, so one never waits behind a test |
| Windows VMs | 2, shared with Linux VMs | Windows PowerShell, Windows installs and bundles |
| Linux VMs | 2, shared with Windows VMs | Anything that needs root, Docker or a clean machine |

That's 8 jobs at once. The VMs each take one job and are wiped. One exception to waiting: the
queue's and voice inbox's small jobs go to GitHub when the small runners are away, so a
comment still gets answered with the PC off. A test fails if any other job uses GitHub's
machines without being listed, with its reason.

**Two ways to do it.** The case for keeping the fallback is strong: nothing ever waits, and a
slow lab never blocks a merge. It lost because it spent money exactly when nobody was
looking.

### The numbers

On the first checks of the change that moved them, about 77 paid minutes of jobs dropped to 0.
It wasn't free of waiting: the longest wait for a Windows
runner was 33 minutes, which the second Windows VM is there to shorten. Speed is mixed. The
big cluster test takes 38 minutes 8 seconds on a lab VM against 38 minutes 32 seconds on
GitHub (one GitHub run, on a different commit). A collector install test takes 4 minutes 24
seconds against 2 minutes 14.

### What broke

Under two busy VMs, a small write on the shared drive took up to 8.9 seconds, and the
production cluster lives on that drive. Capping each runner VM's writes at 40 MiB/s brought
the worst case at full load to 0.73 seconds. With all 8 jobs running, the processor touched
100 °C and nothing crashed.

If you're building one, measure what your runners do to the things that share their disk, not
just how fast the jobs finish.

I wanted free test minutes, and what I learned is that free only holds if the thing is allowed
to make me wait.
