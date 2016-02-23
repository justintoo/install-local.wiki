# How to run individual BATS tests

```bash
$ cd INSTALL_LOCAL
$ git submodule update --init
$ cd tests/

$ ./bats/bin/bats cli.bats 
 ✓ without args shows --help summary of common commands
 ✓ invalid command
 ✓ shows help for a specific command
 ✓ replaces missing extended help with summary text
 ✓ extracts only usage
 ✓ multiline usage section
 ✓ multiline extended help section

7 tests, 0 failures
```

# How to add a new command to `--help`

Edit [libexec/install-local-help](https://github.com/justintoo/install-local/blob/master/libexec/install-local-help#L146):

```bash
print_summaries help version commands list install installed use uninstall <new_command>
```

Example output:

```bash
$ install-local --help
Usage: install-local <command> [<args>]

Some useful install-local commands are:
   help        Display help for a command
   version     Display the version of install-local
   list        Display list of available tools
   install     Install a specific tool
   installed   Check if TOOL is installed
   use         Display command to add TOOL to your environment

See `install-local help <command>' for information on a specific command.

For full documentation, see: https://github.com/justintoo/install-local#readme
```