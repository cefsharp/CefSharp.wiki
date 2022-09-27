For those targeting MS .Net 4.5.2, .Net 4.6.x, .Net 4.7.x and .Net 4.8

### 1.0 Install Nuget Packages

Install one of the following via the `Nuget Package Manager` from within Visual Studio
- [![CefSharp.WinForms](http://img.shields.io/nuget/v/CefSharp.WinForms.svg?style=flat&label=WinForms)](http://www.nuget.org/packages/CefSharp.WinForms/)
- [![CefSharp.Wpf](http://img.shields.io/nuget/v/CefSharp.Wpf.svg?style=flat&label=Wpf)](http://www.nuget.org/packages/CefSharp.Wpf/)
- [![CefSharp.OffScreen](http://img.shields.io/nuget/v/CefSharp.OffScreen.svg?style=flat&label=OffScreen)](http://www.nuget.org/packages/CefSharp.OffScreen/)

### 2.0 AnyCPU (Optional)

- When targeting `AnyCPU` with `Prefer32bit = true` then no further action is required. Your application is `32bit` and will include the `32bit` binaries/resources.
- When targeting `AnyCPU` please see https://github.com/cefsharp/CefSharp/issues/1714. The `MinimalExample` demos `AnyCPU` support and can be used as a reference.

### 3.0 Read the Docs

- Review the [Post Installation](https://github.com/cefsharp/CefSharp/blob/master/NuGet/Readme.txt#L7) steps in the `Readme.txt` file that's opened in `Visual Studio` upon installation.
- Review the [Release Notes](https://github.com/cefsharp/CefSharp/releases) for the version you just installed, a list of `Known Issues` for the problems we're currently aware of.
- Check out the [API Doc](http://cefsharp.github.io/api/), it's version specific, make sure you pick the correct version.

### 4.0 Add app.manifest to your application

Add an [app.manifest](https://learn.microsoft.com/en-us/windows/win32/sbscs/application-manifests) to your exe if you don't already have one, it's required for Windows 10 compatibility, GPU Acceleration, HighDPI support and tooltips. See https://learn.microsoft.com/en-us/windows/win32/w8cookbook/windows-version-check#declaring-windows-10-compatibility-with-an-app-manifest

```xml
<!-- example.exe.manifest -->
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1" xmlns:asmv3="urn:schemas-microsoft-com:asm.v3">
    <assemblyIdentity
        type="win32"
        name="Contoso.ExampleApplication.ExampleBinary"
        version="1.2.3.4"
        processorArchitecture="x86"
    />
    <description>Contoso Example Application</description>
    <compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1">
        <application>
            <!-- Windows 10 -->
            <supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}"/> <!-- * ADD THIS LINE * -->
            <!-- Windows 8.1 -->
            <supportedOS Id="{1f676c76-80e1-4239-95bb-83d0f6d0da78}"/>
            <!-- Windows 8 -->
            <supportedOS Id="{4a2f28e3-53b9-4441-ba9c-d69d4a4a6e38}"/>
            <!-- Windows 7 -->
            <supportedOS Id="{35138b9a-5d96-4fbd-8e2d-a2440225f93a}"/>
            <!-- Windows Vista -->
            <supportedOS Id="{e2011457-1546-43c5-a5fe-008deee3d3f0}"/> 
        </application>
    </compatibility>
</assembly>
```

The https://github.com/cefsharp/CefSharp.MinimalExample project contains an example app.manifest file in the root of the WPF/WinForms/OffScreen examples. 

### 5.0 Add ChromiumWebBrowser to your application.

<table>
<tr>
<td>Implementation</td>
<td>Example</td>
</tr>
<tr>
<td>WPF</td>
<td>   
For WPF use CefSharp.Wpf.ChromiumWebBrowser

```xaml
<!-- Add a xmlns:wpf="clr-namespace:CefSharp.Wpf;assembly=CefSharp.Wpf" attribute to your parent control -->
<!-- Create a new instance in code or in `xaml` -->
<Border Grid.Row="1" BorderBrush="Gray" BorderThickness="0,1">
    <wpf:ChromiumWebBrowser x:Name="Browser" Address="www.google.com"/>
</Border>
```
</td>
</tr>
<tr>
<td>WinForms</td>
<td>   
For WinForms use CefSharp.WinForms.ChromiumWebBrowser

```c#
using CefSharp;
using CefSharp.WinForms;
//Create a new instance in code or add via the designer
var browser = new ChromiumWebBrowser("www.google.com");
parent.Controls.Add(browser);

//Load a different url
browser.LoadUrl("https://github.com");
```
</td>
</tr>
<tr>
<td>OffScreen</td>
<td>   
For OffScreen use CefSharp.OffScreen.ChromiumWebBrowser

```c#
using CefSharp;
using CefSharp.OffScreen;
//Create a new instance in code
var browser = new ChromiumWebBrowser("www.google.com");

//Load a different url
browser.LoadUrl("https://github.com");
```
</td>
</tr>
</table>
    
### 5.1 Execute some JavaScript (optional)

```c#
// Add usage statement to access additional functionality
// e.g. EvaluateScriptAsync
using CefSharp;
var response = await browser.EvaluateScriptAsync("1 + 1");
if(response.Success)
{
    var result = response.Result;
}
```