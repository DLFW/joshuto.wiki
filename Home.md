This repo is just a fork of Joshuto's upstream repo at https://github.com/kamiyaa/joshuto.
And this wiki is just my personal notebook of stuff I would like to have in Joshuto and I might
consider to contribute.

# Fancy TabLine
## ToDos or initial PR
- [x] remove old tab-widget
- [x] clean-up top-line widget
- [x] Rename config attributes (color -> style)
- [x] Re-think how styles are derived
- [x] Create a good ASCII-variant and make it default
- [x] Create a Nerdfont-variant as example
- [x] Write docs
- [ ] Maybe create a Unicode-variant with common unicode chars
- [x] Check - clippy - fmt - squash - check - PR
- [ ] Remove display mode option and command
- [ ] Link Documentation

## Enhancements
- [ ] "tab_bar_display_mode" won't be used anymore ⇒ clean up or re-use for new solution; also...
- [ ] ...make the index-label divider (": ") configurable
- [ ] Maybe use different short for current tab (the shortened algorithm from the former solution?)...
- [ ] ...Or maybe make that optional for all tabs as short (sounds more robust to me...)

Possible configuration items:
- [ ] Tab number mode {always, never, multiple}
- [ ] index-label-divider (String, default ": ")
- [ ] Short mode {last dir, shortened path}
- [ ] Shorten home dir (bool)
- [ ] Shorten Git-roots (Option<String>)
- [ ] Shorten-dir-to-str-map (e.g. {`/run/media/me` => 💽 })

# Notes
* Some of the features will need a template engine. Candidates:
  * [TinyTemplate](https://github.com/bheisler/TinyTemplate)

## PR
Reply-snip-snap

**Some strategic thoughts:** I mentioned in #450 that I'm working on a [thumbnailing library](https://gitlab.com/allmytoes/allmytoes/) and that I want to extend it for non-image types at some time. If `ratatui-image` would use real thumbs via that lib, that would be a performance gain and would also provide thumbs for some files other than images in the future, once I have implemented [that feature](https://gitlab.com/allmytoes/allmytoes/-/issues/13). The [XDG/freedesktop thumbs](https://specifications.freedesktop.org/thumbnail-spec/thumbnail-spec-latest.html), that the library returns, have certain meta-data fields (like width and height for images) which could be used as default text information with the `ratatui-image`-mechanism. However, there will always be other information users might want to add to the preview. For me, this is for example _tags_ from [TMSU](https://github.com/oniony/TMSU). No hard-coded solution will  ever be able to cover that unless we create a huge feature-creep. Personally (I'm not the maintainer 😉, just my two cents), I would not like to create another silo solution. We will have two preview-solutions in parallel with partially overlapping functionality but both not making users happy. If somehow possible, I would really appreciate if the `ratatui-image` solution could be done in a way that it can replace the hook-solution in the mid-term. That would mean to exists in parallel to text-base previews for me. The hooks as such can even stay (one can use the for other stuff), but we could remove the documentation for the intricate hook-based image previews. That would make life for new users way simpler and also preserve Joshuto's cool (and pretty unique) ability to show text and image previews in parallel.

# Enhancements

This wiki page is just a tiny backlog and notebook to collect thoughts on Features/Bugs for which Issues/PRs could be created for myself.

- [ ] Update `file_previews.md` (completely outdated)
- [ ] Open files with absolute paths (for issue 208)
- [x] Proper tab representation
- [ ] Stuff for [Issue 241](https://github.com/kamiyaa/joshuto/issues/241) 
  - [ ] Allow variables for all commands
  - [ ] Provide list of tabs as variable
  - [ ] Provide stdout of last shell/spawn as variable
- [ ] Proper tab representation
- [x] Directories show they number of entries as size in the middle view
- [x] Symlinks show the size of their target like other files and dirs show their size
- [x] Bug - Prompt not working (:)
- [x] Bulk-Rename: rename only curosor-file if no selection (like ranger)
- [x] Add visual mode. g, gg, and G mark files in between when in visual mode.
- [x] Sort strategy per tab
- [ ] Different preview size limits for text files and binaries
- [x] Custom linemodes with pre-defined fields or predefined linemodes
- [ ] Custom linemodes with custom content
- [x] Selected files are indented
- [ ] Autocompletion for commands in the prompt
- [ ] Autocompletion for paths
- [ ] Mouse support
  - [x] Offset bug
  - [ ] Changing tabs
  - [x] Opening files and going into dirs on right-click
- [x] Fix: Buffered key-presses (scrolling runs after when releasing key)
- [x] Show file timestamps in the "status bar" in local time zone
- [ ] `rifle` as option for a file opener (check if it can be configured already)
  - [ ] Menu to propose programs to open a file (with options like `-l` and `-p` in `rifle`)
- [x] Textual preview
- [x] Image preview
- [x] Color in the textual preview

# Bugs
* ? When trying to open a deleted tag dir, joshuto asks how to open it. Check if entering a deleted dir causes the same problem.
* The size of a dir is reduced to the number of "filtered" files. That's confusing and kind of wrong.
  The size of a dir must not change when a filter is set.

# Visual-mode notes
* When doing the color stuff, this might fix Issue 156
* When reloading dir (e.g. after bb), permanent_selection shall be preserved
* Add escape-command

Ranger:
* Visual mode in ranger is per tab and left when changing tab. (V-marks turned into selection)
* Escapes end V-mode
* When moving V over previously selected files and then back, the old selection is still there.
* Seems the V-mode marked files are not actually selected until normal-mode is entered again.
* Entering a command also ends V-mode
* Visual-mode is indicated in status bar
* Side-note: Ranger uses filter per “DirList”: they stay persistent per tab+directory, but are not applied to other directories in the same tab
 
Brainstorm:
```mermaid
classDiagram
class Mode {
  <<enum>>
  + normal
  + visual
}
class AppContext {
  + enter_visual()
  + enter_normal()
}
class Command {
  <<enum>>
  + bool: keeps_visual()
}

AppContext *--> Mode
AppContext *--> TabContext
TabContext --> Tab : current
Main --> Command
```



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
