A __Command__ is an object/class which contains all parameters necessary to execute a command the way you want. The class constructor for this object is passed to `activate` functions of provider, modifier and output modules.

```coffee
class Command
  project: ''
  source: ''
  name: ''
  command: ''
  wd ?: '.'
  env ?: {}
  modifier ?: {}
  stdout ?: {highlighting: 'nh'}
  stderr ?: {highlighting: 'nh'}
  output ?: {}
  version ?: 1
```

* `project`: The project folder. In most cases this is the directory name of the configuration file. This property can not be changed by the user.
* `source`: Path of the configuration file. This property can not be changed by the user.
* `name`: Name of command. Will be displayed in the command list.
* `command`: Command to execute.
* `wd`: Working directory (absolute or relative to `project`).
* `env`: Environment variables (KEY=VALUE pairs).
* `modifier`/`output`: These objects store the settings for modifier and output modules.

The following example enables the `Save All` and `Shell` modules:

```coffee
modifier:
  save_all: {} #The save_all module has no settings
  shell: #This one has
    command: 'bash -c'
```

* `stdout`/`stderr`: Settings for highlighting each output stream.

Example 1: No highlighting

```coffee
stdout:
  highlighting: 'nh'
```

Example 2: Highlight all

```coffee
stdout:
  highlighting: 'ha'
```

Example 3: Highlight all lines that contain `error` or `warning`

```coffee
stdout:
  highlighting: 'ht'
```

Example 4: Highlighting profile

```coffee
stdout:
  highlighting: 'hc'
  profile: 'gcc_clang'
```

Example 5: pty.js

```coffee
stdout:
  pty: true
  pty_rows: 25
  pty_cols: 80
  highlighting: 'nh'
```

Example 6: Custom regular expression

```coffee
stdout:
  highlighing: 'hr'
  regex: '(?<file> .+):(?<row> [\d]+):(?<message> .+)'
  defaults: "type: 'warning'"
```

`regex` is a XRegExp string.
`defaults` is a CSON string which contains all properties that can't be read from the input line.

The possible capture group names are:

* `file`: File path (absolute / relative to working directory)
* `row`: Row number
* `col`: Column number
* `type`: Type of message (`error`, `warning`, `note`)
* `message`: Error message

For simple error highlighting you need at least `file`, `row` and `type`.

For linting you need `file`, `row`, `type` and `message`.

Commands in post-split command modifiers and output modules have a few additional properties:

* `original` contains the original `command`
* `command` contains the program to execute
* `args` contains an array of command arguments
* `env` is merged with Atom's environment variables
