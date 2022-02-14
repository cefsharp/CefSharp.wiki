To get started with `CefSharp` checkout the [CefSharp.MinimalExample](https://github.com/cefsharp/CefSharp.MinimalExample) project here on `GitHub`. The project contains basic working examples of the [WinForms](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.WinForms), [WPF](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.Wpf) and [OffScreen](https://github.com/cefsharp/CefSharp.MinimalExample/tree/master/CefSharp.MinimalExample.OffScreen) versions. 

* The [General Usage Guide](https://github.com/cefsharp/CefSharp/wiki/General-Usage) has details on many of the features currently available. If you're curious about how to do something, check here first.
  * [Need to Know/Limitations](https://github.com/cefsharp/CefSharp/wiki/General-Usage#need-to-knowlimitations) has a list of important information
* [[Output files description table (Redistribution)]] - List of files to be included in your app 
* [[Frequently Asked Questions]] - Common issues such as JS integration, errors, etc
* [[Trouble Shooting]] - Common issues such as freezing, graphics/rendering issues, etc

## Installation (MS .Net 4.5.2, .Net 4.6.x, .Net 4.7.x and .Net 4.8)
- Install one of the following via the `Nuget Package Manager` from within `Visual Studio`
  - [![CefSharp.WinForms](http://img.shields.io/nuget/v/CefSharp.WinForms.svg?style=flat&label=WinForms)](http://www.nuget.org/packages/CefSharp.WinForms/)
  - [![CefSharp.Wpf](http://img.shields.io/nuget/v/CefSharp.Wpf.svg?style=flat&label=Wpf)](http://www.nuget.org/packages/CefSharp.Wpf/)
  - [![CefSharp.OffScreen](http://img.shields.io/nuget/v/CefSharp.OffScreen.svg?style=flat&label=OffScreen)](http://www.nuget.org/packages/CefSharp.OffScreen/)

- Review the [Post Installation](https://github.com/cefsharp/CefSharp/blob/master/NuGet/Readme.txt#L7) steps in the `Readme.txt` file that's opened in `Visual Studio` upon installation.
- Review the [Release Notes](https://github.com/cefsharp/CefSharp/releases) for the version you just installed, a list of `Known Issues` for the problems we're currently aware of.
- Check out the [API Doc](http://cefsharp.github.io/api/), it's version specific, make sure you pick the correct version.
- When targeting `AnyCPU` with `Prefer32bit = true` then no further action is required. Your application is `32bit` and will include the `32bit` binaries/resources.
- When targeting `AnyCPU` please see https://github.com/cefsharp/CefSharp/issues/1714. The `MinimalExample` demos `AnyCPU` support and can be used as a reference.
- For architecture specific builds then set your **PlatformTarget** to `x86` or `x64`. 

## Installation (MS .Net Core 3.1/.Net 5.0/.Net 6.0)
- Install one of the following via the `Nuget Package Manager` from within `Visual Studio`
  - [![CefSharp.WinForms.NETCore](http://img.shields.io/nuget/v/CefSharp.WinForms.NETCore.svg?style=flat&label=CefSharp.WinForms.NETCore)](http://www.nuget.org/packages/CefSharp.WinForms.NETCore/)
  - [![CefSharp.Wpf.NETCore](http://img.shields.io/nuget/v/CefSharp.Wpf.NETCore.svg?style=flat&label=CefSharp.Wpf.NETCore)](http://www.nuget.org/packages/CefSharp.Wpf.NETCore/)
  - [![CefSharp.OffScreen.NETCore](http://img.shields.io/nuget/v/CefSharp.OffScreen.NETCore.svg?style=flat&label=CefSharp.OffScreen.NETCore)](http://www.nuget.org/packages/CefSharp.OffScreen.NETCore/)

- Review the [Post Installation](https://github.com/cefsharp/CefSharp/blob/master/NuGet/PackageReference/Readme.txt#L7) steps in the `Readme.txt` file that's opened in `Visual Studio` upon installation.
- Review the [Release Notes](https://github.com/cefsharp/CefSharp/releases) for the version you just installed, a list of `Known Issues` for the problems we're currently aware of.
- Check out the [API Doc](http://cefsharp.github.io/api/), it's version specific, make sure you pick the correct version.

## Code Examples

- Add a new instance of the browser
  - For **WPF** use **CefSharp.Wpf.ChromiumWebBrowser**
    ```xaml
    <!-- Add a xmlns:wpf="clr-namespace:CefSharp.Wpf;assembly=CefSharp.Wpf" attribute to your parent control -->
    <!-- Create a new instance in code or in `xaml` -->
    <Border Grid.Row="1" BorderBrush="Gray" BorderThickness="0,1">
        <wpf:ChromiumWebBrowser x:Name="Browser" Address="www.google.com"/>
    </Border>
    ```
  - For **WinForms** use  **CefSharp.WinForms.ChromiumWebBrowser**
    ```c#
    using CefSharp.WinForms;
    //Create a new instance in code or add via the designer
    var browser = new ChromiumWebBrowser("www.google.com");
    parent.Controls.Add(browser);

    //Load a different url
    browser.LoadUrl("https://github.com");
    ```
  - For **OffScreen** use **CefSharp.OffScreen.ChromiumWebBrowser**
    ```c#
    using CefSharp.OffScreen;
    //Create a new instance in code
    var browser = new ChromiumWebBrowser("www.google.com");

    //Load a different url
    browser.LoadUrl("https://github.com");
    ```
TODO: Improve formatting, anyone with a `GitHub` account can help improve this wiki. Please help out!


---
### Third-Party Articles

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