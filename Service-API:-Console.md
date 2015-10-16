`build-tools` allows other packages to use its tabbed console pane to display their own ... stuff.

```coffee
consumeConsole: (@console) ->
```

```json
"build-tools.console": {
  "versions": {
    "^1.0.0": "consumeConsole"
  }
}
```

* `console.getCustomTab: (name)` returns the tab with the given `name` or creates and returns a new one.
* `console.onFocusTab: (callback)` subscribes to focus events.
  * `callback: (tab)`
    * `tab`: Focused tab.
* `console.onCreateTab: (callback)` subscribes to create events.
  * `callback: (tab)`
    * `tab`: Created tab.
* `console.onRemoveTab: (callback)` subscribes to remove events.
  * `callback: (tab)`
    * `tab`: Removed tab.
* `tab.clear`: Clear content of tab view.
* `tab.setIcon: (i)`: Set tab icon. Generated CSS class will be "icon-#{i}". See [Octicons](https://octicons.github.com/) for possible icon names.
* `tab.setHeader: (text)`: Set header text.
* `tab.unlock`/`tab.lock`: Can be used to lock `tab.printLine`. You don't really need this, `build-tools` does.
* `tab.printLine: (line)`: Append line to tab view and return the new line. Must be a jQuery, DOM Node or HTML string.
* `tab.finishConsole`: Make `filelink`s in your tab view clickable.

```html
<span class="filelink" name="filename-or-something-else" row="10" col="1">This is a link</span>
```

The above `<span>` can be made clickable with `tab.finishConsole`. By default it will call `atom.workspace.open` with `name`, `row` and `col` but you can override this by setting your own opener with `tab.setOpener`.

* `tab.setOpener: (callback)`: Set opener callback.
  * `callback: (element)`: Callback function. If this function returns null then `atom.workspace.open` will be called as a fallback.
    * `element`: DOM Node of clicked file link.
* `tab.close`: Close this tab.
* `tab.onClose: (callback)`: Subscribe to close event.
* `tab.focus`: Focus tab.
* `tab.hasFocus`: Is tab in focus ?