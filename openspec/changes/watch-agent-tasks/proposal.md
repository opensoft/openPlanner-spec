# Show the tasks of your AI agents as missions

Status: draft

## Why

AI agent systems keep their own task lists, and each one looks different. A list of tasks also
doesn't show what the work is for, or whether you are needed.

openPlanner is a planner for working with AI agents. You pick the agent system. openPlanner puts
one simple view on top of it. This first version only watches, because every later version depends
on showing the truth about what the agents are doing.

## What Changes

- **Sort work into two kinds.** A **responsibility** is something to keep true. A **mission** is
  something to get done. Tasks belong to missions.
- **Read tasks through a connector.** Each agent system gets its own connector, and all of them give
  openPlanner the same few task states.
- **Start with Hermes Agent.** Claude Code is planned as the second system.
- **Only watch.** Version 0.1 cannot change, start or stop anything in the agent system.
- **Show four views:** Today, Missions, One mission and Responsibilities.
- **Run alone** on one computer, with no other product installed except the agent system.

Not in 0.1: AI that drafts plans, approvals, pushing tasks, responsibilities that start missions,
accounts for several people, and a second agent system. AI planning and approvals come next, in 0.2.

## Capabilities

### New Capabilities

- [`missions`](specs/missions/spec.md): what missions, responsibilities and tasks are, how tasks
  are grouped, and what the views show
- [`agent-connectors`](specs/agent-connectors/spec.md): how openPlanner reads an agent system, and
  what a connector must prove
- [`standalone-app`](specs/standalone-app/spec.md): how openPlanner runs on its own and protects
  what it shows

### Modified Capabilities

None. This is the first change in this repository.

## Impact

- **openPlanner-code** gets the app, the Hermes connector, a stand-in agent system and a test kit.
- **openPlanner-spec** gets its first rules and an automatic check of them.
- Ratifying this approves the rules for 0.1. It does not approve a release.

The [design](design.md) explains the choices, and the [tasks](tasks.md) list the steps.
