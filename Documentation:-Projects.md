The `ProjectConfig` class is available to provider, modifier and output modules and can be used to read/edit `.build-tools.cson` files.

* `constructor: (projectPath, filePath)`: Constructor
  * `projectPath`: Project folder
  * `filePath`: Path of configuration file
* `destroy`: Destructor
* `getCommandById: (pid, id)` returns a promise that resolves to the id-th command from the pid-th provider.
* `getCommandByIndex: (id)` returns a promise that resolves to the id-th command.
* `getCommandNameObjects` returns an array of command name objects.

```coffee
[
  {
    name: 'Command Name'
    singular: 'Singular field from provider'
    origin: 'provider-key'
    pid: 0 #Provider ID
    id: 0 #Command ID
  }
]
```

* `addProvider: (key)` adds a provider and saves the config file.
* `removeProvider: (index)` removes the index-th provider and saves the config file.
* `moveProviderUp: (index)` moves index-th provider up and saves the config file.
* `moveProviderDown: (index)` moves index-th provider down and saves the config file.

* `providers` is an array of providers.

```coffee
[
  {
    key: 'provider-key'
    config: {} # Provider settings
    model: # Provider's model property
    interface: # Instance of model property
  }
]
```