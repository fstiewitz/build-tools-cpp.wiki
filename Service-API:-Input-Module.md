The Input module is a module that packages can consume to execute their own commands.

```coffee
consumeInputModule: ({Input, ModifierModules, ProfileModules, ProviderModules, OutputModules}) ->
```

```json
"build-tools.input": {
  "versions": {
    "^1.0.0": "consumeInputModule"
  }
}
```

### Input
* `Input.key: (id)` executes the id-th command (callback function of `build-tools:first/second/third-command`).
* `Input.keyAsk: (id)` executes the id-th command but allow user to change command string before (callback function of `build-tools:first/second/third-command-ask`).
* `Input.selection` opens the command list (callback function of `build-tools:commands`)
* `Input.inputCommand: (command)` returns a `Queue` object for the given command.
* `Input.inputQueue: (commands)` returns a `Queue` object for the given commands.
* `Input.cancel`: Cancel all commands executed by `build-tools`.

#### Usage

```coffee
command = {
  name: "Test Command"
  project: atom.project.getPaths()[0]
  command: "echo Hello World"
  stdout:
    highlighting: 'nh'
  stderr:
    highlighting: 'ha'
  output:
    console:
      close_success: false
      queue_in_buffer: true
}

queue = Input.inputCommand(command)
queue_promise = queue.run()
queue_promise.catch (error) ->
  console.log "Error while running queue modifiers: #{error.message}"
queue_promise.then (worker) ->
  worker.onFinishedQueue (code) ->
    switch code
      when 0
        console.log 'onFinishedQueue: Commands finished successfully'
      when -1
        console.log 'onFinishedQueue: Could not execute command'
      when -2
        console.log 'onFinishedQueue: Commands cancelled by user'
      else
        console.log 'onFinishedQueue: Command returned error'
  worker.onFinishedCommand (code) ->
    if code is 0
      console.log 'onFinishedCommand: Command finished successfully'
    else
      console.log 'onFinishedCommand: Command returned error'
  worker.onError (error) ->
    console.log 'onError: Could not execute command: ' + error
  worker_promise = worker.run()
  setTimeout (-> worker.stop()), 1000 # Abort after 1 second
  worker_promise.catch (error) ->
    console.log 'Caught Promise: Could not execute command: ' + error.message
  worker_promise.then ->
    console.log 'Resolved Promise: Commands finished'
```

### Modules

* `Module.addModule: (key, module)` adds a module. `ProfileModules` has `addProfile`.
* `Module.removeModule: (key)` removes a module. `ProfileModules` has `removeProfile`.
* `Module.reset` removes all non-core modules.
* `Module.activate: (key)` activates a module (not in `ProfileModules`).
* `Module.deactivate: (key)` deactivates a module (not in `ProfileModules`).
