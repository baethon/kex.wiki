The plugin is a function that is called when a new model is created. It should be used to "extend" the model with the desired functionality.

Plugins are set when creating instance of `Kex`:

```js
const { Kex } = require('@baethon/kex')

const kex = new Kex({
  knex,
  plugins: [
    require('example-kex-plugin'),
  ]
})
```

## Example plugin

```js
module.exports = (Model) => {
  const { options } = Model

  if (!options.enableX) {
    return
  }

  Model.addScope('x', qb => {
    qb.where('has_x_factor', true)
  })
}
```

## Built-in plugins

Kex has some [built-in plugins](https://github.com/baethon/kex/tree/master/src/plugins), which are used to add new features. Feel free to explore them :)