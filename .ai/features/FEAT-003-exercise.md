# Feature: Exercise Management

## Feature ID

FEAT-003

## Business Goal

Provide an option for user to add/edit/delete exercise in the GUI.

The application is an offline-first progressive web application built using Angular and indexedDB.

---

# Dependencies

## Database Tables

### MuscleGroup

Stores exercise information.

| Column     | Type       |
| ---------- | ---------- |
| id         | TEXT (UUID)|
| name       | TEXT       |
| muscles    | TEXT (Array of muscleIds)       |

---

# Feature Overview

User can input exercise as one time activity, User can add/update/delete exercise for reporting purpose
---

# Use Case 1: View exercise

## User Story

As a user

I want to view all the exercise, So that I can manage Workout log.

---

## UI Components

list out all the exercise that are stored in DB

---


## Behaviour

User should see list of exercise stored in DB, each list item should have edit and delete option

---

# Use Case 2: Create exercise

## User Story

As a user

I want to add new exercise.

---

## entry point

when user creates FAB new exercise screen is pops-up as a modal dialog

## UI Components

- textbox for user to enter exercise name.
- an option to link/unlink muscles from FEAT-001

---


## Behaviour

User should be able to add new exercise that needs to be stored in DB

---

# Use Case 3: Edit exercise

## User Story

As a user

I want to edit exercise.

---

## entry point

when user clicks on the exercise lsit view exercise edit screen as a modal dialog

## UI Components

- textbox for user to enter exercise name.
- an option to link/unlink muscles from FEAT-001

---


## Behaviour

User should be able to edit exercise that needs to be stored in DB

---

# Use Case 4: Delete exercise

## User Story

As a user

I want to delete exercise.

---

## entry point

when user clicks on delete button on any of the exercise from list screen delete ask confirmation as pops-up modal dialog, upon confirmation deletes the exercise from DB

---


## Behaviour

User should to delete exercise stored in DB

---

# Business Rules

BR-003

exercise name is mandatory in create and edit screens.
exercise must have atleast 1 muscle linked to the exercise in create & edit screen.

# Repository Requirements

ExerciseRepository

Methods:

* getAllExercises()
* getExerciseByMuscleGroup(muscleGroup)
* getExerciseByMuscle(muscle)
* create(exercise)
* update(exercise)
* delte(exerciseId)
---

Testing Requirements

Unit Tests:

* Repository layer
* Service layer
* Validation layer

E2E Tests:

* Create Exercise
* Edit exercise

---

# Future References

This feature will be referenced by:

* workout log
* Homepage
* Reports

Future features must use Exercise ID as the primary reference.
