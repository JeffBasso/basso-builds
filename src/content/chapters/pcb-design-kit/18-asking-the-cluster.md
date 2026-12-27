---
project: pcb-design-kit
title: "Asking the cluster what broke"
order: 18
date: 2026-12-27
summary: "Claude can now ask the lab cluster's logs, traces and metrics what failed, get an answer of 2 KB or less, and hand me a link to the dashboard that shows it."
status: published
---

Reading raw logs is the most expensive way to find an error. So Claude doesn't get raw logs.
Since December 27 it asks my lab cluster what went wrong and gets an answer of **2 KB or
less**, with a link to the dashboard that shows it.

What this had to prove: that an AI could look at what a running system recorded without
drowning in it, without being able to change it, and without being talked into something by
text it found there. Logs are full of words other people wrote. Anything an outsider can get
into a log, a model will one day read.

## How it works

The cluster keeps its logs, traces (the path one request takes through the system) and metrics
in one database, with SigNoz as the screen I look at. Claude talks to a small service of our
own that runs inside the cluster, using MCP, the protocol that lets it call tools.

The service is deliberately narrow:

- It reads the database with its own **read-only** account, with limits set on the database
  itself.
- Every query is written into the service. No tool accepts a query from Claude.
- A reply is at most 2 KB, or 8 KB if Claude asks for more, and it marks the text that came
  from telemetry as untrusted.
- It runs in **128 MiB** of memory and runs at most two queries at a time.

On the PC, a thin bridge passes questions on. The token it needs is read from the password
store at the first question, held in memory and never written into a client's settings.

The one thing it can change is a dashboard. When none of the dashboards kept in Git shows what
an error needs, Claude can make a one-off, and it has to say what's missing. That also opens an
idea for me with the link and a draft. I promote it, keep it or drop it, and old one-offs are
cleared out after a week or two unless I say to keep them.

## Two ways to do it

**Run it on the PC.** The case for it is real: no new service in the cluster, no image to build
and scan, and changes are just a script edit. When something breaks, I'd debug it at my own
desk.

**Run it in the cluster** (what we did). The PC version needs a way into the database from my
home network. That was the deciding point: the database stays off the network, and the limits
hold even if the service has a bug. The price was three pull requests, four cluster tests and
128 MiB.

*Wait, why not let the model write its own queries?* Because a model that can write any query
can also write a slow or a nosy one. A fixed list means a question no tool covers needs a
code change. I'll take that trade.

## What broke

It went to the test cluster on December 26, and test earned its name. With a few days of data
piled up, the status check could time out. The list of dashboards also cut a digit off its
dates. Both were fixed before it went to prod.

Then I tried a dashboard link in a private browser window, signed out. After signing in I got
the right dashboard with the wrong service and the wrong time: everything, for the last 30
minutes. The sign-in page remembers which dashboard you wanted and nothing else. Open the same
link a second time and it's right. We didn't hide that. Every reply with a link now says to
sign in first and then open it again.

## The numbers

| | |
|---|---|
| Reply size | 2 KB, or 8 KB on request |
| Memory | 128 MiB |
| Status check on prod | under half a second |
| Cluster tests | all 33 passing on the version both clusters run |

In a new Claude Code session on prod the tools loaded by themselves, listed the errors with the
dashboard that fits each, and gave a filled-in link for the top one.

What I haven't tried: I haven't seen the tools load in Claude Desktop, and keeping a one-off is
proven by cluster tests, not by hand. It also answers only on my home network, so a voice call
in the car can't ask it anything yet.

## If you're building one

- Give the reader its own read-only account and put the limits on the database, not in your
  code.
- Cap the reply size. A model that gets a page of logs spends your budget reading it.
- Treat log text as untrusted input.
- Click your own links while signed out. That's where mine failed.

## What's next

The dashboards it can point to will grow from the one-offs I decide to promote.

I built a tool to help me find what's broken, and then found one of its faults myself, by clicking a link.

## Files

In the kit: the service and its tests, the dashboards kept in Git, the bridge, the design spec
and the decision record.
