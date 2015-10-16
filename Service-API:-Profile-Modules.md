# Service API: Profiles

A profile is a class that is used by `build-tools` to highlight the output of a program both in-line and in the console view.

## Enable the service

```json
"providedServices": {
  "build-tools.profile": {
    "versions": {
      "1.0.0": "provideProfile"
    }
  }
}
```

## Provide the profile

```coffee
provideProfile: ->
  key: 'test' # Unique key for internal use
  profile: require './profile' # Profile class
```

## Profile class

You should take a look at the [core profiles](https://github.com/deprint/build-tools-cpp/tree/master/lib/profiles) if you want to develop your own profile class.

```coffee
class Modelsim
  @profile_name: 'Modelsim'

  scopes: ['source.vhdl' , 'source.verilog']

  default_extensions: ['vhd', 'vhdl', 'vho', 'v', 'sv', 'vh']

  regex_string: '
  (?<type> Error|Warning):[ ](?<file> [\\S]+\\.(?extensions))\\((?<row> [\\d]+)\\):[ ](?<message> .+)$
  '

  file_string: '
  (?<file> [\\S]+\\.(?extensions))(\\((?<row> [\\d]+)\\))?
  '

  constructor: (@output) ->
    @extensions = @output.createExtensionString @scopes, @default_extensions
    @regex = @output.createRegex @regex_string, @extensions
    @regex_file = @output.createRegex @file_string, @extensions

  files: (line) ->
    start = 0
    out = []
    while (m = @regex_file.xexec line.substr(start))?
      start += m.index
      m.start = start
      m.end = start + m.file.length + (if m.row? then m.row.length + 1 else -1)
      m.row = '0' if not m.row?
      m.col = '0'
      start = m.end + 1
      out.push m
    out

  in: (line) ->
    if (m = @regex.xexec line)?
      m.type = m.type.toLowerCase()
      @output.print m
      @output.lint m
```

* `@profile_name`: Nice name which is displayed in the settings view.
* `scopes`: Array of scope selectors. The scope selectors will be translated into file extensions which will then be used to find file coordinates.
* `default_extensions`: Array of file extensions should the scope selectors in `scopes` not exist (i.e. because the necessary language package has not been installed)
* `files`: `(line)`: _Required_ This function is called once per line and should return an array of file objects.

```coffee
{
  start: #Begin of file coordinates in line (integer)
  end: #End of file coordinates in line (integer)
  file: #File path (string)
  row: #Row number (string)
  col: #Column number (string)
}
```

* `in`: `line`: _Required_ This function is called once per line and is responsible for printing and linting errors and warnings by using the functions in `@output`.

* `clear`: _Optional_ This function (if provided) is called once per executed command. You should implement this function if your compiler has more complex error messages, i.e. because they span multiple lines.

* `@output.absolutePath`: `relpath`: Helper function which returns the absolute path to a given relative path (relative to the command's working directory) or `undefined` if the file does not exist. Unused in most cases.

* `@output.createMessage`: `message`: Helper function which creates a linter-compatible object from a build-tools-compatible object. Unused in most cases.
Input:

```coffee
{
  type: #Type of message ('error' or 'warning')
  message: #Error message
  file: #File path
  row: #Row number(string)
  col: #Column number(string). Highlights whole line if omitted.
}
```

Output: see [Linter API](https://github.com/atom-community/linter/wiki/Linter-API)

* `@output.print`: `match`: Helper function which re-prints the current line in a new color based on the given input object. If this function is not called in `in` then the line will stay uncolored.

```coffee
{
  input: #Whole line
  type: #Message type that determines the color of the line ('error' or 'warning')
  highlighting: #Overrides type if exists
}
```

* `@output.replacePrevious`: `[matches]`: Same as `@output.print` but takes an array of objects and replaces the lines **before** the current line.

* `@output.pushLinterMessage`: `message`: Helper function which sends a linter object to Linter. Always use `@output.lint` because `pushLinterMessage` does not perform a validity check!

* `@output.createExtensionString`: `[scopes], [defaults]`: Helper function which takes an array of scope selectors and an array of file extensions to generate the extension string used in regular expressions. See the example profile's constructor.

* `@output.createRegex`: `regex_string, extensions`: Helper function which takes a xregexp string and an extension string to return a `XRegExp` object with `xni` flags. `(?extensions)` in the xregexp string will be replaced with the extension string.

* `@output.lint`: `match`: Helper function which takes a match, performs a validity check, converts it and then sends it to Linter. At least `file`, `row`, `type` and `message` have to exist. If `col` is `undefined` the whole line will be highlighted. Can include a `trace` object (see [Linter API](https://github.com/atom-community/linter/wiki/Linter-API)) for details.

## Regular expressions
`build-tools` profiles uses [XRegExp](http://xregexp.com/) to parse lines but you are free to use whatever you like as long as the result is the same. The advantage of `XRegExp` is that it allows named capture groups, which means that `XRegExp`'s `xexec` function returns an object that already has most of the properties for `@output.print`, `@output.lint` and `files`. You only have to add properties that can not be read from the given input (e.g. you have to provide `type` manually if the program's output never mentions the message type).