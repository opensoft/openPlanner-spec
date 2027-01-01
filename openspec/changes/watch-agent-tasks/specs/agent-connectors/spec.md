## Purpose

Read the tasks of the agent system that the user picks, in one uniform way, without claiming control
that openPlanner does not have.

A **connector** is the part of openPlanner that translates for one agent system.

## ADDED Requirements

### Requirement: The user picks the agent system

The user SHALL choose which agent system and which board openPlanner connects to. openPlanner SHALL
work with one board at a time in this version. The first connector SHALL be for Hermes Agent.

A board SHALL be identified by the place where the agent system keeps it and the board's own name. A
connector SHALL always ask for that exact board. A change of the agent system's current board, or a
setting in the environment, SHALL NOT change which board is read.

Missions and views SHALL NOT depend on which connector is used. Nothing that is special to one agent
system SHALL appear in openPlanner's code outside its connector. The name of the system and its own words MAY be
shown to the user.

#### Scenario: The stand-in replaces Hermes
- **WHEN** the tests use the stand-in agent system in place of Hermes
- **THEN** every view works, and no code outside a connector has changed

#### Scenario: The user picks another board
- **WHEN** the user connects openPlanner to a different board
- **THEN** tasks of the two boards are never mixed up, even when they have the same ID
- **AND** missions of the first board are kept and are shown again when the user returns to it

#### Scenario: An agent switches the current board
- **WHEN** an agent changes which board is current in Hermes
- **THEN** openPlanner still reads the board that the user picked

### Requirement: Every connection shows its level

Each connection SHALL have exactly one of these levels:

| Level | openPlanner can |
| --- | --- |
| **Watch** | Read tasks and change nothing |
| **Work together** | Also create and change tasks |
| **Approve first** | Also make sure that no task starts before it is approved |

This version SHALL offer only **watch**. Every view SHALL show the level. openPlanner SHALL NOT show
a level that the test kit has not proven for that connector. A hold that an agent can release by
itself SHALL NOT count as proof of "approve first".

#### Scenario: A user looks at a running task
- **WHEN** a user opens a task on a watched board
- **THEN** the view shows "watch" and offers no button to start, stop or change the task

### Requirement: Watching changes nothing

A connector at the "watch" level SHALL NOT create, change, start, stop or delete anything in the agent
system. This covers its tasks, links, comments, attempts and their history, and also its settings and
programs. The connector SHALL contain no call that does this. It SHALL use only ways of reading that the
test kit has shown to be free of such effects, also when a task is due to start. The name of a call SHALL
NOT count as proof. The connector SHALL NOT start a program of the agent system when that start can change
settings, install something or go online. It SHALL NOT create a board or start the agent system. It SHALL
check that the board exists before it reads it, and SHALL say so when there is none.

The agent system's own logs and caches, and helper files that appear when a board is opened for reading,
MAY change. The connector's documentation SHALL list them.

#### Scenario: openPlanner watches for a day
- **WHEN** openPlanner has watched a board on which nobody else worked
- **THEN** the tasks, their history and the agent system's settings are the same as before

#### Scenario: Hermes was updated but not started yet
- **WHEN** openPlanner reads the board after Hermes was updated, and before anybody has started Hermes
- **THEN** Hermes's settings are unchanged, and nothing was downloaded or installed

#### Scenario: A waiting task becomes due
- **WHEN** a task on the board has reached its start time, the agents are not running, and openPlanner reads the board
- **THEN** the task has the same state and history after the read as before it

#### Scenario: There is no board yet
- **WHEN** the user picks a place that has no board
- **THEN** openPlanner says that it found none, and no board is created there

### Requirement: Task states are uniform

A connector SHALL give each task exactly one of these states:

| State | Meaning |
| --- | --- |
| **Planned** | It is an idea or not worked out yet |
| **Ready** | Nothing holds it back, and it has not started |
| **Running** | An agent is working on it |
| **Waiting** | It waits for a person, another task, a time, a review or something else |
| **Done** | The agent system says that it is done |
| **Failed** | It did not succeed, and the agent system will not try again by itself |
| **Cancelled** | It was dropped before it was done |
| **Unknown** | The connector does not know what the agent system's state means |

The agent system SHALL be the source of a task's state. openPlanner SHALL NOT change it or guess it.
A connector SHALL document how it works out each state. When the agent system has deleted the history
that shows how a task ended, openPlanner SHALL keep the outcome that it knew before. When it knew
none, the state SHALL be "unknown". Missing history SHALL NOT be read as "cancelled".

"Done" SHALL be shown as what the agent system reports, and not as proof that the work is right. For
an unknown state, openPlanner SHALL show the agent system's own word.

