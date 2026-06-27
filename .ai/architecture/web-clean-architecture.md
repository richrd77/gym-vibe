# PWA Clean Architecture

## About
this is a workout tracker app (offline first app), user inputs the workout activity for a given day, also shows muscle groups that are targetted this week.
User also should see a report of the least targeted muscles or excercise user did not do.
User inputs Muscle groups, muscles, exercise as a one time activity

## Architecture

Application consists of:

1. Angular UI PWA (latest stable version compatible with the installed nodejs version)
2. stores data into indexedDB (Encrypted)

Communication flow:

Angular
→ Component (presentation logic only)
→ Services (business/functional logic)
→ Repositories (communicates with IndexedDB)

NEVER:
Service → IndexedDB
Component → IndexedDB

---

## Angular Responsibilities

Responsibilities:

- UI
- Routing
- User interactions
- View Models
- State management

Must Not:

- Do not overload the components/classes/services, follow SOLID principles

---

## Data Access

All persistence must use repositories.

Data backup/Restore:
Provide Option to export and import json data and store directly in indexedDB

MUST: Data must be encrypted before writing to DB
---

## Dependency Rule

Angular Components
depends on Services

Services
depend on Repositories

Repositories
depend on Database