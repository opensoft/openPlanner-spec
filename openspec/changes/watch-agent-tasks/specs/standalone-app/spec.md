## Purpose

Let one person install and use openPlanner without any other product except the agent system, and
keep what it shows on that person's computer.

## ADDED Requirements

### Requirement: openPlanner runs alone

openPlanner SHALL install, start and pass its tests without any product that builds on it. It SHALL
NOT need an online service, an account or a key of its own. A product that builds on openPlanner
SHALL NOT be named in the program that is shipped, its data formats or its tests. Files that the
repository layout standard supplies MAY name such a product. The automatic tests SHALL run from a public checkout, and
SHALL need no key and no AI model.

#### Scenario: A clean computer
- **WHEN** a person installs openPlanner on a computer that has only Hermes Agent with a board
- **THEN** the tasks of that board appear, and the person can group them into a mission

#### Scenario: The computer is offline
- **WHEN** the computer has no internet connection
- **THEN** openPlanner still starts, reads the local board and shows it

### Requirement: Only the user's own computer can open it

In this version, openPlanner SHALL accept connections only from the computer that it runs on. It
SHALL refuse requests that another website makes through the user's browser, and requests from anyone
who has not opened it with the secret link that it gives the user at start. The link SHALL work
once and SHALL then be replaced by a sign-in that stays in that browser and that scripts can't read.
The user SHALL be able to get a new link from the computer's command line without losing any work. Every
older link that was not used SHALL then stop working. The secret SHALL NOT stay in the page address, be
passed to another site or be visible to other users of the computer. openPlanner SHALL send nothing to another computer, and SHALL NOT make the agent
system do so. Its files SHALL be readable only by the user account that runs it.

#### Scenario: Another computer tries to connect
- **WHEN** another computer on the same network opens openPlanner's address
- **THEN** it gets no answer from openPlanner

#### Scenario: A website tries to read the tasks
- **WHEN** a website in the user's browser sends a request to openPlanner
- **THEN** the request is refused, and nothing is changed or shown

#### Scenario: A user follows a link from a task
- **WHEN** the user clicks a link in a task that leads to a website
- **THEN** the website gets no address, secret or task text from openPlanner

#### Scenario: The start link is used again
- **WHEN** someone opens the start link after the user has used it
- **THEN** openPlanner refuses it

#### Scenario: The user needs a new link
- **WHEN** the user gets a new link from the command line before the first one was used
- **THEN** the new link opens openPlanner with all missions unchanged, and the first one is refused

### Requirement: Text from tasks is only text

Everything that comes from the agent system SHALL be treated as untrusted text. openPlanner SHALL
show it and SHALL NOT run it, follow instructions in it or load anything that it links to. A link
SHALL open only when the user clicks it, and only when it is an ordinary web address. Any other kind of
link SHALL be shown as text.

#### Scenario: A task contains a script
- **WHEN** the title or result of a task contains a script or an image address
- **THEN** the text is shown as it is, nothing runs and nothing is loaded

#### Scenario: A link hides a script
- **WHEN** a task contains a link that would run a script when clicked
- **THEN** it is shown as text and can't be clicked

### Requirement: The user's own work is never lost silently

openPlanner SHALL keep missions, responsibilities and the user's choices in its own database. A
change SHALL be shown as saved only after it is stored. When it can't be stored, openPlanner SHALL
say so. openPlanner SHALL also keep the last known tasks there, so that it can show them after a
restart. When the database is damaged or was made by a newer version, openPlanner SHALL refuse to
start and SHALL leave the file as it is.

#### Scenario: A restart without Hermes
- **WHEN** openPlanner restarts while Hermes can't be reached
- **THEN** missions and responsibilities are unchanged, and the last known tasks are shown with their age

#### Scenario: The disk is full
- **WHEN** the user renames a mission and the change can't be stored
- **THEN** openPlanner says that it was not saved

#### Scenario: An older version opens a newer database
- **WHEN** the database was made by a newer version of openPlanner
- **THEN** openPlanner refuses to start, says why and changes nothing in it
