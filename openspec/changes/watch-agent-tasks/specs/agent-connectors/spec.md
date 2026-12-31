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

A connector at the "watch" level SHALL NOT create, change, start, stop or delete anything in the
agent system's tasks, links, comments, attempts or their history, and SHALL contain no call that
does. It SHALL use only reading calls that the test kit has shown to be free of such effects, also
when a task is due to start. The name of a call SHALL NOT count as proof. It SHALL NOT create a
board or start the agent system. It SHALL check that the board exists before it calls the agent
system, and SHALL say so when there is none.

The agent system's own logs and caches MAY change. The connector's documentation SHALL list them.

#### Scenario: openPlanner watches for a day
- **WHEN** openPlanner has watched a board on which nobody else worked
- **THEN** the tasks and their history are the same as before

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
that is needed for that, the state SHALL be "unknown".

"Done" SHALL be shown as what the agent system reports, and not as proof that the work is right. For
an unknown state, openPlanner SHALL show the agent system's own word.

#### Scenario: Hermes adds a new state
- **WHEN** a new version of Hermes gives a task a state that the connector does not know
- **THEN** the task is shown as "unknown" with that word, and is not left out

### Requirement: What is shown is current or says that it is not

openPlanner SHALL start a new read of the board at least every 30 seconds while a view is open. Each
read SHALL be one picture of the whole board at one moment. Every view SHALL show when the last
complete read ended. A read SHALL be **current** for 90 seconds after it ended. After two minutes
without a complete read, the connection SHALL count as **lost**. When
the connector can show that the board has not changed since the last complete read, that check SHALL
count as a complete read. Each connector SHALL document how it knows that a read is complete. Where
the agent system states how many tasks and links there are, the numbers SHALL match. After a failed or
partial read, openPlanner SHALL keep the last known tasks, SHALL say that they may be out of date and SHALL keep trying.

When a task is missing from a complete read, openPlanner SHALL show it in its mission as "no longer there" with its last
known state. It SHALL NOT show it as done or cancelled for that reason. When a board that had tasks suddenly has
none, or its newest history entry is older than the newest one in the last complete read, openPlanner SHALL keep the last
known tasks and ask the user whether this is still the same board.

#### Scenario: Hermes stops answering
- **WHEN** Hermes can't be read for ten minutes
- **THEN** the views keep the last known tasks, show how old they are and say that the connection is lost

#### Scenario: The board file was replaced
- **WHEN** the board had 40 tasks and the next read returns none
- **THEN** openPlanner keeps showing the 40 with their age, and asks the user what happened

#### Scenario: Only half the board arrives
- **WHEN** a read stops halfway
- **THEN** no task is shown as "no longer there" because of it

#### Scenario: A task was deleted
- **WHEN** a task of a mission is deleted in the agent system
- **THEN** the mission shows it as "no longer there", with its last known state

### Requirement: A connector passes the test kit

openPlanner SHALL have a test kit that every connector must pass before it is offered. The kit SHALL
check the states, which waiting tasks need a person, the links between tasks, failed and partial
reads, a missing or replaced board, that watching changes nothing, and the level that the connector
claims. The states in the kit SHALL include a task that is running during the read.
The kit SHALL run against the stand-in, and against the real
agent system in a throwaway folder without an AI model.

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
