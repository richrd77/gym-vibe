# Desktop Testing Standards

## Unit Testing

Framework:

Vitest

Coverage:

80% minimum

---

## Angular Testing

Test:

- Components
- Services
- Guards

Avoid testing implementation details.

---

## Electron Testing

Mock:

- indexedDB


---

## Database Testing

Use isolated test databases.

Never use production databases.

---

## Naming Convention

Method_Scenario_ExpectedResult

Examples:

CreateCustomer_ValidRequest_ReturnsSuccess

SaveSettings_InvalidData_ReturnsError

---

## Test Structure

Arrange

Act

Assert