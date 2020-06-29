## Kore

Namespace: Kore

1. <a href="#terminology">Terminology</a>
1. <a href="#description">Description</a>
1. <a href="#constructors">Constructors</a>
1. <a href="#properties">Properties</a>
1. <a href="#methods">Methods</a>
1. <a href="#events">Events</a>
1. <a href="#korefileinfo">KoreFileInfo</a>
1. <a href="#how-to-use">How to use</a>

<a name="terminology" />

## Terminology

<a name="description" />

## Description

Kore is the main library for a user interface (UI) to manage files and file relevant actions. This way a UI doesn't need to manage loading plugins, file formats and any action not specific to the UI itself.

This library is dependant on [[Kontract]].

<a name="plugin-manager" />

## PluginManager

The PluginManager is the core component of Kore and any UI. It loads the plugins and uses them to load and save files passed to it in various ways.

<a name="constructor" />

### Constructors

There is one constructor for the PluginManager. It takes in an <a href="#progress-output">IProgressOutput</a> and a list of plugin directories relative to the applications location.

```cs
var progressOutput = new ConcurrentProgress(new NullProgressOutput());
var pluginManager = new PluginManager(progressOutput, "plugins");
```

<a name="load-files" />

### Load Files

The plugin manager can load files from various sources. Be it from a hard drive, another archive plugin, or any other sort of <a href="#file-system">IFileSystem</a>.

The method will first try to automatically identify the plugin to use for the given file. It takes all plugins that implement <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Plugins#identify-file">IIdentifyFiles</a> and call there ``IdentifyAsync`` method. The first plugin to return `` true`` will be used.

If no plugin can identify the file, the method takes all plugins not implementing <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Plugins#identify-file">IIdentifyFiles</a> and prepare a <a href="#manual-selection">manual selection</a> for the user to choose from.

It will return a LoadResult, so it can first be checked if the load process was successful. If it was not successful it will contain a human readable message and potentially the exception that was thrown.

If it was successful, a fully loaded <a href="#state-info">IStateInfo</a> is returned as well.

Load a file from a given path to your hard drive:
```cs
var loadResult = await pluginManager.LoadFile("path_to_a_file");
if(!loadResult.IsSuccessful)
    ; // Print error message from loadResult.Message or loadResult.Exception

var loadedStateInfo = loadResult.LoadedState;
```

Load a file from a loaded archive plugin:
```cs
IStateInfo loadedArchive;
ArchiveFileInfo fileFromLoadedArchive;

[...]

var loadResult = await pluginManager.LoadFile(loadedArchive, fileFromLoadedArchive);
if(!loadResult.IsSuccessful)
    ; // Print error message from loadResult.Message or loadResult.Exception

var loadedStateInfo = loadResult.LoadedState;
```

Load a file from any given <a href="#file-system">IFileSystem</a>:
```cs
IFileSystem fileSystem;

[...]

var loadResult = await pluginManager.LoadFile(fileSystem, "path_into_file_system");
if(!loadResult.IsSuccessful)
    ; // Print error message from loadResult.Message or loadResult.Exception

var loadedStateInfo = loadResult.LoadedState;
```

<a name="manual-selection" />

### Manual Selection

The plugin manager has the possibility of passing the plugin selection to the user if no plugin could definitely identify the given file. This selection can be disabled by setting ``AllowManualSelection`` to ``false``.

To make use of the manual selection you have to add a method to the event ``OnManualSelection``. This event passes an ``IReadOnlyList<IFilePlugin>``, which contains plugins that do not implement <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Plugins#identify-file">IIdentifyFiles</a>. The chosen ``IFilePlugin`` may be set into the ``Result`` property of the event arguments.

<a name="save-files" />

### Save Files

The plugin manager can save changes to already loaded files. The changes get saved either to the original location the file was opened from, or to a newly given location.

It only saves a loaded state if it has changes to save. If the loaded state has open states itself (for example, if it is an archive state), those will be saved as well.

After a successful save process, the file will automatically be reloaded into the state by using <a href="#load-files">LoadFiles</a>.

It will return a SaveResult, so it can first be checked if the save process was successful. If it was not successful it will contain a human readable message and potentially the exception that was thrown.

Save a loaded file in its original location:
```cs
IStateInfo loadedState;

pluginManager.SaveFile(loadedState);
```

Save a loaded file in a new location on the hard drive:
```cs
IStateInfo loadedState;

pluginManager.SaveFile(loadedState, "new_location");
```

Save a loaded file into any <a href="#file-system">IFileSystem</a>:
```cs
IStateInfo loadedState;
IFileSystem fileSystem;

pluginManager.SaveFile(loadedState, fileSystem, "path_into_file_system");
```

<a name="close-files" />

### Close Files

The plugin manager can close already loaded files. This method releases all related ressources and states to this file and the plugin used.

Close a loaded file:
```cs
IStateInfo loadedState;

pluginManager.CloseFile(loadedState);
```

Close all loaded files:
```cs
pluginManager.CloseAll();
```

<a name="state-info" />

## StateInfo

The StateInfo represents one loaded file in the plugin manager. It contains all necessary instances of objects to properly manage and release ressources regarding the file and its plugin used.

A loaded StateInfo can be retrieved by invoking <a href="#load-files">LoadFiles</a> from the plugin manager.

<a name="state-info-file-path" />

### FilePath and AbsoluteDirectory

Both properties give path information about the loaded file.

``FilePath`` is the relative path of the file in the given <a href="#file-system">IFileSystem</a>.
``AbsoluteDirectory`` is the absolute path of the file. It represents the path of the file through every parent state to the root on the hard drive.

<a name="state-info-plugin-manager" />

### PluginManager

Contains an instance of ``IPluginManager``. It represents the portion of loaded files, which are loaded by the plugin itself and not the UI. It has limited access to functionalities of the main plugin manager.

It can only load files from a given <a href="#file-system">IFileSystem</a> and only save them in their original location.

<a name="state-info-plugin-state" />

### State

This is the loaded <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Plugins#state-class">State class</a> from the plugin DLL.

This instance is meant to interact with the plugin itself and its capabilities.

<a name="state-info-file-system" />

### FileSystem

The <a href="#file-system">IFileSystem</a> from which the file is loaded. It has all the capabilities described for file systems down below.

<a name="state-info-stream-manager" />

### StreamManager

An instance of ``IStreamManager`` to manage all streams opened by the plugin.

A plugin may generally avoid opening Streams that are not located purely in memory.
The plugin manager will open or close all streams for necessary file operations via ``IStreamManager``.

<a name="state-info-children" />

### ArchiveChildren

If the loaded state is an ``IArchiveState``, the plugin manager can open the files from this archive as well. If that is the case, the loaded states from those files are added to this property.

If the state is closed, all ArchiveChildren will be closed first.

<a name="state-info-parent" />

### ParentStateInfo

Contains the StateInfo the current StateInfo was loaded from.

It's only set, if the file was loaded either from an IArchiveState or from within a plugin.

<a name="state-info-content_changed" />

### ContentChanged

A boolean property that indicates if any information in the loaded file was changed. The <a href="#save-files">SaveFile</a> operation only executes if this property is set to ``true``.