## Kex configuration

```js
const { Kex } = require('@baethon/kex')

const kex = new Kex({ /** options */ })
```

**Supported options:**

- `knex` (_required when missing_ `knexClientResolver`) instance of the Knex
- `plugins` (_optional_; `Array`) list of plugins
- `knexClientResolver` (_optional_; `Function`) custom resolver function for knex client
- `modelDefaults` (_optional_; `Object`) subset of model options, used when creating a new model; can be overwritten when using `createModel()`
  - `softDeletes` (`Boolean|Object`) should the model use soft deletes?
  - `scopes` (`Object`) model scopes
  - `globalScopes` (`Object`) model global scopes
  - `timestamps` (`Boolean`) should the model use timestamps?
 
## Model configuration

```js
const User = kex.createModel('User', { /** options */ })
```

When creating a new model, Kex will merge the `modelDefaults` with passed options and use the results to set up the model.

**Supported options:**

- `tableName` (_optional_; `String`) the name of the table; by default it's pluralized name of the model
- `primaryKey` (_optional_; `String`; default: `id`) the name of the primary key
- `softDeletes` (_optional_; `Boolean|Object`; default: `false`) should the model use soft-deletes?
- `relations` (_optional_; `Object`) list of model relations
- `scopes` (_optional_; `Object`) list of model scopes
- `globalScopes` (_optional_; `Object`) list of model global scopes
- `timestamps` (_optional_; `Boolean|Object`; default: `false`) should the model use timestamps?

## Soft-deletes configuration

To enable soft-deletes you can pass a simple `Boolean` value. The plugin accepts also an object with the following options:

- `columnName` (_optional_; `String`; default: `deleted_at`) the column used to mark record as deleted

## Timestamps configuration

To enable timestamps you can pass a simple `Boolean` value. The plugin accepts also an object with the following options:

- `createdAtColumn` (_optional_; `String`; default: `created_at`) the column name used when creating new record
- `updatedAtColumn` (_optional_; `String`; deault: `updated_at`) the column name used when updating new record