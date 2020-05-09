## `find()`

Fetch the record using the `primaryKey`.

```js
const jon = await User.find(1)
```

## `findOrFail()`

Similar to `fetch()` with one difference - when record is not found a `ModelNotFound` error will be thrown.

```js
const jon = await User.findOrFail(1)
```

## `firstOrFail()`

Return the first matching result. If none found, throw `ModelNotFound` error.

```js
const jon = await User.where({ active: true, name: 'Jon' })
  .firstOrFail()
```