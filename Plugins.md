## Plugins

1. <a href="#description">Description</a>
1. <a href="#how-to">HowTo Plugin</a>

<a name="description" />

## Description

Kuriimu2 utilizes DLLs as plugins to extend its file format support.

Those DLLs are written in C# and loaded at runtime using MEF (Microsoft Extensibility Framework). MEF reduces the code required to load dlls at runtime, making it much easier to load them. Additionally it allows loading metadata for a plugin, instead of initializing it, which makes it faster to get metadata and more memory efficient. To make use of MEFs capabilities in code, one must first reference the System.CompositionModel assembly.

<a name="howto" />

## HowTo Plugin

Coding a basic plugin for Kuriimu2 is just combining different interfaces depending on its needs. If file-bound (which is basically every type of plugin beside game plugins that inherit <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#game-adapter">IGameAdapter</a>) should at least inherit from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#load-files">ILoadFiles</a> to enable file loading.

Optionally one can inherit from <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#save-files">ISaveFiles</a> to enable save capability and <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#ident-files">IIdentifyFiles</a> to enable pre-load identification of a file.

If a file is not identifiable (since it doesn't inherit from IIdentifyFiles), this plugin will be marked as blind. It will later be listed in the event arguments of <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kore#ident-failed">IdentificationFailed</a>.

To make use of Kuriimu2s UIs you should also inherit from one of the file type interfaces (text, image, archive, etc.)

To expose the used interface types to Kore and therefore Kuriimu2s UIs, one has to "Export" them with the Export attribute given by System.CompositionModel. If one doesn't do that, but the class itself inherits from the interface, it will still be ignored by Kore.

Information about PluginExtensionInfo and PluginInfo can be found <a href="https://github.com/FanTranslatorsInternational/Kuriimu2/wiki/Kontract#attributes">here</a>.

Example:
```cs
using System.CompositionModel;

[Export(typeof(IIdentifyFiles))]    //exporting IIdentifyFiles, so Kore recognizes this plugin as identifiable
[Export(typeof(ILoadFiles))]        //exporting ILoadFiles, so Kore recognizes this plugin as loadable
//without exporting IImageAdapter, Kore won't know that this plugin is actually an image plugin
  //and therefore Kuriimu2 won't be able to read its images and doesn't load them into the UI
[PluginExtensionInfo("*.ext")]
[PluginInfo("11111-1111-111", "PluginName", "ShortName", "Author", "Website", "Description")]
public class Plugin : IIdentifyFiles, ILoadFiles, IImageAdapter
{
    public IList<BitmapInfo> BitmapInfos { get; }

    public void Dispose()
    {
        //every interface from Kontract inherits from IDisposable and therefore each plugin instance is disposable
    }

    public bool Identify(string filename)
    {
        //here the file gets read, to identify it and to check if this plugin can handle it
        //not inheriting from IIdentifyFiles marks this plugin as blind
    }

    public void Load(string filename)
    {
        //here the file gets read and loaded into whatever type interface a dev chose
        //Or they do their own thing with own interfaces this plugin inherits from
    }
}
```