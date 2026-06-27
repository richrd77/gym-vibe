# indexedDB

follow all the database best practises like Data Integrity and Consistency, Normalization, best Performance, Evolutionary Flexibility (database may change in the future), Maintainability and Standard Conventions

## Primary Keys

Use integers for simplification.

---

## Migrations

Use migration scripts.

Never modify existing migration files.

Pattern:

001_initial_schema.sql

002_add_muscle_group_table.sql

003_add_workout_table.sql

---

## Repository Rules

Repositories:

- CRUD only

Business logic belongs in services.

---

## Schema

MuscleGroups:

- Chest (Upper Chest, Middle Chest, Lower Chest)
- Shoulders (Front delt, side delt, rear delt)
- Triceps (long head, short head)
- Biceps (inner bicep, outer bicep)
- Abs (upper abs, middle abs, lower abs)
- Fore arms
- Back (Traps, Lats, Rhomboid major, Rhomboid minor, lower back)
- Legs (hamstrings, quads, Calves)
- Cardio

// Example Object

Use Auto generated UUID for all the id field

```json
[
  {
    "id": "chest",
    "name": "Chest",
    "muscles": [
      { "id": "upper_pec", "name": "Upper Chest Pec" },
      { "id": "mid_pec", "name": "Middle Chest Pec" }
    ]
  }
]
```

Exercises:

// Example Object

Use Auto generated UUID for all the id field

```json
[
  {
    "id": "bench_press",
    "name": "Barbell Bench Press",
    "targetMuscleIds": ["upper_pec", "mid_pec", "front_delt"] // Array for multi-muscle targeting
  },
  {
    "id": "inclined_bench_press",
    "name": "Incliend Barbell Bench Press",
    "targetMuscleIds": ["upper_pec", "mid_pec", "front_delt"] // Array for multi-muscle targeting
  }
]
```

Workout Logs
Use Auto generated UUID for all the id field
// Example Object
```json
[{
  "id": "log_1029384756", 
  "date": "2026-06-25",       // YYYY-MM-DD format for easy sorting/filtering
  "exerciseId": "bench_press",
  "weightKg": 80,
  "reps": 8
}]

```