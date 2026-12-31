# Design: watch agent tasks

Status: draft

## Context

I ran the task board of Hermes Agent from its source (commit `beb10d096`, December 31, 2026) in a
throwaway folder, without its agents, its background service or an AI model.

| Finding | Effect here |
| --- | --- |
| **Hermes's `list` command changes the board.** It moved a waiting task to "ready" when its time had come | The connector must not use `list` |
| `boards export` changed no task and no history. It gives one picture of the whole board, with links, attempts, history and counts, in about a second. A reviewer measured 1.3 seconds for 2,005 tasks | The connector reads through this export |
| `show` gives the details of one task and takes almost a second each | Too slow to read a whole board |
| A held task was skipped in a trial of starting tasks | Holding is possible, and useful from 0.2 |
| One ordinary command releases a held task | A hold on Hermes is not proof of "approve first" |
| Most Hermes commands create a board where there is none | The connector looks for the board file first |
| `hermes --version` may go online, by its source code | The version is found another way |

## Goals / Non-Goals

**Goals.** Show one board truthfully, by mission. Keep everything about Hermes in one place, so that a
second system fits. Run on one computer with nothing else.

**Outside this change.** AI planning, approvals, pushing tasks, checks of responsibilities, several
users and several boards at once.

## Decisions

### 1. Watch first

A planner that shows wrong or old states would lead to wrong approvals later. Watching also can't
break anybody's board, so it is safe to try on real work.

### 2. The user decides what a mission is

Agents link tasks when they split up work, so links are a good first guess. They don't say why the
work is done. openPlanner therefore suggests a mission and the user accepts it. In 0.2 the AI will
draft the mission too, and the user will still accept it.

### 3. Done is not finished

An agent says when its task is done. Only the user knows whether the goal is met. So a mission with
only finished tasks is "ready to finish".

### 4. Responsibilities start as unknown

Nothing checks a responsibility in 0.1. Showing "on track" because its missions are finished would be a guess.
The list is still useful, because it shows what the missions are for.

### 5. How Hermes states are translated

| Hermes | openPlanner | Needs a person? |
| --- | --- | --- |
| `triage` | Planned | No |
| `triage`, after Hermes found a loop | Waiting, for attention | Yes |
| `todo` | Waiting, for another task | No |
| `scheduled` | Waiting, for a time or an event | No |
| `ready` | Ready | No |
| `running`, which the export shows as `ready` | Running, see below | No |
| `blocked`, needs input or a capability, or no reason given | Waiting, for that reason | Yes |
| `blocked`, temporary fault | Waiting, for that reason | Yes, because Hermes doesn't try again by itself |
| `blocked`, after Hermes gave up on failures | Failed | Yes |
| `review` | Waiting, for a review | No when Hermes's settings let an agent review it. Yes otherwise, or when the settings can't be read |
| `done` | Done | No |
| `archived` | Done or cancelled, from its history. Unknown when Hermes has deleted that history. Left out of the normal lists | No |

**Running tasks need care.** The export is made for moving a board to another computer. So Hermes
marks every running task as `ready` in the copy and closes its current attempt as `released`, with
the time of the export. The connector shows a task as Running when its newest attempt was closed in
that way at that moment.

When several rows fit a blocked task, the newest entry in its history decides.

Hermes can bring back a failed or archived task. Its state then changes like any other.

### 6. One small program

openPlanner is one Python program with a local database file and a web page. Hermes keeps its board
on one computer, so openPlanner runs there too.

The connector asks Hermes for an export without attachments and reads that copy, never the live
database. The export goes to a folder that only the user can read, and is deleted after each read.
It has a format number, but the copy inside follows Hermes's own database layout, which may change.
That is the price of reading without side effects. The version check and the test kit catch it, and
an export that can't be understood counts as a failed read.

An export copies the whole board. So the connector first looks at the size and time of the board's
files, and makes no new export when they haven't changed.

The version is the source revision of the Hermes installation, read from its folder without starting
Hermes, or the release number when there is no revision. The kit tests this without a network.

### 7. A secret link in place of accounts

A program that listens only on its own computer can still be reached by websites in the browser and
by other users of that computer. So it gives the user a secret link at start. Accounts come with
several users.

## Risks

- **Hermes changes often.** The connector names the versions that it was tested with and warns about others.
- **0.1 may feel thin.** It shows whole missions and what needs the user, which a board of columns does not.
- **Reading a large board may be slow.** The trial with a real board measures it.
- **The running state is worked out and not read.** A Hermes export that keeps it would be better. We could ask
  the Hermes project for one, with the owner's go-ahead.
- **Hermes may change what a command does.** The kit runs again for every new version, with tasks that are due.
