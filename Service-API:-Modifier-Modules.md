Modifier modules can modify the parameters of a command/command queue before it is executed.

```coffee
module.exports =
  name: 'Name of modifier'
  description: 'Description of modifier'
  private: false

  activate: (command, project, input) ->

  deactivate: ->

  edit:

  info:

  preSplit: (command) ->
  postSplit: (command) ->
  in: (queue) ->
```

```coffee
provideModifierModule: ->
  key: 'my-modifier'
  mod: require './modifier'

# or

consumeInputModule: ({ModifierModules}) ->
  ModifierModules.addModule 'my-modifier', require './modifier'
```

A __private__ module will not be displayed in the user interface and does not need `name`, `description`, `edit` and `info`.

`edit` and `info` are explained [here]().

`activate` and `deactivate` are explained [here]().

Queue modifiers have one entry point called `in` where `queue.queue` contains an array of commands to execute.

Command modifiers have two entry points called `preSplit` and `postSplit`. Before a command can be executed its command string has to be split up into the command itself and its arguments. Both functions get the command object as a function argument. See [here]() for details.

__Although nothing stops you from providing all three entry points, it is recommended to provide only one entry point per module.__

All three entry points should return `undefined` on success and a string on error or a `Promise` that resolves or rejects with an `Error` object.
