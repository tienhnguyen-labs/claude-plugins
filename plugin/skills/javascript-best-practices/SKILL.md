---
name: javascript-best-practices
description: Use when writing, reviewing or refactoring JavaScript
---

# JavaScript Best Practices

- [Two-word names](#two-word-names)
- [Existing code](#existing-code)
- [File order](#file-order)
- [Function order](#function-order)

## Two-word names

Give every name you choose exactly two whole words in camelCase, constants and parameters too. Classes use PascalCase. Name data with a noun phrase and start function names with a verb.

```js
// Good
const retryLimit = 3
function formatPrice(orderTotal) {}

// Bad
const RETRIES = 3
function price(o) {}
```

## Existing code

Keep names that already exist or that an API sets, because stored data and callers may depend on them. Leave existing functions where they are, and place only new ones by the rules below.

```js
// Good
const phoneNumber = savedUser.phone

// Bad: stored users only have `phone`
const phoneNumber = savedUser.phoneNumber
```

## File order

Order a file as imports, top-level variables, top-level code, then functions. Write named functions as `function` declarations, because a `const` arrow function can't be called above its own line.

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

Write functions in the order their names first appear from the top of the file. A function with two or more callers is shared. Put shared functions, and any function only they use, last in that same order.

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
