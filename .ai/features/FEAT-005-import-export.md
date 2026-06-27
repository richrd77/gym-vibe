# Feature: Data Management

## Feature ID

FEAT-005

## Business Goal

Provide an option for user to import/export data in the GUI.

The application is an offline-first progressive web application built using Angular and indexedDB.

---

# Feature Overview

User can import and export the data in json format
---

# Use Case 1: import data

## User Story

As a user

I want to import the whole data via json file, So that I can manage Workout log.

---

## UI Components

import all the data from json file and store in DB

---

# Use Case 2: export data

## User Story

As a user

I want to export the data in json format.

---


## UI Components

- just a button to export whole data in json format.

---


# Business Rules

BR-005

User imports the data by uploading the json file and clicks "import" to save the data in indexedDB
user exports the data by clicking "export" button to download the json file.
perform valiation during import of data before saving to DB

# Repository Requirements

workoutRepository

Methods:

* getAllData()
* InsertAddData()
---

Testing Requirements

Unit Tests:

* Repository layer
* Service layer
* Validation layer

E2E Tests:

* export data
* import data

---