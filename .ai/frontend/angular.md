# Angular Renderer Standards

## Development env
use:
ng serve for frontend

## Angular Version

Angular 20+

Standalone Components only.

---

## Change Detection

Use:

ChangeDetectionStrategy.OnPush

for all components.

---

## State Management

Preferred:

Signals

Use RxJS only for:

- Event subscriptions

---

## Folder Structure

front-end/src/app

features/
shared/
core/
layouts/
models/

---

## UI

Use:

@if

@for

Signal-based state

Avoid:

*ngIf

*ngFor

---

## Styling

SCSS only.

Follow BEM.

Avoid inline styles.

---

## Accessibility

Support:

- Keyboard navigation
- Screen readers
- Focus management

## Some UI best practises.
- All API/DB calls should have a centralised error handeling and should be shared across all modules/features.
- the front end should show generic message if there was an error in the backend and should be shared across all modules/features.
- Put all the business logic in the dedicated services, keep only presentation logic in the component.