# Entry point and main-loop
The `main` function calls `run_joshuto`, which loads the configuration,
creates the central `AppContext` struct, and creates the UI backend.

Afterwards, the `run` function in `run.rs` is called which implements
the the main-loop.

```plantuml
@startuml
object fn_run
fn_run : main-loop

object AppContext
AppContext : -config: AppConfig
AppContext : +events: Events
AppContext : +quit: QuitType
AppContext : +fn poll_event()

object TuiBackend
object AppKeyMapping

fn_run *- AppContext : context
fn_run *- TuiBackend : backend
fn_run *- AppKeyMapping : keymap
@enduml
```
The main-loop blocks until an event in the `AppContext`'s event queue arrives.
Each event is handled in one cycle of the event-loop.

Events may be key or mouse events from the UI backend, or events
from the application's logic.

# Contexts
The application status is stored in some “context” structs.
The top of the context hierarchy is the `AppContext`.
```plantuml
@startuml
object AppContext
object TabContext
TabContext : index: usize

object JoshutoTab
JoshutoTab : - _cwd: path::PathBuf 
JoshutoTab : + cwd() -> path::Path 
JoshutoTab : + set_cwd(path::Path)
JoshutoTab : curr_list_ref() -> JoshutoDirList
JoshutoTab : parent_list_ref() -> JoshutoDirList
JoshutoTab : child_list_ref() -> JoshutoDirList

object JoshutoHistory <<type>>
object DirectoryHistory <<trait>>
map HashMap {
    PathBuf => JoshutoDirList
}


AppContext *- TabContext
TabContext *- "*" JoshutoTab
JoshutoTab *- JoshutoHistory
HashMap <|-- JoshutoHistory 
DirectoryHistory <|-- JoshutoHistory 
@enduml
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

```plantuml
@startuml
object AppContext
object Events
object AppConfig
object TuiBackend
object AppKeyMapping
object fn_run


AppContext *-  Events : events
AppContext *-  AppConfig : config

fn_run *- AppContext : context
fn_run *- TuiBackend : backend
fn_run *- AppKeyMapping : keymap

@enduml
```
