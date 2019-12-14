To get started with `CefSharp` checkout the [CefSharp.MinimalExample](https://github.com/cefsharp/CefSharp.MinimalExample) project here on `GitHub`. The project contains basic working examples of the [WinForms](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.WinForms), [WPF](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.Wpf) and [OffScreen](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.OffScreen) versions. 

* The [General Usage Guide](https://github.com/cefsharp/CefSharp/wiki/General-Usage) has details on many of the features currently available, if your curious on how to do something check here first.
  * [Need to Know/Limitations](https://github.com/cefsharp/CefSharp/wiki/General-Usage#need-to-knowlimitations) has a list of important information
* [[Output files description table (Redistribution)]] - List of files to be included in your app 
* [[Frequently Asked Questions]] - Common issues such as JS integration, errors, etc
* [[Trouble Shooting]] - Common issues such as freezing, graphics/rendering issues, etc

### Installation
- Install one of the following via the `Nuget Package Manager` from within `Visual Studio`
  - [![CefSharp.WinForms](http://img.shields.io/nuget/v/CefSharp.WinForms.svg?style=flat&label=WinForms)](http://www.nuget.org/packages/CefSharp.WinForms/)
  - [![CefSharp.Wpf](http://img.shields.io/nuget/v/CefSharp.Wpf.svg?style=flat&label=Wpf)](http://www.nuget.org/packages/CefSharp.Wpf/)
  - [![CefSharp.OffScreen](http://img.shields.io/nuget/v/CefSharp.OffScreen.svg?style=flat&label=OffScreen)](http://www.nuget.org/packages/CefSharp.OffScreen/)
- Review the [Post Installation](https://github.com/cefsharp/CefSharp/blob/master/NuGet/Readme.txt#L7) steps in the `Readme.txt` file that's opened in `Visual Studio` upon installation.
- Review the [Release Notes](https://github.com/cefsharp/CefSharp/releases) for the version you just installed, a list of `Known Issues` for the problems we're currently aware of.
- Check out the [API Doc](http://cefsharp.github.io/api/), it's version specific, make sure you pick the correct version.

### AnyCPU Support
For details on using `CefSharp` and targeting `AnyCPU` please see https://github.com/cefsharp/CefSharp/issues/1714 

The following three `MinimalExample` branches demo the different options
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpu
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpuprefer32bit
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpucopyfiles

For `x86` or `x64` set your **Solution Target** architecture to `x86` or `x64`, just changing the project target is currently not enough (See https://msdn.microsoft.com/en-us/library/ms185328.aspx#Anchor_0 for details).


---
### Third Party Articles

The following articles are unfortunately **outdated**, if you have written a new up to date article please include a link to it here.

#### WinForms C# ####

* [How to use CefSharp in a Winforms application](http://ourcodeworld.com/articles/read/173/how-to-use-cefsharp-chromium-embedded-framework-csharp-in-a-winforms-application) - Note that `AnyCPU` is now supported see https://github.com/cefsharp/CefSharp/issues/1714
* [Embedded UI Guide](http://www.codeproject.com/Articles/990346/Using-HTML-as-UI-Elements-in-a-WinForms-Applicatio)
* [If You Like It, Put a HTML5 UI on It](http://www.codeguru.com/columns/dotnet/if-you-like-it-put-an-html5-ui-on-it.html)


#### WinForms VB.Net ####

* [Embedded UI Guide](http://thechriskent.com/2014/08/18/embedded-chromium-in-winforms/)

#### WPF C# ####

* [Quick Start Guide](http://www.codeproject.com/Articles/881315/Display-HTML-in-WPF-and-CefSharp-Tutorial-Part)

#### WPF VB.Net ####

* [Quick Start Guide](http://www.codeproject.com/Tips/648678/Embedding-Chrome-in-a-WPF-VB-NET-Application-using) (This guide is outdated, if someone has a newer one please add a link).