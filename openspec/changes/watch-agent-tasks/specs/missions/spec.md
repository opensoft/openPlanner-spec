## Purpose

Show the work of AI agents by what it is for, and show where a person is needed.

These words have a fixed meaning:

- **Task:** one piece of work in the agent system.
- **Mission:** something to get done. It has a goal and it ends.
- **Responsibility:** something to keep true. It has no finish line.
- **User:** the person who uses this copy of openPlanner.

## ADDED Requirements

### Requirement: Work is a mission or a responsibility

A mission SHALL have a name and a goal. A responsibility SHALL state what must stay true. A
responsibility SHALL NOT hold tasks itself. It MAY hold missions, and a mission MAY exist without a
responsibility. A mission SHALL belong to at most one responsibility, and a responsibility SHALL NOT
belong to another.

Only the user SHALL create, change, end or retire them. The one exception is that a new linked task
MAY join a mission by itself, as the rule for linked tasks says. A suggested mission SHALL count as a mission
only after the user accepts it.

#### Scenario: A mission under a responsibility
- **WHEN** the user puts the mission "Update the sign-in library" under "Keep our software secure"
- **THEN** the responsibility shows that mission, and the mission keeps its own goal and tasks

#### Scenario: A mission on its own
- **WHEN** the user creates a mission and names no responsibility
- **THEN** it works like any other mission

### Requirement: Every task is shown once

Every task that the connected board returns SHALL appear exactly once: in one mission, or in the
list "No mission yet". A task SHALL NOT belong to two missions. A task that was put away in the
agent system MAY be left out of the normal lists, and the user SHALL be able to show it.

#### Scenario: A task belongs nowhere
- **WHEN** an agent creates a task that no mission covers
- **THEN** the task appears under "No mission yet"

### Requirement: Linked tasks suggest a mission

When tasks without a mission depend on each other, openPlanner SHALL suggest one mission for the
group. The tasks SHALL stay under "No mission yet" until the user accepts it. The user SHALL be able
to change the suggestion, dismiss it, or move any task to another mission.

A new task that depends on a task of an open mission, or that a task of that mission depends on, SHALL
join it and SHALL be marked as new until the user has seen it. When a task that is already under "No
mission yet" gets such a link, openPlanner SHALL suggest the mission and SHALL NOT move the task. When a new task has links to more than
one open mission, it SHALL join none, and openPlanner SHALL show the choice. A task that the user has
placed SHALL stay there until the user moves it. openPlanner SHALL NOT join two missions by itself.
A dismissed suggestion SHALL come back only when its group of tasks has changed.

#### Scenario: Agents split a task into six
- **WHEN** an agent creates six tasks that depend on each other and belong to no mission
- **THEN** openPlanner suggests one mission with those six tasks

#### Scenario: A mission grows
- **WHEN** an agent adds a task that depends on a task of an open mission
- **THEN** the new task joins that mission and is marked as new

#### Scenario: A task links two missions
- **WHEN** a new task depends on tasks from two open missions
- **THEN** it joins neither, and the user is asked where it belongs

#### Scenario: The user moved a task
- **WHEN** the user moved a task out of its linked group, and the board is read again
- **THEN** the task stays where the user put it

### Requirement: A mission ends when the user says so

A mission SHALL be open until the user ends it as **finished** or **stopped**. When every task of an
open mission is done or cancelled, or is gone and the user has acknowledged that, and at least one
is done, openPlanner SHALL show "ready to
finish" and SHALL NOT finish it. Ending a mission SHALL change nothing in the agent system. While
a task of an ended mission is not done or cancelled, openPlanner SHALL show that work may still be
going on. The user SHALL be able to open an ended mission again.

#### Scenario: Every task is done
- **WHEN** the last task of a mission is done
- **THEN** the mission shows "ready to finish" and stays open until the user decides

#### Scenario: A stopped mission still has running tasks
- **WHEN** the user stops a mission while one of its tasks is running
- **THEN** openPlanner says that the task is still running in the agent system

### Requirement: A responsibility never claims more than is known

A responsibility SHALL be active until the user retires it. In this version, its state SHALL always
be shown as **unknown**, with the reason that nothing checks it yet. Finished missions SHALL NOT
change that. When a responsibility is retired, its missions SHALL stay.

#### Scenario: All its missions are finished
- **WHEN** every mission of a responsibility is finished
- **THEN** its state is still "unknown", because no check has shown that it is true

### Requirement: Four views answer four questions

| View | Answers | Shows |
| --- | --- | --- |
| **Today** | What needs me now? | Tasks that need a person, failed and unknown tasks, tasks that are no longer there until the user acknowledges them, choices about tasks, missions that are ready to finish, a lost connection, and agents that aren't running |
| **Missions** | How is each piece of work going? | Every open mission, with how many tasks are done and whether any is stuck. Ended ones on request |
| **One mission** | What is happening in it? | Its goal, its tasks in order of dependency, and the state, agent and result of each |
| **Responsibilities** | What do we keep true? | Each active one with its state and missions. Retired ones on request |

The connector SHALL say for each waiting task whether it needs a person. When the connector can't
tell, the task SHALL count as needing one. A task is **stuck** when it has failed, is unknown, needs
a person or is no longer there and not acknowledged. A task that was put away in the agent system SHALL NOT
appear in Today or count as stuck, also when its outcome is unknown. For "ready to finish", an
unknown outcome of such a task SHALL count like a cancelled one.

The agents SHALL be shown as **not running** when at least one task is ready, none is running, and no
task has started or ended for ten minutes. The user SHALL be able to change that time. When nothing
needs the user, Today SHALL say so, but only while the last read is current. The views SHALL use the same words and the same layout for every
agent system. A task that waits SHALL show what it waits for, or say that the reason is unknown.

#### Scenario: A task waits for an answer
- **WHEN** a task is blocked because an agent needs an answer from a person
- **THEN** Today shows the task, its mission and the agent's question

#### Scenario: Nothing needs the user
- **WHEN** no item belongs in Today and the last read is current
- **THEN** Today says that nothing needs the user now

#### Scenario: The connection is lost on a quiet day
- **WHEN** no known task needs the user, and the agent system can't be reached
- **THEN** Today shows the lost connection and does not say that nothing needs the user

#### Scenario: Hermes gives up on a loop
- **WHEN** Hermes parks a task for attention because it was blocked again and again for the same reason
- **THEN** Today shows that task as needing a person, and not as a planned idea

#### Scenario: The agents are not running
- **WHEN** the board can be read, a task is ready, none is running, and nothing has started or ended for ten minutes
- **THEN** Today says that the agents don't seem to be running

#### Scenario: Old tasks lose their history
- **WHEN** Hermes deletes the history of a task that was put away last month
- **THEN** the task does not appear in Today and does not keep its mission from being ready to finish
