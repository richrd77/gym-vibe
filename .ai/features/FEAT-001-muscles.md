# Feature: Muscle Management

## Feature ID

FEAT-001

## Business Goal

Provide an option for user to add/edit/delete muscles. These muscles will be linked to Muscle groups and exercises by the user in the GUI.

The application is an offline-first progressive web application built using Angular and indexedDB.

---

# Dependencies

## Database Tables

### Muscle

Stores Muscle information.

| Column     | Type       |
| ---------- | ---------- |
| id         | TEXT (UUID)|
| name       | TEXT       |

---

# Feature Overview

User can input muscles as one time activity, User can add/update/delete muscles so that these can be linked to muscle groups and exercise in the other screens
---

# Use Case 1: View Muscles

## User Story

As a user

I want to view all the muscles, So that I can manage muscles.

---

## UI Components

list out all the muscles that are stored in DB

---


## Behaviour

User should see list of muscles stored in DB, each list item should have edit and delete option

---

# Use Case 2: Create Muscles

## User Story

As a user

I want to add new muscles.

---

## entry point

when user creates FAB new muscle screen is pops-up as a modal dialog

## UI Components

textbox for user to enter muscle name.

---


## Behaviour

User should to add new muscle that needs to be stored in DB

---

# Use Case 3: Edit Muscles

## User Story

As a user

I want to edit muscle name.

---

## entry point

when user clicks on any of the muscle from list screen edit screen pops-up as a modal dialog

## UI Components

textbox for user to enter muscle name.

---


## Behaviour

User should to edit muscle name that needs to be stored in DB

---

# Use Case 4: Delete Muscles

## User Story

As a user

I want to delete muscle name.

---

## entry point

when user clicks on delete button on any of the muscle from list screen delete ask confirmation as pops-up modal dialog, upon confirmation deletes the muscle from DB

---


## Behaviour

User should to delete muscle name stored in DB

---

# Business Rules

BR-001

Muscle name is mandatory in create and edit screens.

# Repository Requirements

MuscleRepository

Methods:

* getAllMuscles()
* CreateMuscle(muscle)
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

* Muscle groups
* Exercise
* Reports

Future features must use Muscle ID as the primary reference.
