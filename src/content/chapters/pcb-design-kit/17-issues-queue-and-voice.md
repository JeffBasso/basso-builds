---
project: pcb-design-kit
title: "The work queue: issues, the phone and voice calls"
order: 17
date: 2026-12-07
summary: "Kit issues, pull requests and board gates run as background Claude Code sessions in their own git worktrees. Every open issue says whose turn it is, sprints get their questions and specs settled before a two-day build clock starts and end by running their own demo, a named fix-it jumps the line, merges go through a rebasing queue that a reviewed PR can join by itself, Claude and ChatGPT sign their own work on GitHub, and on a voice call one marked comment runs a batch of GitHub actions."
status: published
---

Until early November every piece of work needed someone at the desk to open a window and
type. Now most of it is a GitHub issue. A label or a mention starts a background Claude
Code session on the desktop; its questions, specs and plans come back as comments on the
issue; and the answers can come from the phone, or from a voice call while driving.

## What it does

| Item | What starts it | What comes back |
|---|---|---|
| A kit issue | **Run** in the launcher, the `claude` label, or `@claude` in a comment | Design questions, then a spec and plan for review if the work is big, then a PR that closes the issue |
| A pull request | **Run**, or `@claude` in a PR comment or review | Answers where you wrote, fixes pushed, PR handed back |
| A board gate (`<part>: GATE n`) | **Run**, or the label | A gate PR with the ERC/DRC results, renders and status handoff |
| A parent issue with sub-issues | The label on the parent | Its children worked one at a time, bottom-up, then a final check |

Every open item that's in play carries one turn label, and every turn is a role:

| Label | Role | Whose turn |
|---|---|---|
| `claude` | Developer | A session builds, tests and opens the PR |
| `jeff` | Product Owner | Mine: answers, priorities, approvals and merges, by voice from anywhere |
| `jeff at desk` | Human executor | Mine, but only at the PC; the issue says which step and why |
| `scrum master` | Scrum Master | Claude on a call: the agenda of things that need a conversation |
| `chatgpt` | Architect | First answer to a session's questions, design input and independent reviews |
| `CI` | Automated tests | Nobody's turn; the queue resumes the session when the checks finish |
| `waiting` | | Nobody's turn; it waits on another item to merge and wakes by itself |

The `waiting` turn exists because some work can't go on until another PR lands, and parking it
on me was a lie: there was nothing for me to do. The session names what it waits on in a
hidden line, a five-minute watch checks, and a merge wakes it with a note. If the thing it
waited on is closed without merging, then it really is my call, and it comes to me.

The launcher's Issues and Pull requests tabs list every open item across the kit and the
board and project repos, with an Owner column read from those labels. Each item also shows
what it is waiting for, and platform alerts from a private overlay repo appear in the Work list
and in "What's waiting on me?". A GitHub project board shows the same thing as a Kanban of
moving work, from Queued to Done, with a swimlane per track. Dragging a card is a real move:
the next watch pass changes the labels, parent or milestone to match. An issue whose pull
request is waiting for me sits in my column, with a field for how the PR's checks stand. An item
on the `waiting` turn has its own Waiting column, gray like CI, because it's nobody's turn. A card
can be dragged out of Waiting to give it to someone, but not into it: a wait is set by the session
that names what it waits on, never by a drag.
A sprint item that's still being planned stays in Todo whoever's turn it is, and a Planning view
groups every open sprint item by stage. The list views show the turn label itself beside the Turn
column, because the label is the real state and the column can lag a pass behind. A Sprints view
gives each sprint parent its own state: planning, next sprint, waiting for a free track, building,
parked, or ended with its review next. An ended sprint's card goes to Done instead of looking like
it's still running.

## How a session runs

Each item gets its own **git worktree** (a second checkout of the repo on its own branch)
and a background `claude --bg` session with a prompt naming the item. One session per item;
how many run at once is a setting (10 on a new install). Every session on the PC, background or interactive, gets a tab
in the launcher with one status word: working, waiting on you, done, idle, failed or stopped.
**Open** attaches a window to a background session, which is also how a session gets filmed.

