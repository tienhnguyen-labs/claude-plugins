---
name: javascript-best-practices
description: Use when a task has JavaScript
---

# JavaScript Best Practices

- [Two-word names](#two-word-names)
- [File order](#file-order)
- [Function order](#function-order)

## Two-word names

Exactly two unabbreviated words per identifier: noun phrases for values, imperative verbs for functions.

```js
// Good
const retryLimit = 3
function formatPrice(orderTotal) {}

// Bad
const RETRIES = 3
function price(o) {}
```

## File order

Imports, module bindings, side effects, then hoisted functions.

```js
// Good
import { readFile } from 'node:fs/promises'

const inputPath = 'orders.json'

startExport()

async function startExport() {}

// Bad: a function above the variables
import { readFile } from 'node:fs/promises'

const startExport = async () => {}
const inputPath = 'orders.json'

startExport()
```

## Function order

Breadth-first by first mention. Functions with multiple callers, and those only they call, go last. Never move existing functions.

```js
// Good
function startExport() {
  loadOrders()
  writeReport()
}
function loadOrders() { showStatus('loading') }
function writeReport() { showStatus('writing') }
function showStatus(statusText) { formatStatus(statusText) }
function formatStatus(statusText) {}

// Bad
function formatStatus(statusText) {}
function showStatus(statusText) { formatStatus(statusText) }
function writeReport() { showStatus('writing') }
function loadOrders() { showStatus('loading') }
function startExport() {
  loadOrders()
  writeReport()
}
```
