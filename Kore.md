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

Adapter/Plugin: Those are synonymous and refer to the same instance of an object that manages a specific file type.

<a name="description" />

## Description

Kore is a main library for a user interface to manage files and file relevant actions. This way a UI doesn't need to manage loading plugins, file formats and any action not specific to the UI itself.

This library is dependant on Kontract.

<a name="constructors" />

## Constructors

There are 2 constructors for Kore. One that just creates an instance of Kore and one that also takes in another plugin directory. By default the plugin directoy is "plugins" in the same folder as the executable.

```cs
var kore = new Kore("otherPluginFolder");    //now all plugins get read from the folder "otherPluginFolder"
```

<a name="properties" />

## Properties

1. <a href="#open-files-prop">OpenFiles</a>
1. <a href="#file-filters-prop">FileFilters</a>

<a name="open-files-prop" />

### OpenFiles

This returns a list of <a href="#korefileinfo">KoreFileInfos</a> that were opened using <a href="#load-file">LoadFile</a>.

If no file was loaded yet, an empty List is returned.

<a name="file-filters-prop" />

### FileFilters

This returns an already concatted string of all file extensions found in the loaded plugins. It's mainly meant to be used in OpenFileDialogs to populate its filter property.<br>
The returned string can be directly used in the extension filter of OpenFileDialog.

It contains an entry "All Supported Files" to select all files with the extension a plugin is written for.<br>
And the well-known "All Files" entry that just selects every file with *.*

The syntax of the returned string looks like this, if 2 plugins with ext1 and ext2 were found:
```
All Supported Files (*.ext1;*.ext2)|*.ext1;*.ext2|Plugin 1 (*.ext1)|*.ext1|Plugin 2 (*.ext2)|*.ext2|All Files (*.*)|*.*
```

<a name="methods" />

## Methods

1. <a href="#load-file">LoadFile</a>
1. <a href="#save-file">SaveFile</a>
1. <a href="#close-file">CloseFile</a>
1. <a href="#filter-by-type">FileFiltersByType</a>
1. <a href="#ext-by-type">FileExtensionsByType</a>
1. <a href="#dispose">Dispose</a>

<a name="load-file" />

### LoadFile

This method takes in a file name, to load the file with a specific plugin. It returns an initialized <a href="#korefileinfo">KoreFileInfo</a> or null, if no plugin could open the file.

It can also optionally take in a boolean to tell Kore that it should track the file. By default it's true and will be used in the future by a feature not finished yet.

For a plugin to load a file, it needs to inherit at least from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#load-files">ILoadFiles</a>.

Notice that there is an event <a href="#ident-failed">IdentificationFailed</a> which gets executed, if no plugin could distinctly identify the given file. That means if all plugins that inherit from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#ident-files">IIdentifyFiles</a> returned false, the event is executed.

<a name="save-file" />

### SaveFile

This method takes in a <a href="#korefileinfo">KoreFileInfo</a> and optionally a filename to save the file to. If saved successfully, the KoreFileInfo gets updated accordingly.

For a plugin to save a file, it needs to inherit at least from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#save-files">ISaveFiles</a>.

<a name="close-file" />

### CloseFile

This method takes in a <a href="#korefileinfo">KoreFileInfo</a>. It returns a boolean, indicating if closing the file was successful.

The Adapter of KoreFileInfo will get disposed and the KoreFileInfo itself removed from <a href="#open-files-prop">OpenFiles</a>.

For a plugin to close a file, it needs to inherit at least from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#close-files">ICloseFiles</a>.

<a name="filter-by-type" />

### FileFiltersByType

This method will return a partly <a href="#file-filters-prop">FileFilters</a>, depending on the given interface type.<br>
It has to be an interface type from [[Kontract]].

Optionally it can take in a name for the "All Supported Formats"-filter, and a boolean to determine if the "All Files"-filter should be included.

This method returns a concatted string with the same syntax as in <a href="#file-filters-prop">FileFilters</a>.

Example:
```cs
var kore = new Kore.Kore();
var loadfilters = kore.FileFiltersByType<ILoadFiles>();
//this will return a concatted string only containing the filters for plugins that are able to load files
```

<a name="ext-by-type" />

### FileExtensionsByType

This method returns an IEnumerable<string> containing all extensions in the format ".ext", depending on the given interface type.<br>
It has to be an interface type from [[Kontract]].