An issue session works in a fixed order:

1. **Questions first.** It reads the issue and the whole thread, then posts one comment with
   every open question that would change the design, as numbered options with its
   recommendation first. It swaps the label to `chatgpt` and stops, with no code yet.
   It only asks real tradeoffs: cost, risk, scope, anything hard to undo, or my taste. The
   rest it decides and lists. If nothing is open it says what it's assuming and builds.
   "No questions, just build" skips the step.
2. **Spec and plan, for big work.** Architectural or multi-file work goes through a written
   spec and a plan. Each is posted in full as a comment, headed "Spec for review" or "Plan for
   review", and the session stops again. Comments, not files, because Claude on a voice call
   can read comments but not files on GitHub.
3. **Build and open a PR** that says `Closes #n` for the issue and any other issue it fully
   finishes. Small calls made mid-build go in a "Decisions I made" list in the PR.
4. **Hand back.** The queue waits for the PR's CI checks to go green, then hands it to Jeff, and a
   session waiting on checks gives its slot back and resumes when they finish. When the watch
   closes the finished session, it also leaves one line on the issue: the PR is ready for review,
   and the issue closes when it merges. Sessions never merge their own work. Which PRs wait for
   my yes, and which can merge after their reviews, is under [Merging](#merging).

**Independent tasks build at once.** Each task in a plan lists the files it touches and the tasks
it depends on. A check turns those lines into batches: tasks share a batch only if neither needs
the other and no file is in both, and anything that changes a KiCad design file runs alone. Each
task in a batch gets its own subagent, branch and worktree, three at a time by default. The
session checks and merges them one at a time, so it's still one PR. A thread with no new commit,
file change or output for 15 minutes is stopped, its work kept, and retried once before the
session does it itself. The first plan built this way was the one that added it: three tasks side
by side, then three in order. The stall stop and a real merge conflict between threads haven't
happened yet outside the written rules and tests.

A pick in a sprint splits that order in two. It writes its spec in a session of its own, before
the sprint builds, and that session never builds. When its turn comes, a fresh session rebases on
`main`, checks the spec against what has merged since I approved it, posts its plan for the record
and builds without stopping.

A reply on the issue resumes the same conversation on the same branch. A reply is never
dropped: if the session is busy, at a permission prompt or out of slots, the reply is held
and a five-minute watch passes it on. A session started after the latest update reads a
reply even mid-turn, at its next tool call.

**Board gates** follow the workspace rules instead of the spec process. Merging a gate PR
records the pass in the part's status file, removes the worktree, opens the next gate's issue
and starts it when a slot is free.

**Sub-issue trees.** Label a parent and its children run one at a time, in GitHub's order;
each merge starts the next. A stuck child pauses the tree with one comment saying why. When
the last child closes, a fresh session checks what's left and closes the parent itself.

**When to split.** A ticket usually stays one PR. Steps that must happen in order, where no
step is useful alone, are tasks in one plan: one session, one branch, one PR, a commit per
task. A sub-issue has to earn its place by naming a reason, either a slice that merges and
works end to end on its own, or a piece that can truly build in parallel with another. In a
sprint, sub-issues marked "Parallel with" each other start together; the rest run in order.
The rule came from one ticket that became four, each waiting on the one before, with its own
questions, spec and approval at every level. Four rounds of paperwork for one piece of work.

## Sprints, tracks and a clock

A sprint is a parent issue titled `Sprint N: <theme>` with its picks as children, and it gets a
GitHub milestone of the same name. Each sprint belongs to a **track**, a line of work such as
the queue itself, the books or one board project. A track builds one sprint at a time, and up
to three tracks build side by side by default.

### All the thinking, then the building

A sprint does its thinking before it builds, and the next sprint in a track does it while the
current one is still building. When the parent gets the `claude` label, a **question sweep** runs
first: every open pick posts its questions at once. As soon as a pick's questions are answered, it
writes its spec and posts it on its issue. Those specs come straight to me, so I can approve a
sprint's worth in one sitting. A fix-it or a small fix with nothing to design says why and skips
the spec.

The sprint **settles** when every pick has an approved spec. Only then does it take its track and
start the clock. A pick added before that joins the planning. One added after goes to the track's
next sprint, or to the backlog if there isn't one. A pick that won't settle can be bumped to the
backlog so the rest can start.

A pick that's only a parent for smaller issues doesn't need a spec of its own. It clears
through them: each one asks its questions and gets a spec, and the parent's points are their
sum. Before that rule, one such parent could never clear, and a whole sprint sat waiting on
nobody. A fix-it never holds a sprint either; it isn't counted at the gate.

Each spec ends with **story points** (1, 2, 3, 5, 8 or 13, and a spec with none counts as 13). At
settling, the queue compares the total with the track's velocity, the average points shipped over
its last three sprints (20 until there are three). If the sprint doesn't fit, it offers to move
the last picks to the next one. It also says what share of the weekly plan the specs will use.

Wait, why make a one-person project do story points? Because the clock is fixed, and without a
number a sprint is just a wish list. The review shows points planned against points shipped.

A sprint then builds for **two days**, or until every pick closes; then it is **due**. Due isn't
ended. Its open picks keep getting turns, the next sprint in its track starts beside it, and the
queue never moves a pick out. The sprint ends when its last pick has closed or I've moved it, and
leaves one note saying what shipped and when.

Sprints that start side by side in different tracks form a **suite**, reviewed on one issue. That
review is a report: summaries and demos go on it, and nothing waits for it. The summary counts as
shipped only the points for picks closed by the planned end, so running late still shows.

It didn't start that way. The review used to be a gate: once one sprint was due, no new sprint
started anywhere until I closed it. Then three sprints reached their end date on the same
midnight, everything stopped to wait for me, and one of the three had shipped 0 of its 23
points. The argument for the gate was good: a forced review means nobody builds past a plan
without looking at it. It lost because the looking was on my schedule and the building wasn't.

### Lanes

A sprint used to build its picks one after another. Now it builds them in **lanes**: picks that
touch the same files share a lane and go in order, and different lanes build at the same time,
each pick in its own worktree and session. Up to three lanes run by default (the setting goes
from 1 to 10).

The lanes come from the files each spec says it will touch. A pick whose files aren't known
builds alone. The next pick in a lane starts when the one before it opens its PR, without
waiting for the merge. A pick waiting on me holds its own lane and nobody else's. Until a pick
starts, I can move it: "move #n to lane B" or "run #n alone".

Specs can be wrong, so the queue also compares what the PRs really changed. If two lanes touch
the same file, both issues get a note, and the later PR merges second. Nothing stops building.

Why not just build every pick at once? It's the fastest version on paper. It lost because two
sessions editing the same file don't save time, they manufacture a merge conflict.

### The demo decides

A sprint's goal is written as its demo: a `Demo:` heading in the parent issue with the steps, in
order, that show the thing working. When the sprint is due, the queue starts one more session on
the suite's review issue. It runs those steps fresh from
`main`, on a clean VM the kit builds where a step needs one, records the run, uploads the recording
as a private video, posts the real output of every step and then a verdict: **passed**, **failed**,
or **stopped** at a step only I can do. It reports. It never fixes, pushes or opens a PR.

No `Demo:` heading, or no verdict, and the Review issue says plainly that the sprint didn't ship.
A demo session gets six hours by default. The summary waits for the verdict and leads with it, and
the suite's review issue comes to my agenda once every sprint in the suite is due.

Two ways to do it. The fair case for skipping the demo: every PR already passed its tests, and a
demo costs hours and plan usage to tell me what the checks told me. It lost because green tests say
each piece works, and I'm buying the whole thing working from a clean start.

### Fix-its

**"Fix-it: what's broken"**, said on a call or in any session, files an issue that goes first in
its track's building sprint and starts at once, alongside the pick that's building. The sprint's
planned end doesn't move. A sprint takes three; past that the next one goes to the backlog. With
nothing building in the track, it starts anyway. A fix-it still open when its sprint is due stays
in that sprint, and a new one goes to the track's sprint that isn't past its end date. Only I name
them: something a session finds is a follow-up, not a fix-it.

A fix-it goes ahead of the work that's waiting, never ahead of work that's begun. A pick keeps its
place once it has a session, an open PR, a "Started on the desktop" comment for its build or a
merged PR. If the queue can't check, the pick keeps its place and the reply says what failed.

**The queue only starts sprint work.** A `claude` label on something outside the running sprints
is swapped for `backlog` with a note saying why. The exceptions are work already started, board
gates, a broken `main` and an exposure or leaked credential. Something found while working goes
to the backlog for sprint review. Only a follow-up that truly blocks what's shipping, or a fix-it
I named, joins a sprint that's building.

## Cadenzas: argue the architecture first

Big architecture questions get argued before anyone writes a decision record. A **Cadenza** is one
topic in one GitHub discussion, reviewed by three roles: an Architect (ChatGPT), an Engineering
Lead (Claude) and an Assurance Lead (a fresh Claude session for now). I decide at the end.

The rule that makes it work is evidence first. Every reply lists numbered facts with sources
before its argument. Later roles are handed those facts and a one or two line position, not the
whole argument, and a cycle stops when it adds no new evidence, not when everyone agrees. A lone
dissent with evidence reaches me word for word. Why not just let them talk it out? Because three
models agreeing is cheap, and agreement without evidence is only a louder guess.

On a call, a Cadenza comes up only when it needs my decision: approve, reject, defer or another
cycle. Running the reviews is still started by hand.

## Merging

`merge #n <commit>` doesn't merge on the spot. It puts the PR in a merge queue, which takes one PR at a time, oldest first. The worker rebases
the PR on its base in a temporary worktree and lets generated files regenerate instead of
counting as conflicts. A real conflict pushes nothing and sends the issue back to `claude` with
the list of files. My yes is for the change I heard read back, not for one commit hash, so it
stands through a clean rebase. If the rebase changed the PR's own change, the worker asks for a
fresh read-back. A red check goes to Claude first, and so does a conflict. My yes carries through
the fix when the only changes beyond the conflicted files are tests, CI and generated files, the
fix touches no new critical file, every check is green and the session states in the PR that it
still does what it did. Anything else comes back to me. The Pull requests tab has a **Merge**
button that feeds the same queue.

### A finished PR can queue itself

A PR that a queue session finished now joins the merge queue without me, after three things
pass in order: the session's own code review of the newest commit, every check green on that
commit (a repo where no check runs never counts as green), and a read-only ChatGPT review of the
same commit with nothing blocking. A blocking finding goes back to Claude. The merge comment says
it was queued automatically and names the reviews. A dependency-update PR needs only green checks.

Some PRs still wait for my yes: anything touching a board's files or a board repo, gate PRs,
*critical* merges (a change to the files that hold the rules, or to the ones that decide what may
merge), anything I've marked to hold, commented on or reviewed, and anything whose state can't be
read. It's one checkbox in Settings to turn off.

The fair case against it: merging was the approval, and it was mine. That was a good rule, and it
had one flaw. It made me the queue. What kept me comfortable is the shape of the exceptions: a PR
can't loosen the rules that gate it and then merge itself, because those files are on the
critical list.

## ChatGPT gets the questions first

Sessions send their questions, specs and plans to ChatGPT before they reach me. It answers what
it can with a source and leaves the rest to me with a recommendation. A switch decides whether
its answers count as mine; with it off, they're only advice. Some things never go to it: merges,
spending money, board gate approvals, sprint pick spec approvals, the wording of the rulebook and
overturning something I already decided. A daily budget (40 runs by default) caps it, and over budget the questions come
straight to me.

**Below a sprint pick, the questions never reach me.** Once I've approved a pick's spec, the
issues under it ask ChatGPT, which reads the pick's whole thread first. Whatever it leaves goes
back to the session, which decides from the approved spec and lists each call in its PR. The same
happens over the daily budget. Only a question marked as one that stays with me comes to me from
down there, and those get no second pass. Approving the spec was the decision; the details under
it shouldn't come back as a dozen more.

The strongest case against this is simple: they're my boards, so every question should be mine.
It lost because most of those questions had one sensible answer, and each was holding a session
until I got to it. What keeps it honest is the check-in. At the start of "What's waiting on me?",
the call reads each decision ChatGPT made for me, one line apiece, and I can override any of them.

**The second pass.** If ChatGPT left questions with me and I haven't answered after four hours (a
setting, 0 turns it off), it tries once more, only on what it left, and with a lower bar: being
unsure is no longer a reason to pass the question back. It gives its recommendation as the answer
unless the choice is hard to undo or is one that stays with me. There's no third pass, and if I
reply while it's running, my answer wins. It only runs while its answers count as mine, and each
pass counts against the daily budget.

