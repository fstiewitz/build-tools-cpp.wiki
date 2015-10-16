Modules should provide a `activate` and `deactivate` function.

```coffee
activate: (command, project, input) ->
deactivate: ->
```

* `activate` is called when the module is needed for the first time with the constructors for [Commands](Documentation:-Commands), [Projects]() and a reference to the [Input module]().

* `deactivate` is called when the providing package or `build-tools` is deactivated.

These functions should be used to defer initialization and save performance.