# Feature: Reports page

## Feature ID

FEAT-007

## Business Goal

reports page should provide the visual representation of max weight i trained for the exercise. 
---

# Feature Overview

provides an option to select the exercise and provide the visual representation (line graph) of max weight for a given exercise in the last 6 months (customizable start date and end date)
---

# Use case 1: Weight progress
this use case should provide a visual representation (line graph) of weights progression for a given duration.
User must select execrise and line graph should be updated as per the data from the DB for selected execrise.
use first exercise from db as the default selection.

## UI component
User can change the exercise and line graph must be updated accordingly.

---

# Use case 2: Exercises performed
this use case should provide a visual representation (bar graph) of all the exercises for a given muscle group for a given duration.
user must select muscle group and bar graph should be updated with the exercises for the selected muscle group.

## UI component
User can change the muscle groups and bar graph must be updated accordingly.