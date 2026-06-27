# Feature: Muscle Groups Management

## Feature ID

FEAT-002

## Business Goal

Provide an option for user to add/edit/delete muscle groups in the GUI.

The application is an offline-first progressive web application built using Angular and indexedDB.

---

# Dependencies

## Database Tables

### MuscleGroup

Stores Muscle Groups information.

| Column     | Type       |
| ---------- | ---------- |
| id         | TEXT (UUID)|
| name       | TEXT       |
| muscles    | TEXT (Array of muscleIds)       |

---

# Feature Overview

User can input muscle groups as one time activity, User can add/update/delete muscle groups for reporting purpose
---

# Use Case 1: View Muscle groups

## User Story

As a user

I want to view all the muscle groups, So that I can manage muscles & Execrises & Workout log.

---

## UI Components

list out all the muscle groups that are stored in DB

---


## Behaviour

User should see list of muscle groups stored in DB, each list item should have edit and delete option

---

# Use Case 2: Create Muscle group

## User Story

As a user

I want to add new muscle group.

---

## entry point

when user creates FAB new muscle group screen is pops-up as a modal dialog

## UI Components

- textbox for user to enter muscle group name.
- an option to link/unlink muscles from FEAT-001

---


## Behaviour

User should be able to add new muscle group that needs to be stored in DB

---

# Use Case 3: Edit Muscle group

## User Story

As a user

I want to edit muscle group.

---

## entry point

when user clicks on the muscle group lsit view muscle group edit screen as a modal dialog

## UI Components

- textbox for user to enter muscle group name.
- an option to link/unlink muscles from FEAT-001

---


## Behaviour

User should be able to edit muscle group that needs to be stored in DB

---

# Use Case 4: Delete Muscle group

## User Story

As a user

I want to delete muscle group.

---

## entry point

when user clicks on delete button on any of the muscle group from list screen delete ask confirmation as pops-up modal dialog, upon confirmation deletes the muscle group from DB

---


## Behaviour

User should to delete muscle group stored in DB

---

# Business Rules

BR-002

Muscle group name is mandatory in create and edit screens.
Muscle group must have atleast 1 muscle linked to the muscle group in create & edit screen.

# Repository Requirements

MuscleRepository

Methods:

* getAllMuscleGroups()
* CreateMuscleGroup(muscleGroup)
* update(muscle)
* delte(muscleId)
---

Testing Requirements

Unit Tests:

* Repository layer
* Service layer
* Validation layer

E2E Tests:

* Create muscle
* Edit muscle

---

# Future References

This feature will be referenced by:

* Home page
* Reports

Future features must use MuscleGroup ID as the primary reference.