The ChatGPT runner on the desktop posts under its own GitHub identity (more below), though
ChatGPT used through its web connector still shows as me. Its run happens on the desktop in a
locked-down sandbox with no GitHub credentials and an allowlist of hosts it may fetch from. It reads a named list of folders, not the whole PC, and
it can't write to any of them.

If that sandbox can't start, reviews pause and say why once, instead of each one landing on me.
The queue keeps checking and restarts them by itself. After 12 hours, each waiting issue comes
to me as a step at the desk.

## Who did that?

For a long time every commit, comment and merge on GitHub had my name on it, whoever had done
the work. That also meant I couldn't formally approve any of it, because GitHub won't let you
approve your own pull request.

So each engine now has its own **GitHub App**. Claude's sessions, the nightly run and the merge
queue push, open PRs, comment and merge as Claude's App. The ChatGPT runner does the same as
ChatGPT's. My terminal, the launcher's buttons and my approvals stay mine. An App's comment or
label counts as a session's, never as my answer or approval.

The part I care about is the failure case. A session asks for a short-lived token each time it
needs one, and holds no key. If it can't get one, it stops and says why. It never carries on as me
or as the other engine. The Apps also have no administration permission, so they can't change
settings or branch protection.

## From the phone

Add the `claude` label in the GitHub app, or write `@claude` in a comment on any issue or PR,
and the desktop starts or resumes the work. The launcher doesn't need to be open. GitHub
answers at once with "Queued for the desktop", edited to "Started on the desktop" when the PC
picks it up, or to say why it was held. Every comment Claude posts carries a hidden marker, so
nothing Claude writes ever starts work. Only Jeff's own labels, replies and mentions count.

