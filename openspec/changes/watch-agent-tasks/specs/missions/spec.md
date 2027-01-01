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

A task is **over** when its last known state is done or cancelled, or when it was put away in the agent
system. This also holds when the task is no longer there. A task that disappeared in any other state is
over when the user has acknowledged that.

A mission SHALL be open until the user ends it as **finished** or **stopped**. When an open mission has
tasks and all of them are over, openPlanner SHALL show "ready to finish" if at least one of them is done
or was put away with an unknown outcome, and "nothing left to do" if not. openPlanner SHALL NOT end the
mission itself. Ending a mission SHALL change nothing in the agent system. While a task of an ended
mission is not over, openPlanner SHALL show that work may still be going on. The user SHALL be able to
open an ended mission again.

#### Scenario: Every task is done
- **WHEN** the last task of a mission is done
- **THEN** the mission shows "ready to finish" and stays open until the user decides

#### Scenario: Every task was cancelled
- **WHEN** every task of an open mission was cancelled
- **THEN** Today shows that the mission has nothing left to do, and it stays open until the user decides

#### Scenario: A stopped mission still has running tasks
- **WHEN** the user stops a mission while one of its tasks is running
- **THEN** openPlanner says that the task is still running in the agent system

#### Scenario: Finished work is cleaned up
- **WHEN** every task of an open mission was done and put away, and Hermes then deletes their history
- **THEN** the mission still shows "ready to finish", and none of these tasks appears in Today

#### Scenario: An ended mission is cleaned up
- **WHEN** every task of an ended mission was put away, and Hermes then deletes their history
- **THEN** openPlanner does not say that work may still be going on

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
| **Today** | What needs me now? | Tasks that need a person, failed and unknown tasks, tasks that are no longer there until the user acknowledges them, choices about tasks, missions that are ready to finish or have nothing left to do, a lost connection, and agents that don't seem to be running |
| **Missions** | How is each piece of work going? | Every open mission, with how many tasks are done and whether any is stuck. Ended ones on request |
| **One mission** | What is happening in it? | Its goal, its tasks in order of dependency, and the state, agent and result of each |
| **Responsibilities** | What do we keep true? | Each active one with its state and missions. Retired ones on request |

The connector SHALL say for each planned, ready and waiting task whether it needs a person. A ready
task, or one that waits for a review, SHALL count as needing a person when no agent can start it by
itself, for example because it is assigned to a person or to nobody. When the connector can't tell,
the task SHALL count as needing one. A task is **stuck** when it has failed, is unknown, needs a
person or is no longer there and not acknowledged. A task that was put away in the agent system SHALL
NOT appear in Today or count as stuck, also when its outcome is unknown or when it is deleted later.

openPlanner SHALL say that the agents **don't seem to be running** when all of this is true:

- For at least ten minutes there has been work that the agent system should have taken up by itself.
- No task is running, except tasks whose agent has been lost for at least ten minutes.
- In those ten minutes no task has started or ended, and the agent system has left no other sign that
  it is at work.

Work that the agent system should take up is a ready task or a review that an agent can start, a task
that waits for a time that has passed or only for tasks that are done, cancelled or put away, an idea
that the agent system works out by itself, and a running task whose agent is lost. An agent is **lost**
when the agent system's own time limit for a sign of life has run out. A task that needs a person SHALL
NOT count as such work.

The connector SHALL document how it sees lost agents and signs of work. When the board doesn't show
since when there has been such work, the time SHALL start when openPlanner first saw it. The user SHALL
be able to change the ten minutes.

When nothing needs the user, Today SHALL say so, but only while the last read is current. The views
SHALL use the same words and the same layout for every agent system. A task that waits SHALL show what
it waits for, or say that the reason is unknown.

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

#### Scenario: A review waits for a person
- **WHEN** a task waits for a review and is assigned to a person or to nobody, and Hermes's settings let agents do reviews
- **THEN** Today shows the task as needing a person

#### Scenario: No agent will start a ready task
- **WHEN** a task is ready and assigned to nobody
- **THEN** Today shows the task as needing a person
- **AND** Today does not say because of it that the agents don't seem to be running

#### Scenario: The agents are not running
- **WHEN** the board can be read, a task that an agent can start has been ready for ten minutes, none is running, and Hermes has shown no sign of work in that time
- **THEN** Today says that the agents don't seem to be running

#### Scenario: Hermes stopped while a task was running
- **WHEN** Hermes and its agents stopped during a task, and the agent's time for a sign of life ran out more than ten minutes ago
- **THEN** Today says that the agents don't seem to be running, although Hermes still calls the task running

#### Scenario: An agent is busy for a long time
- **WHEN** an agent's time for a sign of life ran out a minute ago, and another task has waited for an hour
- **THEN** Today does not say that the agents don't seem to be running

#### Scenario: Only an idea is left
- **WHEN** Hermes is set to work out ideas by itself, the only open task has been an idea for ten minutes, and Hermes has shown no sign of work in that time
- **THEN** Today says that the agents don't seem to be running

#### Scenario: Hermes can't work out an idea
- **WHEN** Hermes tried to work out an idea and noted that it failed
- **THEN** Today shows the task as needing a person, with the reason that Hermes gives

#### Scenario: The first task after a quiet day
- **WHEN** nothing has happened on the board for a day, and a new task has been ready for one minute
- **THEN** Today does not say that the agents don't seem to be running

#### Scenario: Only a review is left
- **WHEN** the only open task has waited ten minutes for a review that an agent may do, and Hermes has shown no sign of work in that time
- **THEN** Today says that the agents don't seem to be running

#### Scenario: Hermes holds a task back
- **WHEN** a task has been ready for an hour, and Hermes noted a minute ago that it holds the task back because of a usage limit
- **THEN** the task is shown as waiting for that reason, and Today does not say that the agents don't seem to be running
