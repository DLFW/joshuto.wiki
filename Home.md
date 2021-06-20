This repo is just a fork of Joshuto's upstream repo at https://github.com/kamiyaa/joshuto.

This wiki page is just a tiny backlog to collect thoughts on Features/Bugs for which Issues/PRs could be created.

- [ ] Directories show they number of entries as size in the middle view
- [ ] Symlinks show the size of their target like other files and dirs show their size
- [ ] Bug - Prompt not working (:)
- [ ] Autocompletion for commands in the prompt
- [ ] Mouse support (seems to be in place for changing dirs with --feature mouse, but with a one-line-offset bug (border?))
  - [ ] Changing tabs
  - [ ] Opening dirs and files, and to "go up" when clicking  the parent column
- [ ] File timestamps in the "status bar" are shown in local time zone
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
* Cool stuff which comes for some more costs:
  * Git status
  * result of custom scripts
