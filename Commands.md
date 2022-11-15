# add
Installs a program. You can either install from the configured repository or from Pastebin.
- **&lt;name&gt;**
- **&lt;name&gt;@&lt;pastebin code&gt;**
# require
Downloads a library. Usually, you don't really have to use this command, as libraries are automatically installed when missing.
- **&lt;name&gt;**
- **&lt;name&gt;@&lt;pastebin code&gt;**
# update
If called without argument, this updates the **SCM**.
- **&lt;name&gt;** - Updates a script installed with this name.
- **all** - Updates all installed scripts (programs and libraries, not **SCM**).
# remove
Removes a script from your machine.
- **&lt;name&gt;** - Removes a script installed with this name.
- **all** - Removes all installed scripts (programs and libraries, not **SCM**).
# list
Lists all installed scripts and their types (program or library).
# config
Updates your [configuration](https://github.com/mc-cc-scripts/script-manager/wiki/Configuration) via simple commands.

If called without argument, this command will print a list of all available configurations.
- **&lt;name&gt;** - Prints the current value of the specified configuration.
- **&lt;name&gt;** **&lt;value&gt;** - Updates the value of a specific configuration.
# refresh
Makes an API call to update the local list of available programs and libraries to be installed. Also refreshs autocomplete.
# help
Prints information for every available command of called without arguments.
- **&lt;name&gt;** - Prints the information to a given command.