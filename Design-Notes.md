# Entry point and main-loop
The `main` function calls `run_joshuto`, which loads the configuration,
creates the central `AppContext` struct, and creates the UI backend.

Afterwards, the `run` function in `run.rs` is called which implements
the the main-loop.

```mermaid
classDiagram

class fn_run {
    fn_run: main-loop
  }

class AppContext {
  -config: AppConfig
  +events: Events
  +quit: QuitType
  +poll_event()
}


fn_run *--> AppContext : context
fn_run *--> TuiBackend : backend
fn_run *--> AppKeyMapping : keymap
```
The main-loop blocks until an event in the `AppContext`'s event queue arrives.
Each event is handled in one cycle of the event-loop.

Events may be key or mouse events from the UI backend, or events
from the application's logic.

# Contexts
The application status is stored in some “context” structs.
The top of the context hierarchy is the `AppContext`.
```mermaid
classDiagram
class TabContext {
 +index: usize
}

class JoshutoTab {
 - _cwd: path::PathBuf 
 + cwd() -> path::Path 
 + set_cwd(path::Path)
 curr_list_ref() -> JoshutoDirList
 parent_list_ref() -> JoshutoDirList
 child_list_ref() -> JoshutoDirList
}

class JoshutoHistory {
<<type>>
<<HashMap<PathBuf => JoshutoDirList> >>
}
class DirectoryHistory {
<<trait>>
}

class JoshutoDirList {
 + index
 + Iterator: iter_selected()
 + Iterator: iter_selected_mut()
}

class JoshutoDirEntry {
 + bool: selected
}


AppContext *-- TabContext
TabContext *-- "*" JoshutoTab
JoshutoTab *-- JoshutoHistory 
DirectoryHistory <|-- JoshutoHistory
DirectoryHistory *--> "*" JoshutoDirList
JoshutoDirList *--> "*"  JoshutoDirEntry

```

# Preview
On each interactive even, the main-loop calls
```
preview_default::load_preview(context, backend);
```

This calls the function `load_preview_path` in the same module (declared pub, but actually just used internally).
Just the full path and the metadata are handed over.
It distinguishes between dirs and files and - for both - issues an update of the cached information in case
it's outdated.

In case of a file, the update is done by calling `preview::preview_file::Background::preview_path_with_script`,
which executes the preview script in a separate thread. Once the script returns, it emits an `AppEvent::PreviewFile`,
which in turn updates the cache and causes another main-loop iteration (and therewith a redraw).


# Minor Notes

## Changing Directory
Changing the directory is done by the 
`commands::change_directory::cd(path, context)`
function.
This function changes the directory always for the active tab.

The directory can (at lease) be changed by a "cd" command, or by
a "open" command if applied on a directory.

One other place where the directory is changed is
`commands::parent_directory::parent_directory(context)`.

## Reloading and Soft-Reload
Reloading the content of all shown dir-lists (all two or three panes) of the current 
tab is done in `commands::reload::reload_dirlist()`.


# Heap

```mermaid
classDiagram

AppContext *--  Events : events
AppContext *--  AppConfig : config

fn_run *-- AppContext : context
fn_run *-- TuiBackend : backend
fn_run *-- AppKeyMapping : keymap

```
