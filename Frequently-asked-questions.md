### Quick FAQ TOC

* <a href="#Call_JS">1. How do you call Javascript methods from .NET?</a>
* <a href="#Expose_dotNET">2. How do you expose a .NET class to Javascript?</a>
* <a href="#Runtime_dependencies">3. "Could not load file or assembly 'CefSharp.dll' or one of its dependencies.</a>
* <a href="#Wpf_designer">4. Why does the Visual Studio WPF designer not work when I add a WebView to my app?</a>
* <a href="#Including_vcredist">5. How do I include the Visual Studio C++ 2012 redistributables on the target app?</a>
* <a href="#Override_dialogs">6. How do I override Javascript `window.alert` actions and similar?</a>
* <a href="#CefSharp_binaries">7. Where are the CefSharp3 binaries?</a>


<a name="Call_JS">
#### 1. How do you call Javascript methods from .NET?

Like this (taken from [this class](https://github.com/cefsharp/CefSharp/blob/CefSharp1/CefSharp.Example/ExamplePresenter.cs)):

```csharp
private void OnWebViewTestExecuteScriptActivated(object sender, EventArgs e)
{
    var script = String.Format("document.body.style.background = '{0}'",
                                       colors[color_index++]);
    if (color_index >= colors.Length)
    {
        color_index = 0;
    }
        
    webView.ExecuteScript(script);
}
```

If you need to evaluate code which returns a value, use the `EvaluateScript()` method instead. Note that only trivial values can be returned that way (like int, bool, string etc) - not a complex (user-defined) type which you have defined yourself. This is because there is no (easy) way to expose a random Javascript object to the .NET world, at least not today.
    

<a name="Expose_dotNET">
#### 2. How do you expose a .NET class to Javascript?

Like this:

```csharp
public class BoundObject
{
    public string MyProperty { get; set; }
    public void MyMethod()
    {
        // Do something really cool here.
    }
}

// ...

// Somewhere else, where you set up CefSharp:
CEF.RegisterJsObject("bound", new BoundObject());
```

This will make this object available to all `WebView` instances in your application. If you instead want to make it available to only one specific view, use the `WebView.RegisterJsObject()` method instead.

In the actual JS code, you would use the object like this:

```javascript
window.bound.myProperty; // use this syntax to access the property (only reading it works at the moment)  
window.bound.myMethod(); // use this to call the method.
```

_**Please note:** that the methods and properties are changed into Javascript-casing_, i.e. the first letter is downcased, to make its usage be more smooth together with the rest of your Javascript code.

_**Please note 2:** For the `master` branch aka CefSharp3 this is still Work in Progress_, see the [#310] PR for latest status. So until this is ready as a binary release either take source of the WIP branch for a spin, or fall back to latest 1.25.x release.

<a name="Runtime_dependencies">
#### 3. Why do I get an error about "Could not load file or assembly 'CefSharp.dll' or one of its dependencies. The specified module could not be found." when trying to run my CefSharp-based application? It compiles successfully, but does not run.

This is a common error which is caused by not all files being present in the output directory (bin\Debug or bin\Release, depending on which configuration you are running in Visual Studio). CefSharp.dll is a .NET-based DLL which is dependent on other .dll files, which in turn depends further on other .dll and other files...

Here is a listing of the minimum required files:
- *libcef.dll* (The core Chromium DLL, which basically contains the web browser + the CEF embeddability interface which we depend on)
- *icudt.dll* (Unicode DLL for Chromium, must also be present)
- *CefSharp.dll* (managed .NET assembly which contains the core CefSharp functionality)
- *CefSharp.WinForms.dll* OR *CefSharp.WPF.dll* (depending on your project type)
- *VC2012 Redistributable Package* See FAQ #5 below (for running CefSharp on non developer machines)

You then need to initialize CEF with "PackLoadingDisabled = true", using code similar to the following:

```csharp
var settings = new CefSharp.Settings
{
    PackLoadingDisabled = true,
};

if (CEF.Initialize(settings))
{
    // TODO: Set up your WebView here.
}
```

This means that the Chrome Developer Tools will be unavailable, which is normally OK for a production-mode application but not quite what you want when developing (web) applications. To make the Chrome dev tools work, add the following files also to the output:
- *devtools_resources.pak*
- *locales* directory. (Must contain en-US.pak at minimum)

The following files are optional and are used for audio, video, and WebGL (with CEF1):
- *avcodec-54.dll*
- *avformat-54.dll*
- *avutil-51.dll*
- *libEGL.dll*
- *libGLESv2.dll*

**Note**: For CEF3 - the list has changed. See the [full CEF3 list here](https://github.com/cefsharp/cef-binary/blob/master/cef_binary_3.y.z_windows32/README.txt#L65) in the *cef-binary* repo

If WebGL is not enabled automatically, place the following files from the CEF Binary Release, in the Release/Debug directory:
- *d3dcompiler_43.dll*
- *d3dcompiler_46.dll*

<a name="Wpf_designer">
#### 4. Why does the Visual Studio WPF designer not work when I add a WebView to my app?

This is unfortunate, and a consequence of the fact that CefSharp is written in C++ code which in turn references CEF DLL:s. That scenario isn't so well-supported by the Visual Studio designer. [This forum thread](https://groups.google.com/forum/#!topic/cefsharp/rGGXh6wAkCU) explains it a bit further and also gives a possible workaround. I think (unfortunately) that the easiest workaround is to just accept the fact that it's not easy to support and just live with it, but there are also other approaches if you really feel you need it.

<a name="Including_vcredist">
#### 5. How do I include the [Visual Studio C++ 2012 redistributables](http://support.microsoft.com/kb/2019667) on the target app?

CefSharp requires the VS C++ redistributables to run. You can either set the "Visual Studio C++" redistributables as pre-requisites of the installer (i.e. ClickOnce) or by copying over to your project the contents of this folder:

    C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\redist\x86\Microsoft.VC110.CRT

With the 2nd approach you won't need to install the prerequisite "Visual C++ 2012 Runtime Files" to your client. For the time being the plan is to stay on VC2012 for official CefSharp binary releases. We might switch to 2114/15 when feasible. If you build your own from source what you deploy of course has to match your build environment.

<a name="Override_dialogs">
#### 6. How do I override Javascript `window.alert` actions and similar?

As far as CefSharp1 is concerned, the WebView controls provide a property called `JsDialogHandler`. This property can be set to a class of yours, which can be used to override the behavior of these dialogs.

<a name="CefSharp_binaries">
#### 7. Where are the CefSharp3 binaries?

CefSharp3 is currently considered a "beta version"; it works reasonably well (especially for WPF), but there are issues and unimplemented features. Having that said, for many use cases it works now already. If you want to give it a try, the best way is to use [this NuGet package](http://packages.nuget.org/packages/CefSharp.Wpf). Make sure you enable the "Include Prereleases" in your NuGet settings, otherwise you'll get CefSharp1 instead.

For a very simple example project using this NuGet package, see the [CefSharp.MinimalExample](https://github.com/cefsharp/CefSharp.MinimalExample) repository. Clone it/download the source if you want a really small and simple example of how CefSharp3 can be used. (Only WPF at the moment, unfortunately.)