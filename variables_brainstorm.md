# Problem
`shell` and `spawn` take arguments as explicit lists.
Using the same “templating” variables would only work if arguments are handed over to new shell-instance (bad),
or if it is substituted in or before `impl_from_str.rs:474` where `shell_words` is used to split the arguments.


# Approach 1: Use dedicated “one word” placeholders
This would basically be enhanding the current setup.
We don't need any dynamic-string formatting.
Certain commands have “hard-coded” support for certain variables.

Pro:
* Faster: Evaluation only when “variable” is used
* Simpler: Adds little complexity
* Works around the problem that we don't have something like general argument-split for all Joshuto commands
  which is fine so far because no command can take multiple files as argument. That would change though.
  (This is explicit expansion where the other option is just expanding on String-level and commands needs to be able to deal with those strings.)

Con:
* Less intuitive: Not just the same variables everywhere for everything
* No variable-escapting: If - though very unlikely - a file has a name of a variable (like `%s`),
  users can't address is explicitely in the command line or when using from selection, there may be surprising behavior.
* Variables can only be used as a dedicated argument, not as part of a string.

## Expansions for “normal” (Joshuto UI) commands
Given an stdout of the last `shell` command
```
foo "doo"
bar 'meek'
baz
```
Then these could be the expansions:
* `%out`: The complete output as it is (without any escaping and with all the newlines)
* `%line`: `foo "doo"` (the first line as it is)
* `%out-escape`: `"foo \"doo\"" "bar 'meek'" "baz"` (each line wrapped in `"`, inner `"`s escaped with a backslash, and the newlines removed)
* `%line-escape`: `"foo \"doo\""` (the first line wrapped in `"` and nner `"`s escaped with a backslash)

Additionally, there could be
* `%code`
that contains the last exit code of `shell`

Commands that should support these expansions are:
* `cd` (single file)
* `new_tab` (multi file)
* `tab_switch` (single file)
* `select` (multi file)

## Expansion for “shell” commands
* `%tabs` (paths of all open tabs, one per line, not escaped)
* `%dir` (current dir (path to current tab), not escaped)
* `%cursor` (path to entry under cursor)
* `%selection` (paths to all selected files in current tab, one per line, not escaped; cursor-file if no selection; like current `%s`)
* `%out` (the output of the last `shell` command (like above))
* `%code` (the exit code of the last `shell` command (like above))

