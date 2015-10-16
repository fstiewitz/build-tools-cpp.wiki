This document aims to provider some basic information on how commands are executed from the press of the key binding all the way to displaying the command's output.

#### Step 0: Key press
When the user triggers a build command, `build-tools` will climb up the file tree (starting from the currently active file) until it finds a `.build-tools.cson` file.

#### Step 1: Get command(s)
The configuration file is opened and the commands are read from the configured providers. If you execute `build-tools:first/second/third-command` then the package will read the first/second or third command from the command list. If the first provider only provides 2 commands and you ask for the third then the package will try and read the first command of the second provider, etc.

#### Step 2: Run queue modifiers
A key binding can only execute one command at a time but queue modifiers can add commands if necessary (that's how dependencies are implemented).

#### Step 3: Initialize output modules with new queue

#### Step 4: For each command in the queue

##### Step 4.1: Run pre-split command modifiers

##### Step 4.2: Split command
Parse the `command` string from the command:

* `command.original` now stores the original `command.command`
* `command.command` the program to execute
* `command.args` an array of arguments
* `env` is merged with Atom's environment variables

##### Step 4.3: Run post-split command modifiers

##### Step 4.4: Initialize stream parsers
These classes read the highlighting settings from your command and initialize the regular expressions/highlighting profiles if necessary.

##### Step 4.5: Initialize output modules with new command

##### Step 4.6: Execute command and send output to output modules

##### Step 4.7: Handle exit code
On error or when the command returns a positive exit code, the package will abort the rest of the queue.

On success: Go to `Step 4` and run the next command.

##### Step 5: Clean-up
