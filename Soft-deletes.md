In addition to actually removing records from your database, Kex can also "soft delete" models. When models are soft deleted, they are not actually removed from your database. Instead, a `deleted_at` attribute is set on the model and inserted into the database. If a model has a non-null `deleted_at` value, the model has been soft deleted.

## Enabling soft-deletes

```js
const User = kex.createModel('User', {
  softDeletes: true
})
```

## Usage

### Soft-deleting a record

```js
await User.query()
  .where('id', 1)
  .delete()
```

### Force-remove a record

```js
await User.query()
  .where('id', 1)
  .delete({ trash: false })
```

### Fetching records

The soft-deletes plugin sets a `soft-deletes` global scope. This means, that all queries will exclude the soft-deleted records.

**Fetch all records (including soft-deleted):**

```js
const usersList = await User.withTrashed()
```

**Fetch only soft-deleted recrods:**

```js
const deletedUsers = await User.onlyTrashed()
```

### Restoring the record

To "undelete" the record use the `restore()` method:

```js
await User.withTrashed()
  .where('id', 1)
  .restore()
```

## Configuration

You may change the name of the deleted column by passing an object with options:

- `columnName` (_optional_; `String`; default: `deleted_at`)