Example:
```cs
var kore = new Kore.Kore();
var loadfilters = kore.FileExtensionsByType<ILoadFiles>();
//this will return an IEnumerable<string> only containing the extensions for plugins that are able to load files
```

<a name="dispose" />

### Dispose

Since Kore inherits from IDisposable, it can be disposed either by calling Dispose manually or by being used in a using directive.

All files tracked by Kore with <a href="#open-files-prop">OpenFiles</a> get closed with <a href="#close-file">CloseFile</a>.

<a name="events" />

## Events

1. <a href="#ident-failed">IdentificationFailed</a>

<a name="ident-failed" />

### IdentificationFailed

This event is toggled when <a href="#load-file">LoadFile</a> couldn't distinctly identify a given file with the loaded adapters.

A UI can use this event to retrieve a list of adapters that don't inherit from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#ident-files">IIdentifyFiles</a> and for example give the user the possibility to choose one of those "blind" adapters on their own behalf.

When toggled, the UI retrieves an object ``IdentificationFailedEventArgs``, which contains a List<<a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#load-files">ILoadFiles</a>> representing said blind adapters and a property ``SelectedAdapter`` from type <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#load-files">ILoadFiles</a> that ultimately contains the selected adapter by the user.

Example:
```cs
static void Main(string[] args)
{
    var kore = new Kore.Kore();
    kore.IdentificationFailed += 

    var kfi = kore.LoadFile("test_file.bin");
}

static void On_IdentificationFailed(object sender, IdentificationFailedEventArgs args)
{
    var blinds = args.BlindAdapters;

    //do something with those blind adapters

    args.SelectedAdapter = blinds.ElementAt(0);    //or anything else to set an adapter inheriting from ILoadFiles here
}
```

<a name="korefileinfo" />

## KoreFileInfo

1. <a href="#korefileinfo-desc">Description</a>
1. <a href="#korefileinfo-prop">Properties</a>

<a name="korefileinfo-desc" />

### Description

This class holds information about one file opened by Kore. It inherits from the System.ComponentModel.INotifyPropertyChanged, which describes an event to notify if a property was changed.

<a name="korefileinfo-prop" />

### Properties

1. <a href="#kfi-prop-fileinfo">FileInfo</a>
1. <a href="#kfi-prop-adapter">Adapter</a>
1. <a href="#kfi-prop-haschanges">HasChanges</a>
1. <a href="#kfi-prop-filter">Filter</a>
1. <a href="#kfi-prop-extension">Extension</a>
1. <a href="#kfi-prop-displayname">DisplayName</a>

<a name="kfi-prop-fileinfo" />

#### FileInfo

KoreFileInfo contains a plain System.IO.FileInfo without any changes, based on the file it's loaded for.

<a name="kfi-prop-adapter" />

#### Adapter

KoreFileInfo contains an adapter with type <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#load-files">ILoadFiles</a> which was used to load this file. It can be cast to any other interface from [[Kontract]] to access other functionality specific to text, images, archives, etc.

<a name="kfi-prop-haschanges" />

#### HasChanges

Declares if there are changes made to KoreFileInfo. It has to be set manually and toggles the PropertyChanged event for HasChanges and DisplayName

<a name="kfi-prop-filter" />

#### Filter

Gets the filter from the adapter.

<a name="kfi-prop-extension" />

#### Extension

Gets the extension from the adapter.

<a name="kfi-prop-displayname" />

#### DisplayName

Gets the name of the file and if <a href="#kfi-prop-haschanges">HasChanges</a> is true, it also has a "*" attached.

<a name="how-to-use" />

## How to use

```cs
static void Main(string[] args)
{
    //initialize the Kore object
    var kore = new Kore.Kore();

    //load the file testfile.bin
    var kfi = kore.LoadFile("testfile.bin");
    if (kfi == null)
        throw new Exception("File couldn't be loaded");

    //cast the KoreFileInfo adapter to an image adapter to make image specific changes
    var imageAdapter = kfi.Adapter as IImageAdapter;

    //add a new image to the image list
    imageAdapter.Bitmaps.Add(new Bitmap());

    //saves the file opened in kfi to new_testfile.bin
    kore.SaveFile(kfi, "new_testfile.bin");

    //Closes and disposes the opened file again
    kore.CloseFile(kfi);
}
```