#### Scenario: Hermes adds a new state
- **WHEN** a new version of Hermes gives a task a state that the connector does not know
- **THEN** the task is shown as "unknown" with that word, and is not left out

#### Scenario: Hermes deletes the history of a known task
- **WHEN** openPlanner knew that a task was done, and Hermes deletes the history that shows it
- **THEN** the task still counts as done, also after it is put away

#### Scenario: The history was deleted before the first read
- **WHEN** the first read of a board finds a task that was put away, and the history that shows how it ended is gone
- **THEN** its outcome is "unknown", and not "cancelled"

### Requirement: What is shown is current or says that it is not

openPlanner SHALL start a new read of the board at least every 30 seconds while a view is open. Each
read SHALL be one picture of the whole board at one moment. Every view SHALL show when the last
complete read ended. A read SHALL be **current** for 90 seconds after it ended. After two minutes
without a complete read, the connection SHALL count as **lost**.

When the connector can show that the board has not changed since the last complete read, that check
SHALL count as a complete read. Every read and every such check SHALL include the settings of the agent
system that the connector uses, and a change of them SHALL take effect at once. The connector SHALL
keep only the settings that it needs.

Each connector SHALL document how it knows that a read is complete. Where the agent system states how
many tasks and links there are, the numbers SHALL match. After a failed or partial read, openPlanner
SHALL keep the last known tasks, SHALL say that they may be out of date and SHALL keep trying.

When a task is missing from a complete read, openPlanner SHALL show it in its mission as "no longer
there" with its last known state. It SHALL NOT show it as done or cancelled for that reason.

When a board that had tasks suddenly has none, or when its history has gone back to an earlier point,
openPlanner SHALL keep the last known tasks and ask the user whether this is still the same board. A
deleted task SHALL NOT count as history that has gone back.

#### Scenario: Hermes stops answering
- **WHEN** Hermes can't be read for ten minutes
- **THEN** the views keep the last known tasks, show how old they are and say that the connection is lost

#### Scenario: The board file was replaced
- **WHEN** the board had 40 tasks and the next read returns none
- **THEN** openPlanner keeps showing the 40 with their age, and asks the user what happened

#### Scenario: An older copy of the board is put back
- **WHEN** the board file is replaced by a copy from last week
- **THEN** openPlanner keeps the last known tasks and asks the user whether this is still the same board

#### Scenario: Only half the board arrives
- **WHEN** a read stops halfway
- **THEN** no task is shown as "no longer there" because of it

#### Scenario: The numbers don't match
- **WHEN** the agent system says that the board has 40 tasks, and the read holds 39
- **THEN** the read counts as failed, and the last known tasks stay

#### Scenario: Nothing has changed
- **WHEN** the connector finds that neither the board nor the settings have changed since the last complete read
- **THEN** the views show the time of this check as the last complete read, and the connection is not lost

#### Scenario: Only a setting has changed
- **WHEN** someone turns off reviews by agents in Hermes's settings, and the board itself does not change
- **THEN** after the next read or check, the tasks that wait for a review are shown as needing a person

#### Scenario: A task was deleted
- **WHEN** a task of a mission is deleted in the agent system
- **THEN** the mission shows it as "no longer there", with its last known state

#### Scenario: The task with the newest history was deleted
- **WHEN** the task that changed last is deleted, and other tasks are still on the board
- **THEN** it is shown as "no longer there", and openPlanner does not ask whether this is still the same board

### Requirement: A connector passes the test kit

openPlanner SHALL have a test kit that every connector must pass before it is offered. The kit SHALL
check the states, which waiting tasks need a person, the links between tasks, failed and partial
reads, a missing or replaced board, that watching changes nothing, and the level that the connector
claims. To show that watching changes nothing, it SHALL compare the agent system's whole folder before and
after. The tasks in the kit SHALL include one that is running, one whose agent is lost, ready tasks and
reviews that no agent can start, and one that was put away and has lost its history. The kit SHALL run
against the stand-in, and against the real agent system in a throwaway folder, without an AI model and
without a network.

A connector SHALL name the versions of the agent system that passed: the exact source revision where
there is one, and otherwise the release number. It SHALL find the installed version without going
online. With any other version, or one that it can't find out, openPlanner SHALL warn the user and MAY go on. When it cannot understand the answers, it SHALL treat
the read as failed.

#### Scenario: Hermes was updated
- **WHEN** the installed version of Hermes is not one that passed the kit
- **THEN** openPlanner shows a warning that names the tested version and the installed one

#### Scenario: A connector claims too much
- **WHEN** a connector claims "approve first", and an agent in the kit can release its own held task
- **THEN** the kit fails that connector
