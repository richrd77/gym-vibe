# Electron Security Standards
Follow all the progressive web application security standards, including indexedDB
---

## Database

Never expose data.

---

## CSP

Enable Content Security Policy.

Disallow:

unsafe-inline

unsafe-eval

---

## Secrets

DONOT Store secrets 

Never:

Store secrets in SQLite.

Store secrets in localStorage.

Store secrets in source code.

---

## Updates

Only use signed updates.

Verify update sources.