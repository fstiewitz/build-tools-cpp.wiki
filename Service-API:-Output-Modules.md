Output modules get the output of command(s).

```coffee
module.exports =
  name: 'Name of output module'
  description: 'Description of output module'
  private: false

  activate: (command, project, input) ->

  deactivate: ->

  edit:

  info:

  output:
    class MyOutput
      newQueue: (queue) ->
      newCommand: (command) ->

      setInput: (@input) ->
      onWrite: (text) ->

      stdout_new: ->
      stdout_raw: (input) ->
      stdout_in: ({input, files}) ->
      stdout_setType: (type) ->
      stdout_print: ({input, files}) ->
      stdout_replacePrevious: (lines) ->
      stdout_linter: (message) ->

      stderr_new: ->
      stderr_raw: (input) ->
      stderr_in: ({input, files}) ->
      stderr_setType: (type) ->
      stderr_print: ({input, files}) ->
      stderr_replacePrevious: (lines) ->
      stderr_linter: (message) ->

      error: (message) ->
      exitCommand: (code) ->
      exitQueue: (code) ->
```

```coffee
provideOutputModule: ->
  key: 'my-output'
  mod: require './output'

# or

consumeInputModule: ({OutputModules}) ->
  OutputModules.addModule 'my-output', require './output'
```

```json
"build-tools.output": {
  "versions": {
    "1.0.0": "provideOutputModule"
  }
}
```

A __private__ module will not be displayed in the user interface and does not need `name`, `description`, `edit` and `info`.

`edit` and `info` are explained [here](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-Views).

`activate` and `deactivate` are explained [here](https://github.com/deprint/build-tools-cpp/wiki/Documentation:-activate-and-deactivate).

* `newQueue` is called with the queue object as an argument (meaning that `queue.queue` is the command array).
* `newCommand` is called with the command object as an argument.
* `setInput` is called with the input stream of the command (from `child_process` or `pty.js`). Use `@input.write` to write to stdin.
* `onWrite` is called every time something writes to stdin with the data that was sent to stdin.
* `new` is called when build-tools has finished buffering a line and starts the next one.
* `raw` is called whenever build-tools receives data from one of the output streams.
* `in`: Called once for each line. `input` is the line and `files` is an array of file objects (see [Profiles](https://github.com/deprint/build-tools-cpp/wiki/Service-API:-Profile-Modules) for details).

Call order: `new` -> one or multiple `raw` -> `in`

* `setType`: Should change the type of the last line printed with `in` to `type`.
* `print`: Re-print the last line. Same arguments as `in`.
* `replacePrevious`: Receives an array of `print`'s arguments and should re-print the lines __before__ the last line.
* `linter`: Receives a linter message.
* `error`: Executed if command could not be executed.
* `exitCommand`: Receives the exit code of the command.
* `exitQueue` receives one of the following values when a queue has stopped:
  * 0: Queue has executed successfully.
  * \>0: Queue has stopped because last command returned this exit code.
  * -1: Queue has stopped because last command could not be executed.
  * -2: Queue has stopped because another package or the user stopped it.
