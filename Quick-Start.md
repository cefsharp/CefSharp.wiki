`CefSharp` is distributed as `Nuget` packages which can get installed in `Visual Studio` via the `Nuget Package Manager`. `CefSharp` is `Windows` only (a limitation of `VC++` which `CefSharp` is built with).

To get started with `CefSharp` checkout the [CefSharp.MinimalExample](https://github.com/cefsharp/CefSharp.MinimalExample). There are basic working examples of the [WinForms](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.WinForms), [WPF](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.Wpf) and [OffScreen](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.OffScreen) versions (`c# only`). 

The [General Usage Guide](https://github.com/cefsharp/CefSharp/wiki/General-Usage) has details on many of the features currently available and is updated fairly regularly.

### Nuget Packages
- [![CefSharp.WinForms](http://img.shields.io/nuget/v/CefSharp.WinForms.svg?style=flat&label=WinForms)](http://www.nuget.org/packages/CefSharp.WinForms/)
- [![CefSharp.Wpf](http://img.shields.io/nuget/v/CefSharp.Wpf.svg?style=flat&label=Wpf)](http://www.nuget.org/packages/CefSharp.Wpf/)
- [![CefSharp.OffScreen](http://img.shields.io/nuget/v/CefSharp.OffScreen.svg?style=flat&label=OffScreen)](http://www.nuget.org/packages/CefSharp.OffScreen/)


### AnyCPU Support
For details on using `CefSharp` and targeting `AnyCPU` please see https://github.com/cefsharp/CefSharp/issues/1714 
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpu
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpuprefer32bit
- https://github.com/cefsharp/CefSharp.MinimalExample/tree/demo/anycpucopyfiles
For `x86` or x64` set your **Solution Target** architecture to `x86` or `x64`, just changing the project target is currently not enough (See https://msdn.microsoft.com/en-us/library/ms185328.aspx#Anchor_0 for details).


---
The following articles are rather outdated, they are listed here for historic reference only. 

#### WinForms C# ####

* [How to use CefSharp in a Winforms application](http://ourcodeworld.com/articles/read/173/how-to-use-cefsharp-chromium-embedded-framework-csharp-in-a-winforms-application) - Note that `AnyCPU` is now supported see https://github.com/cefsharp/CefSharp/issues/1714
* [Embedded UI Guide](http://www.codeproject.com/Articles/990346/Using-HTML-as-UI-Elements-in-a-WinForms-Applicatio)
* [Embedding Chrome in your C# App using CefSharp](http://www.codeproject.com/Articles/1058700/Embedding-Chrome-in-your-Csharp-App-using-CefSharp) (Make sure you use the Nuget packages, don't follow the copy assemblies yourself option).
* [If You Like It, Put a HTML5 UI on It](http://www.codeguru.com/columns/dotnet/if-you-like-it-put-an-html5-ui-on-it.html)


#### WinForms VB.Net ####

* [Embedded UI Guide](http://thechriskent.com/2014/08/18/embedded-chromium-in-winforms/)

#### WPF C# ####

* [Quick Start Guide](http://www.codeproject.com/Articles/881315/Display-HTML-in-WPF-and-CefSharp-Tutorial-Part)

#### WPF VB.Net ####

* [Quick Start Guide](http://www.codeproject.com/Tips/648678/Embedding-Chrome-in-a-WPF-VB-NET-Application-using) (This guide is outdated, if someone has a newer one please add a link).