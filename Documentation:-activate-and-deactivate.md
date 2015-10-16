Modules should provide a `activate` and `deactivate` function.

```coffee
activate: (command, project, input) ->
deactivate: ->
```

* `activate` is called when the module is needed for the first time with the constructors for [Commands](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-Commands), [Projects](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-Projects) and a reference to the [Input module](https://github.com/deprint/build-tools-cpp/wiki/Service-API:-Input-Module).

* `deactivate` is called when the providing package or `build-tools` is deactivated.

These functions should be used to defer initialization and save performance.