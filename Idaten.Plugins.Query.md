This plugin provides functions to query the store. It is part of the core `idaten` package (for now). For the below documentation:

* a **predicate** is a `Function` which accepts an `Object` and returns a `Boolean`
* a **transformer** is a `Function` which accepts an `Object` and returns an `Object`
* **n** refers to an integer value, generally positive non-zero

The examples below refer to a fictional store which contains patient data.

---

`.filter(predicate) => Query`

Filters the query for elements in the sequence for which the `predicate` returns `true`.

```js
let patientsWithPrescriptions = store.query.filter(p => p.prescriptions.length !== 0);
```

---

`.map(transformer) => Query`

Transforms all elements in the sequence.

```js
let justNameAndPrescriptions = store.query.map(p => [p.name, p.prescriptions]);
```

---

`.reduce(transformer, initialValue) => any`

Applies the `transformer` against the `initialValue` and each element in the sequence to reduce sequence to single value.

```js
let pwpCount = patientsWithPrescriptions.reduce((count, element) => count++, 0);
```

---

`take(n) => Query`

From the current position in the sequence, take up to `n` elements.

```js
let fivePatients = store.query.take(5);
```

---

`skip(n) => Query`

From the current position in the sequence, skip (ignore) up to `n` elements.

```js
let pageOfPatients = store.query.skip(page * pageSize).take(pageSize);
```
