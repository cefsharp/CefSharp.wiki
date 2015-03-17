### Quick FAQ TOC

This FAQ has 10 items. It tries to showcase some cool CefSharp features and some of the most common gotcha's. 

For more hints see the growing list of issues labeled as [`faq-able!`](https://github.com/cefsharp/CefSharp/issues?q=label%3Afaq-able!)

* <a href="#CallJS">1. How do you call a Javascript method from .NET?</a>
* <a href="#CallJSWithResult">2. How do you call a Javascript method that return a result?</a>
* <a href="#Expose_dotNET">3. How do you expose a .NET class to Javascript?</a>
* <a href="#Runtime_dependencies">4. "Could not load file or assembly 'CefSharp.Core.dll' or one of its dependencies.</a>
* <a href="#Wpf_designer">5. Why does the Visual Studio WPF designer not work when I add a ChromiumWebBrowser to my app?</a>
* <a href="#Including_vcredist">6. How do I include the Visual Studio C++ 2012 redistributables on the target app?</a>
* <a href="#Override_dialogs">7. How do I override Javascript `window.alert` actions and similar?</a>
* <a href="#CefSharp_binaries">8. Where are the CefSharp3 binaries?</a>
* <a href="#XPSupport">9. Windows XP Support?</a>
* <a href="#BuildCef">10. How do I build the Chromium Embedded Framework from Source</a>
<a name="CallJS"/>
#### 1. How do you call a Javascript methods from .NET?

Simple code may look something like this:

```csharp
var script = string.Format("document.body.style.background = '{0}'", colors[color_index++]);
if (color_index >= colors.Length)
{
    color_index = 0;
}
        
webBrowser.ExecuteScriptAsync(script);
```

<a name="CallJSWithResult"/>
#### 2. How do you call a Javascript method that return a result?

If you need to evaluate code which returns a value, use the `Task<JavascriptResponse> EvaluateScriptAsync(string script, TimeSpan? timeout)` method. Javascript code is executed asynchronously and as such uses the .Net `Task` class to return a response, which contains error message, result and a success (bool) flag.

```csharp
// Get Document Height
var task = webBrowser.EvaluateScriptAsync("(function() { var body = document.body, html = document.documentElement; return  Math.max( body.scrollHeight, body.offsetHeight, html.clientHeight, html.scrollHeight, html.offsetHeight ); })();");

task.ContinueWith(t =>
{
    if (!t.IsFaulted)
    {
        var response = t.Result;
        EvaluateJavaScriptResult = response.Success ? (response.Result ?? "null") : response.Message;
    }
}, TaskScheduler.FromCurrentSynchronizationContext());
```

**Note** that only trivial values can be returned (like int, bool, string etc) - not a complex (user-defined) type which you have defined yourself. This is because there is no (easy) way to expose a random Javascript object to the .NET world, at least not today.  However, one possible technique is to turn the Javascript object you wish to return to your .NET code into a JSON string with the Javascript JSON.toStringify() method and return that string to your .NET code.  Then you can decode that string into a .NET object with something like JSON.net.  See this MSDN link for more information. (https://msdn.microsoft.com/en-us/library/ie/cc836459(v=vs.94).aspx)

<a name="Expose_dotNET"/>
#### 3. How do you expose a .NET class to Javascript?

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

// After your ChromiumWebBrowser has been created
browser.RegisterJsObject("bound", new BoundObject());
```

In the actual JS code, you would use the object like this:

```javascript
bound.myProperty; // use this syntax to access the property (only reading it works at the moment)  
bound.myMethod(); // use this to call the method.
```

_**Please note:** that the methods and properties are changed into Javascript-casing_, i.e. the first letter is downcased, to make its usage be more smooth together with the rest of your Javascript code.

_**JS Binding differences between CefSharp 1 and 3:**_
- Global `Cef.RegisterJsObject` has been removed, for now you have to bind using the method directly on `ChromiumWebBrowser`.
- Need to Register objects directly after Browser is created as there's no on the fly binding as yet
- Complex objects are supported for properties so you can now do `bound.subObject.myFunction()` and `bound.subObject.myProperty = 1`.
- Complex object support for functions is limited to trivial values (like int, bool, string etc)

<a name="Runtime_dependencies"/>
#### 4. Why do I get an error about "Could not load file or assembly 'CefSharp.Core.dll' or one of its dependencies. The specified module could not be found." when trying to run my CefSharp-based application? It compiles successfully, but does not run.

This is a common error which is caused by not all files being present in the output directory (bin\Debug or bin\Release, depending on which configuration you are running in Visual Studio). CefSharp.Core.dll is a .NET-based DLL which is dependent on other .dll files, which in turn depends further on other .dll and other files...

Here is a *possibly incomplete* listing of required files, explaining what they do:
- *libcef.dll* (The core Chromium DLL, which basically contains the web browser + the CEF embeddability interface which we depend on)
- *icudt.dll* (Unicode DLL for Chromium, must also be present)
- *CefSharp.BrowserSubprocess.exe* and *CefSharp.BrowserSubprocess.Core.dll* (managed .NET assemblies which contains the standalone CefSharp processes)
- *CefSharp.Core.dll* and *CefSharp.dll* (managed .NET assemblies which contains common CefSharp functionality)
- *CefSharp.WinForms.dll* OR *CefSharp.Wpf.dll* (depending on your project type)
- *VC2012 Redistributable Package* See FAQ #6 below (for running CefSharp on non developer machines)

**Note**: For CEF3 - the full list of optional dependencies can be obtained from [full CEF3 list here](https://github.com/cefsharp/cef-binary/blob/master/README.txt#L88) in the *cef-binary* repo

<a name="Wpf_designer"/>
#### 5. Why does the Visual Studio WPF designer not work when I add a ChromiumWebBrowser to my app?

This is unfortunate, and a consequence of the fact that CefSharp is written in C++ code which in turn references CEF DLL:s. That scenario isn't so well-supported by the Visual Studio designer. [This forum thread](https://groups.google.com/forum/#!topic/cefsharp/rGGXh6wAkCU) explains it a bit further and also gives a possible workaround. I think (unfortunately) that the easiest workaround is to just accept the fact that it's not easy to support and just live with it, but there are also other approaches if you really feel you need it.

<a name="Including_vcredist"/>
#### 6. How do I include the [Visual Studio C++ 2012 redistributables](http://support.microsoft.com/kb/2019667) on the target app?

CefSharp requires the VS C++ redistributables to run. You can either set the "Visual Studio C++" redistributables as pre-requisites of the installer (i.e. ClickOnce) or by copying over to your project the contents of this folder:

    C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\redist\x86\Microsoft.VC110.CRT

With the 2nd approach you won't need to install the prerequisite "Visual C++ 2012 Runtime Files" to your client. For the time being the plan is to stay on VC2012 for official CefSharp binary releases. We might switch to VC2015 when feasible. If you build your own from source what you deploy of course has to match your build environment.

**Note** When building from source make sure you compile in `Release` mode when deploying to machines that don't have `Visual Studio` installed. `Visual C++` uses a different set of run-time libraries for Debug and Release builds. The `Debug` run-time libraries are only installed with `Visual Studio`. If you use the official `Nuget packages` they're already built in `Release` mode and you can subsequently build your app in debug mode as only the `Visual C++` projects need to be compiled in `Release` mode.

<a name="Override_dialogs"/>
#### 7. How do I override Javascript `window.alert` actions and similar?

The `ChromiumWebBrowser` controls provide a property called `JsDialogHandler`. This property can be set to a class of yours, which can be used to override the behavior of these dialogs.

<a name="CefSharp_binaries"/>
#### 8. Where are the CefSharp3 binaries?

CefSharp3 is released as `Nuget` packages. Please see https://github.com/cefsharp/CefSharp/blob/master/README.md#nuget-packages for the latest stable and pre-release versions.

For a very simple example projects using the NuGet packages, see the [CefSharp.MinimalExample](https://github.com/cefsharp/CefSharp.MinimalExample) repository. Clone it/download the source if you want a really small and simple example of how CefSharp3 can be used.

_**Please Note:** Platform Target<br> 
You *must* select either `x86` or `x64` when using these packages. If you select `AnyCPU` the NuGet magic won't work currently._ See [steps to configure your solution here](https://github.com/cefsharp/CefSharp/issues/576#issuecomment-61926661).

<a name="XPSupport"/>
#### 9. Windows XP Support

We no longer officially support `Windows XP`. That being said `CefSharp` should work in most cases
- Please make sure you've got the latest service pack and patches are applied
- Make sure the correct `Visual C++ Redistributable` version is installed.
- Disable GPU Acceleration (see https://github.com/cefsharp/CefSharp/issues/627#issuecomment-64232089)
- Make sure your building in `Release` mode.
- Look in the `Debug.log` file in your bin directory (increasing logging verbosity maybe required see https://github.com/cefsharp/CefSharp/blob/master/CefSharp.Example/CefExample.cs#L22)
- Upgrade to the latest GPU Drivers if you haven't already.

Please investigate the issue in it's entirety before posting when related to `Windows XP`. (Search through old issues on GitHub and the Google Group as someone may have already resolved the same issue). 

<a name="BuildCef">
#### 10\. How do I build the Chromium Embedded Framework from Source

Requirements :
- [Depot Tools](http://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up)
- Visual Studio 2013 Community or Professional
- Windows 8.1 SDK
- Lots of Drive Space and Memory!
- and last but not least a lot of time on your hand 

Once Depot Tools is installed, you should be ready to run the Git Automated Workflow.

The downloading/building of cef is very much automated but generating the vs 2013 project files is a manual process.

1. To begin the process of downloading and building cef, create a directory on a drive of your computer ( c:\cefsource for example in these instructions), download the [automate.git.py script] (https://bitbucket.org/chromiumembedded/cef/raw/master/tools/automate/automate-git.py) and save it to c:\cefsource
2. Open a dos command prompt ( run as administrator ) and go to the cefsource directory
   cd c:\cefsource
   SET some GYP environment variables by typing

   set GYP_GENERATORS=ninja,msvs-ninja
   set GYP_MSVS_VERSION=2013

You are now ready to run the cef automated git workflow

At your command prompt, type ( note that python was automatically installed when you installed Depot Tools ) : 

python automate-git.py --download-dir=/source

this will run the automate-git.py script and start downloading the sources needed to build cef into a source folder of your c:\cefsource folder.
The version of cef that will be downloaded is the Dev Channel (trunk)

If you need to download a different branch of cef, use :

python automate-git.py --download-dir=/source --branch=branch_number_here

Note that this script will also download the corresponding version of chromium which is needed to rebuild cef from source.

This script will run for a long time ( hours ) and when it is done you will find the chromium and cef sources in your c:\cefsources folder, binary distributions of cef in C:\crsource\chromium\src\cef\binary_distrib

You can patch cef if you would like, by dropping patches in the C:\crsource\chromium\src\cef\patch\patches
and editing C:\crsource\chromium\src\cef\patch\patch.cfg

#####To generate Visual Studio 2013 project files 
at your command prompt : cd C:\cefsources\chromium\src\cef

and run the cef_create_projects.bat batch file

when that batch file has finished running, you will find the Visual Studio 2013 solution cef.sln under
C:\cefsources\chromium\src\cef



