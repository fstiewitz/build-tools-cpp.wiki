`build-tools` supports only a few of the major languages (C/C++, Java, etc.). If you want to add your own highlighting profile for a compiler/tool of your choice you should use this guide:

## lib/profiles/your-profile.coffee
This file contains your highlighting profile.

```coffee
Profile = require './profile'
XRegExp = require('xregexp').XRegExp

module.exports =
  class MyProfile extends Profile
    @profile_name: 'My Compiler'

    scopes: ['source.my-compiler']

    default_extensions: ['ext']

    regex_string: '
    (?<file> [\\S]+\\.(?extensions)): #File \n
    (?<row> [\\d]+)? #Row \n
    :\\s(?<type> error|warning): \n
    [\\s]* (?<message> [\\S\\s]+) #Type and Message \n
    '

    file_string: '
    (?<file> [\\S]+\\.(?extensions)): #File \n
    (?<row> [\\d]+)? #Row\n
    '

    constructor: (output) ->
      super(output)
      @regex = @createRegex @regex_string
      @regex_file = @createRegex @file_string

    files: (line) ->
      start = 0
      out = []
      while (m = XRegExp.exec line.substr(start), @regex_file)?
        start += m.index
        m.start = start
        m.end = start + m.file.length + (if m.row? then m.row.length else 0)
        m.row = '0' if not m.row?
        m.col = '0'
        start = m.end + 1
        out.push m
      out

    in: (line) ->
      if (m = XRegExp.exec line, @regex)? #Error message
        @output.print m
        @lint m
```

### @profile_name
Required: This is the name that will be shown in the command pane when selecting a profile.

### scopes
Required: This array contains scope selectors for file highlighting.

### default_extensions
Optional: Array of file extensions (without the dot) to use when scope selectors are not available. This is important if your profile depends on non-core language packages.

### constructor
Required: `build-tools` uses [XRegExp](http://xregexp.com/) to parse input. The `constructor` should be used to set up all regular expressions. Call `@createRegex` to create them.

### @createRegex
Helper function: This function creates a regular expression from a regex string. The string is compiled into a `XRegExp` object with `xni` flags ([explanation](http://xregexp.com/flags/)) and the `(?extensions)` macro will be replaced with a list of all file extensions of the given scope selector(s).

### files
Required: This function is called once per line and returns an array of detected file names. The returned file objects look like the following:

```coffee
file: 'some_file.ext' #File path
row: '0' #Row number
col: '0' #Column number
start: 0 #Start of file coordinates relative to beginning of line
end: 15 #End of file coordinates relative to beginning of line
```

### in
Required: This function is called once per line and uses `@lint` and `@output` to lint and highlight errors and warnings. If this function does not call `@output.print` the current line will be shown without highlighting.

### @lint
Helper function: This function takes a XRegExp match and sends it to the Linter package.
A XRegExp match should contain the following information:

```coffee
file: 'some_file.ext' #File path
row: '0' #Row number
col: '0' #Column number (set this to undefined, aka don't define it, if you want the match the whole line)
type: 'error' #Type of message
message: 'Some error message' #Error message
```

This function will also convert `row` and `col` to integer.

### @output.print
Helper function: Takes a XRegExp match and displays it in your console. It uses the argument's `type` field to determine the color of the message. An optional `highlighting` field overwrites `type`.

### @output.replacePrevious
Helper function: Takes an array of linter messages of length `n` and replaces the last `n` console lines with these new ones. Useful if the line that defines the `type` of the message comes after its stacktrace (see the package's `GCC/Clang` profile).

### @output.createMessage
Helper function: Takes a XRegExp match and returns a linter message. Use this to add stacktraces to Linter messages (see the package's `GCC/Clang` profile).

### @output.absolutePath
Helper function: Return absolute path of input path. You don't really need this function as it is used in `@output.lint` and `@files`.

### clear
This function is called when a new command is executed and should be used to clear/reset all variables used when working with multi-line error messages.

## lib/profiles/profiles.coffee
Add your profile to this file to make it available in `build-tools`.

## spec/profile-spec.coffee
If you want your profile to be included into `build-tools` you should add some specs:
```coffee
Profile.profile 'My Compiler', {
  stderr:
    profile: 'my_comp' #Key used in lib/profiles/profiles.coffee
    highlighting: 'hc'
}, 'stderr',
[
  'Example'
  'Compiler'
  'Output'
],
[
  #Array of linter messages from @lint
],
[
  [] #Array of file arrays from @files
]
```