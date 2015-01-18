This plugin provides functions to query the store. It is part of the core `idaten` package (for now). For the below documentation:

* a **predicate** is a `Function` which accepts an `Object` and returns a `Boolean`
* a **transformer** is a `Function` which accepts an `Object` and returns an `Object`

The examples below refer to a fictional store which contains patient data.

---

`.filter(predicate) => Query`

Filters the query for elements in the sequence for which the `predicate` returns `true`.

```js
let patientsWithPrescriptions = store.query.filter(p => p.prescriptions.length !== 0);
```