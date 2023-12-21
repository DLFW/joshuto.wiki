Trigger:
https://github.com/kamiyaa/joshuto/issues/233

This may need string templates if delimiters and format shall be configurable.

# User (@host) widget
Provide "show user" options [always, never, ssh]

Can remain in its own widget.
```pseudo
show_user := 
   (
	   mode == show_always
	   or 
	   (
		mode == show_ssh
		and
		<we are via SSH>
	   )
   )
   and
   len(user_string)
   +
   len(current_dir)
   +
   if tab_count > 1 then len(tab_ellipses) else 0
)
```
Hmmmm......

# Tab Ellipses
Std. Format: ` «2|` bla bla `|12»`


Configurable in `theme.toml`:
```toml
[tab.ellipsis]
fg = ...
bg = ...
bold = ...
format_left = "some template" 
format_right = "some template"
```

The template strings can be added in a 2nd step but it should be kept in mind for the first shot also.
(Keep size-calculations flexible.)

# Tab label
Let's define some formats:
* Full: `/from/root/foo` or `~/from/home/foo` if under `$HOME`
* Short: `/f/r/foo` or `~/f/h/foo` if under `$HOME`
* Cut: `foo` (only last dir)
* Git: `joshuto/src` (stop at repo root)
* DynamicCut: like short but with duplicates extended until deviating dir:
  ```
  ~/foo/bar/baz/src
  ```
  and
  ```
  ~/moo/dar/baz/src
  ```
  become 
  ```
  bar/baz/src
  ```
  and
  ```
  dar/baz/src
  ```
  instead of just `src` in otherwise “Short” format.