Whenever an item goes to waiting on Jeff, a GitHub Actions bot posts a one-line mention with
the question's heading, which is what makes the phone buzz. A permission prompt still needs
the desktop; the issue gets a comment saying so.

## On a voice call

On a voice call in the claude.ai Project, Claude can read issues and post comments, but GitHub
writes that change an issue bring up a form you can't submit while talking. So there's a
pinned **Voice inbox** issue: one comment with a marker on its first line runs up to 20
commands in order, and stops at the first one that fails. Batching matters because every comment
that runs costs at least a minute of GitHub-hosted time.

| Command | Does |
|---|---|
| `label add` / `label remove` | Adds or removes a label |
| `turn <name> #n` (claude, jeff, desk, sm or chatgpt) | Moves an item to that turn; `turn claude` is how voice starts work |
| `checked in` | Marks ChatGPT's decisions as heard |
| `chatgpt answers on` / `off` | Flips whether ChatGPT's answers count as mine |
| `close`, `reopen`, `title`, `append`, `replace` | The usual issue edits |
| `parent`, `order` | Builds a sub-issue tree and sets the order its children run in |
| `refs`, `blocked-by` | Links issues |
| `new`, `new claude` | Files an issue, optionally starting it |
| `fix-it:` | Files a fix-it first in its track's building sprint and starts it |
| `merge #n <commit>` | Queues a PR to merge |
| `site update` | Writes the build log for every day since the last one, as one pull request |
| `new idea`, `reply discussion` | Starts an idea, or adds to its thread |
| `promote`, `keep`, `drop discussion` | Turns an idea into a backlog issue, keeps it, or closes it with a reason |

