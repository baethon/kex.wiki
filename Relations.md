## Before we start

The relations plugin is heavily inspired by [Laravel Eloquent](https://laravel.com/docs/7.x/eloquent-relationships#introduction). Kex borrows the naming conventions, database schema, and event argument names from Eloquent. If some concepts in this wiki page are not clear enough it's possible that the Eloquent docs will clear them up to you.

## TOC

- [Declaring relations](#declaring-relations)
- [Querying relations](#querying-relations)
- [Nested relations](#nested-relations)
- [Modifying the include query](#modifying-the-include-query)
- [Supported relations](#supported-relations)
  - [HasOne](#hasone)
  - [HasMany](#hasmany)
  - [BelongsTo](#belongsto)
  - [BelongsToMany](#belongstomany)

## Declaring relations

```js
const { 
  HasMany, 
  HasOne, 
  BelongsTo, 
  BelongsToMany 
} = require('@baethon/kex')

const User = kex.createModel('User', {
  relations: {
    messages: new HasMany('Message'),
    settings: new HasOne('Setting'),
    team: new BelongsTo('Team'),
    tags: new BelongsToMany('Tag')
  }
})
```

## Querying relations

The relations plugin allows fetching the related records with the main query.

```js
const usersList = await User.query()
  .include('team')

/**
[
  {
    id: 1,
    team: {
      id: 2,
      name: 'The Team'
    }
  }
]
*/
``` 

When using `include()`, kex will generate `N+1` queries (where `N` is the number of included relations).

### Fetching related items for a single row

Each relation will have in Model a query builder factory method. It creates a query builder, which allows fetching the related data.

```js
const team = await User.team(userId)
const tags = await User.tags(userId)
```

## Nested relations

You can `include()` the relations of relation.

```js
const usersList = await User.query()
  .include('team.organization')

/**
[
  {
    id: 1,
    team: {
      id: 2,
      name: 'The Team',
      organization: { id: 1, name: 'ACME' }
    }
  }
]
*/
```

## Modifying the include query

In general, the `include()` method will fetch all of the related records. When the related model has some global scopes, they will be applied.

It's possible to alter the query for the related model during the query:

```js
const usersList = await User.query()
  .include({
    messages: qb => {
      // qb is instanceof Message model
      qb.recent() // <-- use the recent() scope method
    }
  })
```

## Supported relations

### `HasOne`

One-to-one relation where the base model is the "parent" for the related model.

```js
const { HasOne } = require('@baethon/kex')

const User = kex.createModel('User', {
  relations: {
    settings: new HasOne('Setting', /** options */)
  }
})
```

**Example table schema:**

```
+-----------------+           +----------------------+
| users           |           | settings             |
+-----------------+           +----------------------+
| id (localKey)   | <---      | id                   |
|                 |     \---- | user_id (foreignKey) |
+-----------------+           +----------------------+
```

The `HasOne` relation supports the following options:

- `foreignKey` (_optional_; `String`)
- `localKey` (_optional_; `String`; default: `id`)

### `HasMany`

One-to-many relation where the base model is the "parent" for the related models.

```js
const { HasMany } = require('@baethon/kex')

const User = kex.createModel('User', {
  relations: {
    messages: new HasMany('Message', /** options */)
  }
})
```

**Example table schema:**

```
+---------------+           +----------------------+
|     users     |           |       messages       |
+---------------+           +----------------------+
| id (localKey) | <---      | id                   |
|               |     \---- | user_id (foreignKey) |
+---------------+           +----------------------+
```

The `HasMany` relation supports the following options:

- `foreignKey` (_optional_; `String`)
- `localKey` (_optional_; `String`; default: `id`)

### `BelongsTo`

One-to-one relation where the base model is a "child" of the related model.

```js
const { BelongsTo } = require('@baethon/kex')

const User = kex.createModel('User', {
  relations: {
    settings: new BelongsTo('Organization', /** options */)
  }
})
```

**Example table schema:**

```
+---------------+           +------------------------------+
| organization  |           |            users             |
+---------------+           +------------------------------+
| id (otherKey) | <---      | id                           |
|               |     \---- | organization_id (foreignKey) |
+---------------+           +------------------------------+
```

The `BelongsTo` relation supports the following options:

- `otherKey` (_optional_; `String`; default: `id`)
- `foreignKey` (_optional_; `String`)

### `BelongsToMany`

Many-to-many relation which requires a pivot table to associate the models.

```js
const { BelongsToMany } = require('@baethon/kex')

const User = kex.createModel('User', {
  relations: {
    tags: new BelongsToMany('Tag', /** options **/)
  }
})
```

**Example table schema:**

```
+-----------------+      +---------------------------+      +----------------+
|      tags       |      |     tag_user (table)      |      |     users      |
+-----------------+      +---------------------------+      +----------------+
| id (relatedKey) | <-   | user_id (foreignPivotKey) | ---> | id (parentKey) |
|                 |   \- | tag_id (relatedPivotKey)  |      |                |
+-----------------+      +---------------------------+      +----------------+
```

The `BelongsToMany` relation supports the following options:

- `table` (_optional_; `String`) the name of the pivot table; by default it's a snake_case version of models table names (in singular form) joined in alphabetical order
- `foreignPivotKey` (_optional_; `String`)
- `relatedPivotKey` (_optional_; `String`)
- `parentKey` (_optional_; `String`)
- `relatedKey` (_optional_; `String`)