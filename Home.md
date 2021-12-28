This repo is just a fork of Joshuto's upstream repo at https://github.com/kamiyaa/joshuto.

This wiki page is just a tiny backlog to collect thoughts on Features/Bugs for which Issues/PRs could be created.

- [x] Directories show they number of entries as size in the middle view
- [x] Symlinks show the size of their target like other files and dirs show their size
- [x] Bug - Prompt not working (:)
- [ ] Different preview size limits for text files and binaries
- [ ] Custom linemodes with pre-defined fields or predefined linemodes
- [ ] Custom linemodes with custom content
- [ ] Selected files are indented
- [ ] Autocompletion for commands in the prompt
- [ ] Autocompletion for paths
- [ ] Mouse support
  - [x] Offset bug
  - [ ] Changing tabs
  - [ ] Opening files and going into dirs on right-click
- [ ] Fix: Buffered key-presses (scrolling runs after when releasing key)
- [ ] Show file timestamps in the "status bar" in local time zone
- [ ] `rifle` as option for a file opener (check if it can be configured already)
- [ ] Menu to propose programs to open a file
- [ ] Textual preview
- [ ] Image preview
- [ ] Color in the textual preview
- [ ] File opener could be an independent program (with options like `-l` and `-p` in `rifle`)

# Bugs?
* When trying to open a deleted tag dir, joshuto asks how to open it. Check if entering a deleted dir causes the same problem.

# Continuous Scrolling
When dir lists are longer than the visible area, Joshuto provides some “paging” behavior: When crossing the upper or lower border of a visible dir list with the cursor, Joshuto ”turns the page” and shows the next _n_ entries.

This is different from the behavior of most other programs, including ranger and lf, where the list of entries is continuously scrolled when the cursor reaches or comes close to the relevant border. Ranger has this distance from where the programs moves the list instead of the cursor [configurable](https://github.com/ranger/ranger/blob/8181077f3b0afc7b6258a85d3a03b7bce23d316c/ranger/config/rc.conf#L205).

This scrolling behavior has some advantages: Eyes don't have to jump when the “page turns”, one can always see the surrounding files when checking a list of files and so on.

This behavior should be implemented for Joshuto.

Proposal: Introduce a configuration parameter like ranger. If it's specified, behave like ranger, if not, use the current paging strategy.

If there are no obligations, I can pick this up soon.


# Linemode notes

## Linemodes in Ranger
One very useful feature in [ranger](https://github.com/ranger/ranger) is the support for different *linemodes*, which simply are different representations of a file in the middle view. Ranger supports different linemodes by default with these bindings:
```
# Change the line mode
map Mf linemode filename
map Mi linemode fileinfo
map Mm linemode mtime
map Mh linemode humanreadablemtime
map Mp linemode permissions
map Ms linemode sizemtime
map MH linemode sizehumanreadablemtime
map Mt linemode metatitle
```
(from the [default `rc.conf`](https://github.com/ranger/ranger/blob/8181077f3b0afc7b6258a85d3a03b7bce23d316c/ranger/config/rc.conf#L381))

These are some different linemodes, showing the same directory:


Furthermore, ranger supports [custom linemodes](https://github.com/ranger/ranger/wiki/Custom-linemodes), which allows users the define other representations by implementing a Python class.

I use [such a custom linemode](https://gitlab.com/DLF/dotfiles/-/blob/3e3de5931200ee0ad72a9d1093b2ed162f4715e2/dotfiles/.config/ranger/commands.py#L71) to show [tmsu](https://tmsu.org/) tags for my file:


## Linemodes for Joshuto
Predefined linemodes as those for ranger could also be offered in joshuto. Custom linemodes could be offered by some sub-process solution, an easy-plugin-class approach as in Python won't be an option here.

### Predefined Linemodes
Instead of completely hard-coding each linemode, I would propose to put all available attributes into a map and to use some kind of template engine to fill the “label” of a files representation. That would allow to customize linemodes later by just specifying a template string. A downside might be that all attributes need to be calculated for each file, no matter if they are required or not.

(Does somebody know a nice template engine which is fast and on the feature level of Python’s `String.format`?)

Attributes which joshuto could easily provide may be:

  * filename
  * size
  * symlink arrow
  * Permissions long & short
  * owner id & group id
  * mtime (long & short?)

With a little extra effort, these would also be possible:
  * owner & group (by name)
  * line number
  * relative line number

Other cool stuff like a file’s *Git status* would also be possible but with more effort.

By the way, a similar template approach could be used later to make the footer customizable.

# Image Preview Notes
* https://github.com/slavistan/lf-gadgets/tree/master/lf-ueberzug
* https://github.com/Naheel-Azawy/stpv
* https://github.com/OliverLew/dotfiles/tree/master/lf