Claude says each command aloud and posts it only after a yes. That spoken yes replaces the
form, and it's the check against text Claude reads on the call tricking it into posting a
command. **Merging** gets a read-back of the PR, what it changes, the commit and the check
status; the commit is part of the command, so a push after the yes can't merge. Red checks
need an explicit "anyway". Commands run in the order they were posted, even though the runner
doesn't pick them up in that order.

The rulebook gives the call a routine. "Work issue N" reads the issue, asks its open questions
one or two at a time, reads the answers back and posts them. "What's waiting on me?" reads
ChatGPT's decisions and any alerts, walks the waiting issues one question at a time, then each
ready PR with one yes per merge. "What do you have for me?" empties the Scrum Master's agenda,
then goes through the ideas.
Sprint planning takes one yes for a whole ordered plan and posts it as a parent with sub-issues.
Sprint review starts from the demo run on the Review issue: the call reads that evidence, not a
summary.

The desktop also writes a short status page every watch pass: what's running, what's held and
why, what waits on another item, what's on my turn (every PR waiting for me, with its checks) and
how many session slots are used. The call reads it first. It carries
its own expiry time, so a PC that's switched off can't pass old news off as current.

The page also lists every issue labelled `claude` that isn't running, and why: next in its
sprint, behind another item, or couldn't be checked. One that nothing is going to start is marked
**STUCK**. After two complete checks in a row agree, the issue gets one comment saying how to
start it. The queue doesn't start it by itself.

