Provider modules, as the name suggests, provide commands that the user can execute.

```coffee
module.exports =

  name: 'Name of the provider'
  singular: 'Command type'

  activate: (command, project, input) ->

  deactivate: ->

  model:
    class ProviderModel
      constructor: ([@projectPath, @filePath], @config, @_save = null) ->

      save: ->
        @_save()

      destroy: ->

      getCommandByIndex: (id) ->

      getCommandCount: ->

      getCommandNames: ->

  view:
```

```coffee
provideProviderModule: ->
  key: 'my-provider'
  mod: require './provider'

# or

consumeInputModule: ({ProviderModules}) ->
  ProviderModules.addModule 'my-provider', require './provider'
```

```json
"build-tools.provider": {
  "versions": {
    "1.0.0": "provideProviderModule"
  }
}
```

`view` is explained [here](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-Views).

`activate` and `deactivate` are explained [here](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-activate-and-deactivate).

* `projectPath`: All provided commands should have this as `project`.
* `filePath`: Path of configuration file. All provided commands should have this as `source`.
* `config`: Provider settings which are stored in `.build-tools.cson`.
* `_save`: Function for saving the contents of `.build-tools.cson`. Only provided if `model` is connected to a `view`.

* `save`: This function should save all settings (it should also call `@_save` to save local settings).
* `destroy`: Clean-up
* `getCommandByIndex`: Return the `Command` at index `id` or return a `Promise` that resolves into the `Command` at index `id`. If the command is not available return `undefined` or reject the promise.
* `getCommandCount`: Return the number of possible commands or a `Promise` that resolves into the number of possible commands and rejects with an `Error` as to why the function failed.
* `getCommandNames`: Return an array of command names (their `name` properties) or a `Promise` that resolves into an array of command names and rejects with an `Error` as to why the function failed.
