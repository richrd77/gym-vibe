# Feature: workout Management

## Feature ID

FEAT-004

## Business Goal

Provide an option for user to add/edit/delete workout in the GUI.

The application is an offline-first progressive web application built using Angular and indexedDB.

---

# Dependencies

## Database Tables

### workout

Stores workout information.

| Column     | Type       |
| ---------- | ---------- |
| id         | TEXT (UUID)|
| date       | TEXT       |
| exerciseId | TEXT       |
| weight     | TEXT (KG)  |
| Reps       | TEXT       |

---

# Feature Overview

User can input workout on a daily basis, User can add/update/delete workout for reporting purpose
---

# Use Case 1: View workout

## User Story

As a user

I want to view all the workout, So that I can manage Workout log.

---

## UI Components

list out all the workout that are stored in DB

---


## Behaviour

User should see list of workout stored in DB, each list item should have edit and delete option

---

# Use Case 2: Create workout

## User Story

As a user

I want to add new workout.

---

## entry point

when user clicks FAB new workout in home page screen is pops-up as a modal dialog

## UI Components

- textbox for user to enter weights, reps, date (date picker).
- an option to select exercise from FEAT-003

---


## Behaviour

User should be able to add new workout that needs to be stored in DB

---

# Use Case 3: Edit workout

## User Story

As a user

I want to edit workout.

---

## entry point

when user clicks on the workout lsit view workout edit screen as a modal dialog

## UI Components

- textbox for user to enter workout name.
- an option to link/unlink muscles from FEAT-001

---


## Behaviour

User should be able to edit workout that needs to be stored in DB

---

# Use Case 4: Delete workout

## User Story

As a user

I want to delete workout.

---

## entry point

when user clicks on delete button on any of the workout from list screen delete ask confirmation as pops-up modal dialog, upon confirmation deletes the workout from DB

---


## Behaviour

User should to delete workout stored in DB

---

# Business Rules

BR-004

all the fields are mandatory in create and edit screens.
workout must have only 1 exercise linked to the workout in create & edit screen.

# Repository Requirements

workoutRepository

Methods:

* getAllworkouts()
* getworkoutByworkout(workout)
* getworkoutByMuscle(muscle)
* create(workout)
* update(workout)
* delte(workoutId)
---

Testing Requirements

Unit Tests:

* Repository layer
* Service layer
* Validation layer

E2E Tests:

* Create workout
* Edit workout

---

# Future References

This feature will be referenced by:

* Homepage
* Reports

Future features must use workout ID as the primary reference.