Voice can't read files on GitHub, so a scheduled task keeps a plain copy of every repo's
`main` in Google Drive, with `.txt` added to code files so Drive opens them as text.

## Ideas get their own board

An idea isn't work yet, so it doesn't get to sit in the issue list pretending. Ideas live in
the kit repo's GitHub Discussions, one thread each, and nothing there starts anything. On a
call I hear the new ones and the ones with new replies, and each gets a verdict: **promote** it
to a backlog issue, **keep** it (it comes back when someone replies) or **drop** it with a
reason. An architecture idea is never promoted straight to an issue. It gets an architecture
review and an approved decision record first.

Discussions are for thinking, decision records are for decisions, issues are for work.

## Keeping it from eating the plan

Unattended sessions could use up the plan and leave nothing for a call. So the queue starts
nothing new once the 5-hour or the weekly usage reaches a threshold (90% by default, now a setting
Jeff can change). Running work finishes, held work starts by itself when usage clears, a start refused at the
session cap is held and starts by itself when a slot frees, and the launcher's buttons still work as an override.
The held line has first claim on a freed slot: a new label or reply waits behind it. A parked
session coming back waits only for other returning sessions and anything urgent enough to stop
the line, and stop-the-line work goes at once.

Finished sessions close themselves: once a session has ended its turn with its PR open and
nothing unpushed, the watch stops it, removes the worktree and ends any leftover processes,
such as the MCP servers that outlive Claude Code. A session that ends with no PR and no
question gets a comment after 30 minutes and goes to waiting on Jeff. A session that simply
vanishes from the PC's list gets one quiet second chance: the watch resumes the same conversation,
with no comment. If it vanishes again, or won't resume, it comes to me with the no-PR note.

## What did that session cost?

