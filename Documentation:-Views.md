All public modules should implement a user interface.

### `view` property of provider modules

```coffee
class ProviderView extends View
  @content: ->
    @div class: 'inset-panel', =>
      @div class: 'top panel-heading', =>
        @div =>
          @span id: 'provider-name', class: 'inline-block panel-text'
        @div class: 'config-buttons align', =>
          @div class: 'icon-triangle-up'
          @div class: 'icon-triangle-down'
          @div class: 'icon-x'
      @div class: 'panel-body padded'

  initialize: (@project) ->

  setCallbacks: (@hidePanes, @showPane) ->
    # Optional

  destroy: ->
    # Optional
```

`@project` is the model class of your provider.

The `panel-heading` __must__ have this layout. You can add additional items or buttons in the first div of `panel-heading`.

If you don't want to use `space-pen` then make sure that your class provides a DOM Node as `@element`.

`setCallbacks` provides two functions that can be used to display panes:
* `hidePanes` hides all panes and displays the provider list.
* `showPane: (pane)` shows the pane (can be a jQuery or a DOM Node).

### `edit` property of modifier and output modules

```coffee
class ModulePane extends View

  @content: ->
    @div class: 'panel-body padded'

  set: (command) ->
    if command?.output?.test?
    # or if command?.modifier?.test?
      # Fill your view with data from command
    else
      # Fill your view with default data

  get: (command) ->
    command.output.test ?= {}
    # or command.modifier.test ?= {}
    # Fill the command with data from view
    return null # or return a string if an error occurred
```

If your module does not have any settings (other than being enabled or disabled) then you __must__ at least provide a class with a `get` function to enable your own module in the command.

```coffee
class NoSettings
  get: (command) ->
    command.output.test ?= {}
    # or command.modifier.test ?= {}
    return null
```

### `info` property of modifier and output modules

```coffee
class ModuleInfoPane

  constructor: (command) ->
    @element = document.createElement 'div'
    @element.classList.add 'module'
    keys = document.createElement 'div'
    keys.innerHTML = '''
    <div class="text-padded">Setting:</div>
    '''
    values = document.createElement 'div'
    value = document.createElement 'div'
    value.classList.add 'text-padded'
    value.innerText = String(command.output.console.something)
    values.appendChild value
    @element.appendChild keys
    @element.appendChild values
```

You can use `space-pen` if you want but it's not recommended because these panes are very simple and static.

You do not have to provide `info` if your module does not have any settings.

### Best practices

Although I do not restrict you in how your package displays information, I recommend that you take a look at the core modules to produce a module that nicely integrates with the interface.
