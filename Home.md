This repo is just a fork of Joshuto's upstream repo at https://github.com/kamiyaa/joshuto.

This wiki page is just a tiny backlog to collect thoughts on Features/Bugs for which Issues/PRs could be created.

- [x] Directories show they number of entries as size in the middle view
- [x] Symlinks show the size of their target like other files and dirs show their size
- [x] Bug - Prompt not working (:)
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


## Linemode notes
* [Custom linemode doc of ranger](https://github.com/ranger/ranger/wiki/Custom-linemodes)
* [Metadata doc of ranger](https://github.com/ranger/ranger/wiki/Official-User-Guide#metadata)
* The same could be provided for a custom footer bar; even per file type
* Easy attributes:
  * filename
  * size
  * symlink arrow
  * Permissions long & short
  * owner id & group id
  * mtime (long & short?)
* With a little extra effort:
  * owner & group (by name)
  * line number
  * relative line number
* Cool stuff which comes for some more costs:
  * Git status
  * result of custom scripts
