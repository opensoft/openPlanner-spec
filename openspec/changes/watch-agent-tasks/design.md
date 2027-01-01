# Design: watch agent tasks

Status: draft

## Context

I ran the task board of Hermes Agent from its source (commit `beb10d096`, December 31, 2026) in a
throwaway folder, without its agents, its background service or an AI model.

| Finding | Effect here |
| --- | --- |
| **Hermes's `list` command changes the board.** It moved a waiting task to "ready" when its time had come | The connector must not use `list` |
| Every start of Hermes's command line first does upkeep. In a trial without a network, `boards export` rewrote an older settings file and started the installer for Hermes's plugins. That installer downloads them when it can | The connector must not start Hermes's programs |
| A read-only copy of the board file, made with SQLite's backup function, was whole in all 376 trials while another program was writing. In 12 trials on quiet boards, nothing in the Hermes folder changed except two helper files of SQLite. A copy of 40,000 short tasks took 0.14 seconds | The connector reads through such a copy |
| `show` gives the details of one task and takes almost a second each | Too slow to read a whole board |
| A held task was skipped in a trial of starting tasks | Holding is possible, and useful from 0.2 |
| One ordinary command releases a held task | A hold on Hermes is not proof of "approve first" |
| Most Hermes commands create a board where there is none | The connector looks for the board file and never creates one |
| `hermes --version` may go online, by its source code | The version is found another way |
| Hermes starts a ready task or a review only when it is assigned to an agent that it can run. It skipped those that were assigned to a person or to nobody | Whether a task needs a person depends on who it is assigned to |
| A scheduled task without a time stayed where it was when Hermes looked for work | It needs a person |
| When Hermes holds a task back, it writes that in the history at every look | This is a sign that Hermes is at work |
| Hermes's cleanup command deletes the old history of done tasks. A done task that was put away after that had no sign of "done" left in its history | openPlanner keeps the outcome that it knew |
| A running task whose agent was gone stayed "running" until Hermes's service looked for work again. Reading the board did not change that | A lost agent is a sign that Hermes has stopped |
| Hermes numbers its history entries. Deleting a task did not set the count back | The count shows whether it is still the same board |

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
| `triage` | Planned | No, see below |
| `triage`, after Hermes failed to work it out | Planned | Yes, for the reason that Hermes gives. Hermes tries again, but a person may have to remove the cause |
| `triage`, after Hermes found a loop | Waiting, for attention | Yes |
| `todo` | Waiting, for another task | No |
| `scheduled`, with a time | Waiting, for that time | No |
| `scheduled`, without a time | Waiting, for the reason given | Yes, because Hermes doesn't wake it by itself |
| `ready` | Ready | No when Hermes can start it by itself, see below. Yes otherwise |
| `ready`, and Hermes holds it back | Waiting, for the reason that Hermes gives | Yes for a sign-in or account problem, because Hermes doesn't try again by itself. Yes for an open pull request, because after a day Hermes does the work a second time. No otherwise |
| `running` | Running | No |
| `blocked`, needs input or a capability, or no reason given | Waiting, for that reason | Yes |
| `blocked`, temporary fault | Waiting, for that reason | Yes, because Hermes doesn't try again by itself |
| `blocked`, after Hermes gave up on failures | Failed | Yes |
| `review` | Waiting, for a review | No when Hermes's settings let agents do reviews and Hermes can start this one by itself, see below. Yes otherwise |
| `done` | Done | No |
| `archived` | Done or cancelled, from its history, see below. Left out of the normal lists | No |

**Who can start a task.** Hermes starts a task by itself only when it is assigned to one of its own
agents that may run on this computer. A task without an assignee never counts. Hermes can have a default
agent, but then it assigns the task at its next look, and the task counts from then on. The connector
reads this from Hermes's settings files and its folders of agents. Several Hermes profiles can each run
the service with their own settings. When these differ, or when the connector can't read them, the task
counts as needing a person. Some people let another program pick up tasks under a name that Hermes
doesn't know. openPlanner can't see that, so these tasks count as needing a person too.

**Agents that don't seem to be running.** Hermes looks for work once a minute by default, so a task that
has just become ready says nothing yet. When Hermes holds a task back, it writes that down at every
look. Such an entry is a sign of work for ten minutes, and after that the task counts as ready again.
Hermes also waits when the computer is busy with other boards, and doesn't write that down. That is why
openPlanner says "don't seem to be running", and not more.

**Lost agents.** An agent holds a claim on its running task and renews it while it works. An agent counts as
lost when the claim has run out or is missing. At its next look, usually within a minute, Hermes's
background service extends the claim if the agent still lives, and ends the task if not. Only that service
does this. So a claim that ran out a moment ago says nothing yet, and one that ran out ten minutes ago
means that the service has stopped.

**Ideas.** By default Hermes works out ideas by itself. When someone has turned that off, an idea waits
until a person wants it. It is shown in the lists, but not in Today, because nobody is waiting for it now.

**Put-away tasks.** The newest entry that completed the task or moved it back decides. With no such
entry the task was cancelled, but only when its history still begins with its creation. Otherwise a part
was deleted, and openPlanner uses the outcome that it knew. Hermes keeps the time of completion after a
cleanup, but that is no proof. It also stays when somebody moves a done task back.

**The same board.** Hermes never gives the number of a history entry twice, and the board file holds the
highest one it has given. When that is lower than before, the board is an older copy. The newest entry
itself is no proof, because it disappears with its task.

When several rows fit a blocked task, the newest entry that blocked it or gave up on it decides.
Comments and edits are entries too, and don't count.

Hermes can bring back a failed or archived task. Its state then changes like any other.

### 6. One small program

openPlanner is one Python program with a local database file and a web page. Hermes keeps its board
on one computer, so openPlanner runs there too.

The connector makes a copy of the board file with SQLite's backup function and reads that copy. It opens
the board file for reading only, and never starts Hermes's command line. The copy is one picture of the
board at one moment, and is complete when SQLite says so and its check of the copy passes. It goes to a
folder that only the user can read, and is deleted after each read. SQLite may leave two helper files
beside the board, `kanban.db-wal` and `kanban.db-shm`, as Hermes itself does.

The file follows Hermes's own database layout, which may change. That is the price of reading without side
effects. The version check and the test kit catch it, and a copy that can't be understood counts as a
failed read.

Before a copy, the connector looks at the size and time of `kanban.db` and `kanban.db-wal`, and makes no
new copy when both are unchanged. It notes them before it copies, so that a change during the copy is not
missed. Hermes's settings and its folders of agents are not part of the board, so the connector reads them
every time. The settings can hold keys, so it keeps only the few values that it needs. What depends on the
clock, such as a start time that has passed, is worked out again each time a view is shown.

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
- **The connector reads Hermes's own file.** A Hermes command that only reads a board would be better. We could
  ask the Hermes project for one, with the owner's go-ahead.
- **Hermes may change what it does by itself.** The kit runs again for every new version, with tasks that are due.