The kit now asks every session it starts, and every ChatGPT review, to report its cost, tokens,
tool calls, durations and errors, each tied to its issue. Prompts, replies, commands, file paths
and error text are never sent, and every field has to be on a keep list to get through. The
cost is an estimate at API prices, useful for comparing sessions rather than as a bill. It's
built and merged; the end-to-end check on the real setup is still to come, so I'm not quoting a
number from it yet.

## Nothing waits unnoticed

The queue is very good at doing what it's told and, it turns out, just as good at sitting still.
One item waited five hours for a merge that had already happened. One sprint shipped 0 of its 23
points while sprints sat at gates for answers that were already there, or could never come.

So a **watchdog** now runs at the end of every five-minute watch. For every pick that could be
building and isn't, it either gets it moving or says on the queue page why not.

| It sees | It does |
|---|---|
| A thing I was waited on for has happened | Comments with the evidence and hands the item back to Claude |
| A session that failed or vanished, or a pick that never started | Starts it again |
| Checks that finished, or a red PR, with nobody picking them up | Sends it back to Claude with the results |
| A circle of blockers, or a hold it can't explain | Tells me |

It never merges, approves, answers for me, changes a rule or spends money. It waits for a second
sighting 10 minutes after the first, gets two tries per problem in 24 hours, makes at most three
moves a pass, and then it's mine. It reads a "waiting for" line with fixed rules, no AI: a line
it can't read is listed, never acted on. It can also be set to only say what it would do, or
switched off.

## What went wrong along the way

- **Claude Code's own worktree option refused this PC** over a path-casing mismatch, so the
  launcher makes worktrees with git and turns off the isolation guard for queue sessions only.
- **Sessions wrote code before asking.** One early PR was built on six of its own "decisions";
  Jeff changed five of them in review and the work was redone. Questions-first came out of
  that.
- **Specs on a branch were invisible on a call.** That's why they're posted as comments.
- **A freed slot went to whoever got there first.** Two items were held at the cap, and a
  newer one started ahead of both. One of my replies sat for 53 minutes, part of that behind a
  kit update. Nothing was lost; it was just rude. The held line now goes first.
- **Parked sessions filled the seven slots,** and finished ones lingered. Parking a session
  that's waiting on Jeff, and the watch closing finished ones, freed them.
- **A merged PR that said "Refs" instead of "Closes"** left its issue open and stalled a tree.
  PRs now close every issue they finish, and the tree closes a child itself in that case.
- **Three sessions looked dead and weren't.** Each had finished, handed its PR to me and stepped
  off its issue, but the hand-back lived on the PR, so the issue just went quiet, and quiet
  read like a crash. Now the issue gets the one-line hand-back too.
- **The installer forgot a file.** Sprint end shipped, the installer didn't copy its script, and
  the queue watch couldn't start without it. A one-line kind of mistake that stops everything.
- **A fix-it cut in front of work already half done.** The pick's first PR had merged and its
  session record was gone, so the queue took it for not started. Then my reply on it was filed as
  a design answer instead of starting it. A label I toggled by hand is a poor scheduler. Both
  checks now look for evidence that the build began.
- **The queue's session settings were silently ignored.** Two hooks were written in a form Claude
  Code didn't accept, and it dropped the whole settings block, not just the hooks. So queue
  sessions ran without the worktree setting, the block on recording control, and the hooks that
  deliver my replies and report permission prompts. It was a one-line fix, found while testing
  something else, with a test on the exact text now.

## What's next

A plan is written to move the queue's state out of files and into a database, with the queue
rewritten in Python as it goes. Until then the rule is that new queue and launcher features are
written in Python, and the PowerShell gets fixes only.

Most of the queue's rules came from things it got wrong. It runs on the same rule as everything
else in the kit: when it gets something wrong, the fix is an issue, and the issue goes through
the queue.

I set out to get out of the way of the work, and it turns out that takes a surprising number of
rules about whose turn it is.
