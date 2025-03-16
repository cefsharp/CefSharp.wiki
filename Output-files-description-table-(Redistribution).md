List of CEF/CefSharp required and optional resources. The Nuget packages copy both the required and optional files to your bin directory by default.
<br/>
It's **important** to note that whilst some of these files are officially classed as optional specific features won't run without them. It is recommended to redistribute all files with your application to avoid potential problems.
Occasionally CEF makes a change and this table becomes out of date, see [CEF README.redistrib.txt](https://github.com/chromiumembedded/cef/blob/master/tools/distrib/win/README.redistrib.txt) for the official reference.
<br/>
<br/>
<table>
  <tr>
    <td colspan="4">
      <b>CefSharp Required Resources</b>
      <br/>
      The following are required by CefSharp.
    </td>
  </tr>
  <tr>
    <th>Filename</th>
    <th>Required</th>
    <th>Description</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>CefSharp.BrowserSubprocess.dll</td>
    <td><b>Yes*</b></td>
    <td>
      <strong>*Only</strong> when using the <strong>CefSharp.WinForms.NETCore/CefSharp.Wpf.NETCore/CefSharp.OffScreen.NETCore</strong> packages this file is <strong>required</strong>.<br/>
      Browser SubProcess dll</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.BrowserSubprocess.exe</td>
    <td><b>Yes</b></td>
    <td>Browser SubProcess executable</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.BrowserSubprocess.Core.dll</td>
    <td><b>Yes</b></td>
    <td>Browser SubProcess core dll</td>
    <td>All</td>
  </tr>
  <tr>
    <td>Ijwhost.dll</td>
    <td><b>Yes*</b></td>
    <td>
      <strong>*Only</strong> when using the <strong>CefSharp.WinForms.NETCore/CefSharp.Wpf.NETCore/CefSharp.OffScreen.NETCore</strong> packages this file is <strong>required</strong>.<br/>
      To support C++/CLI libraries in .NET Core, ijwhost was created as a shim for finding and loading the runtime. All C++/CLI libraries are linked to this shim, such that ijwhost.dll is found/loaded when the C++/CLI library is loaded.
    </td>
    <td>&gt;= 87.1.x</td>
  </tr>
  <tr>
    <td>CefSharp.Core.Runtime.dll</td>
    <td><b>Yes</b></td>
    <td>Architecture specific (x86/x64/ARM64) C++/CLI library for CefSharp</td>
    <td>&gt;= 87.1.x</td>
  </tr>
  <tr>
    <td>CefSharp.Core.dll</td>
    <td><b>Yes</b></td>
    <td>Core library for CefSharp</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.dll</td>
    <td><b>Yes</b></td>
    <td>Core library for CefSharp</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.Wpf.dll</td>
    <td>&nbsp;</td>
    <td><b>Required</b> if you installed the CefSharp.Wpf Nuget package</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.WinForms.dll</td>
    <td>&nbsp;</td>
    <td><b>Required</b> if you installed the CefSharp.WinForms Nuget package</td>
    <td>All</td>
  </tr>
  <tr>
    <td>CefSharp.OffScreen.dll</td>
    <td>&nbsp;</td>
    <td><b>Required</b> if you installed the CefSharp.OffScreen Nuget package</td>
    <td>All</td>
  </tr>
  <tr>
    <td colspan="4">
      <b>CEF/Chromium Required Resources:</b>
      <br/>
      The following components are required. CEF will not function without them.
    </td>
  </tr>
  <tr>
    <th>Filename</th>
    <th>Required</th>
    <th>Description</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>libcef.dll</td>
    <td><b>Yes</b></td>
    <td>CEF core library</td>
    <td>All</td>
  </tr>
  <tr>
    <td>chrome_elf.dll</td>
    <td><b>Yes</b></td>
    <td>Crash reporting library</td>
    <td>All</td>
  </tr>
  <tr>
    <td>icudtl.dat</td>
    <td><b>Yes</b></td>
    <td>Unicode support data</td>
    <td>All</td>
  </tr>
  <tr>
    <td>v8_context_snapshot.bin</td>
    <td><b>Yes</b></td>
    <td>V8 snapshot data.</td>
    <td>All</td>
  </tr>
  <tr>
    <td colspan="4">
      <b>CEF Optional resources:</b>
      <br/>
      The following components are optional. If they are missing CEF will continue to run but any
      related functionality may become broken or disabled.
    </td>
  </tr>
  <tr>
    <th>Filename</th>
    <th>Required</th>
    <th>Description</th>
    <th>Version</th>
  </tr>
  <tr>
    <td>locales\*.pak</td>
    <td>No</td>
    <td>
      Locales**
      <br/>
      Locale file loading can be disabled completely using CefSettings.PackLoadingDisabled. The locales directory path can be customized using CefSettings.LocalesDirPath.
      <br/>
      Directory containing localized resources used by CEF, Chromium and Blink. A .pak file is loaded from this directory based on the CefSettings.Locale value. Only configured locales need to be distributed. If no locale is configured the default locale of "en-US" will be used. Without these files arbitrary Web components may display incorrectly.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>resources.pak</td>
    <td>No</td>
    <td rowspan="3">These files contain non-localized resources used by CEF, Chromium and Blink. Without these files arbitrary Web components may display incorrectly.
    </td>
    <td>&gt;= 90.6.x</td>
  </tr>
  <tr>
    <td>chrome_100_percent.pak</td>
    <td>No</td>
    <td>&gt;= 90.6.x</td>
  </tr>
  <tr>
    <td>chrome_200_percent.pak</td>
    <td>No</td>
    <td>&gt;= 90.6.x</td>
  </tr>
  <tr>
    <td>d3dcompiler_47.dll</td>
    <td>No</td>
    <td>
      <strong>Direct3D</strong> support.
      <br/>
      Support for GPU accelerated rendering of HTML5 content like 2D canvas, 3D CSS
      and WebGL. Without this file the aforementioned capabilities may fail when GPU
      acceleration is enabled (default in most cases). Use of this bundled version
      is recommended instead of relying on the possibly old and untested system
      installed version.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>libEGL.dll</td>
    <td>No</td>
    <td rowspan="2">
      <strong>ANGLE</strong> support
      <br/>
      Support for rendering of HTML5 content like 2D canvas, 3D CSS and WebGL.
      Without these files the aforementioned capabilities may fail.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>libGLESv2.dll</td>
    <td>No</td>
    <td>All</td>
  </tr>
  <tr>
    <td>vk_swiftshader.dll</td>
    <td>No</td>
    <td rowspan="3">
      <strong>SwANGLE</strong> support
      <br/>
      Support for software rendering of HTML5 content like 2D canvas, 3D CSS and
      WebGL using SwiftShader's Vulkan library as ANGLE's Vulkan backend. Without
      these files the aforementioned capabilities may fail when GPU acceleration is
      disabled or unavailable.
    </td>
    <td>&gt;=94.4.50</td>
  </tr>
  <tr>
    <td>vk_swiftshader_icd.json</td>
    <td>No</td>
    <td>&gt;=94.4.50</td>
  </tr>
  <tr>
    <td>vulkan-1.dll</td>
    <td>No</td>
    <td>&gt;=94.4.50</td>
  </tr>
  <tr>
    <td colspan="4">
      <b>CEF Deprecated resources:</b>
      <br/>
      The following components were included in older version and are <strong>no longer distributed</strong> with the runtime.
    </td>
  </tr>
  <tr>
    <th>Filename</th>
    <th>Required</th>
    <th>Description</th>
    <th>Version</th>
  </tr>
  <tr>
    <td><del>snapshot_blob.bin</del></td>
    <td><del>Yes</del></td>
    <td>
      V8 snapshot data.
      <ul>
        <li>Version v133.4.x and above this file has been removed.</li>
        <li>Version v132.3.x and below the file is <b>required</b>.</li>
      </ul>
    </td>
    <td><= 132.3.x</td>
  </tr>
  <tr>
    <td><del>natives_blob.bin</del></td>
    <td><del>Yes</del></td>
    <td>
      V8 snapshot data.
      <ul>
        <li>Version 81.3.x and above the <b>natives_blob.bin</b> file has been removed (<a href="https://github.com/cefsharp/CefSharp/issues/3057">#3057</a>).</li>
        <li>Version 79.1.x and below the file is <b>required</b>.</li>
      </ul>
    </td>
    <td><= 79.1.x</td>
  </tr>
  <tr>
    <td><del>swiftshader\libEGL.dll</del></td>
    <td><del>No</del></td>
    <td rowspan="2">
      <strong>SwiftShader</strong> support
      <br/>
      Deprecated support for software rendering using SwiftShader's GL libraries.
      Used as an alternative to SwANGLE when the `--use-gl=swiftshader-webgl`
      command-line flag is specified.
      <ul>
        <li>Version 102.0.x and above the <b>swiftshader</b> folder has been removed (<a href="https://github.com/cefsharp/CefSharp/issues/4085">#4085</a>).</li>
        <li>Version 101.0.180 and below the folder is optional.</li>
      </ul>
    </td>
    <td>&lt;= 101.0.180</td>
  </tr>
  <tr>
    <td><del>swiftshader\libGLESv2.dll</del></td>
    <td><del>No</del></td>
    <td>&lt;= 101.0.180</td>
  </tr>
  <tr>
    <td><del>cef.pak</del></td>
    <td><del>No</del></td>
    <td rowspan="3">
      <strong>These file has been replaced by resources.pak, chrome_100_percent.pak and chrome_200_percent.pak in versions 90.6.50 and above</strong>
      <br/>
      These files contain non-localized resources used by CEF, Chromium and Blink. Without these files arbitrary Web components may display incorrectly.
    </td>
    <td>&lt;= 89.0.x</td>
  </tr>
  <tr>
    <td><del>cef_100_percent.pak</del></td>
    <td><del>No</del></td>
    <td>&lt;= 89.0.x</td>
  </tr>
  <tr>
    <td><del>cef_200_percent.pak</del></td>
    <td><del>No</del></td>
    <td>&lt;= 89.0.x</td>
  </tr>
  <tr>
    <td><del>cef_extensions.pak</del></td>
    <td><del>No</del></td>
    <td>
      <strong>This file has been replaced by resources.pak in versions 90.6.50 and above</strong>
      <br/>
      This file contains non-localized resources required for extension loading.
      Pass the `--disable-extensions` command-line flag to disable use of this
      file. Without this file components that depend on the extension system,
      such as the PDF viewer, will not function.
    </td>
    <td>&lt;= 89.0.x</td>
  </tr>
  <tr>
    <td><del>devtools_resources.pak</del></td>
    <td><del>No</del></td>
    <td>
      <strong>This file has been replaced by resources.pak in versions 90.6.50 and above</strong>
      <br/>    
      This file contains non-localized resources required for Chrome Developer
      Tools. Without this file Chrome Developer Tools will not function.
    </td>
    <td>&lt;= 89.0.x</td>
  </tr>
</table>

This list might be out of date or incomplete, for further reference see:
- [CEF Redistribution Readme](https://bitbucket.org/chromiumembedded/cef/src/aefb5ccce879f308f0bcc3ac719c86defe2f9715/tools/distrib/win/README.redistrib.txt?at=master)
- [CefSharp DependencyChecker source](https://github.com/cefsharp/CefSharp/blob/master/CefSharp/DependencyChecker.cs)

### NOTE:
- Scrollbars will be red without `cef_100_percent.pak` or `cef_200_percent.pak` (depending on your `DPI`). If you disable pak loading you will also have the same problem. 
- ** Locales are conditionally required, features like context menus will show empty items without them. Fonts may show smaller than they should. The `CEF` documentation on the subject states: Without these files arbitrary Web components may display incorrectly.

## Visual C++
See [Requirements](#Requirements) section below for a detailed table of requirements.

For the `CefSharp.WinForms/CefSharp.Wpf/CefSharp.OffScreen` packages you will need [Visual C++ Redistributable Packages for Visual Studio 2019](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0), for the `CefSharp.WinForms.NETCore/CefSharp.Wpf.NETCore/CefSharp.OffScreen.NETCore` packages you will need [Visual C++ Redistribution Packages for Visual Studio 2019](https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0).

`VC++` is distributed in both `x86` and `x64` variants, make sure you install the version matching your target architecture. (i.e. when targeting x86, x86 redistributable/runtime packages are needed).

## .Net Framework

See [Requirements](#Requirements) section below.

## Requirements
`VC++` and `.Net Core 3.1/Net 5.0` are distributed in both `x86` and `x64` variants, make sure you install the version matching your target architecture. (i.e. when targeting x86, x86 redistributable/runtime packages are needed). If you are using an older version of CefSharp, then refer to the [Release Branches](https://github.com/cefsharp/CefSharp#release-branches) section of the homepage to determine the version required.

<table>
  <tr>
    <td colspan="4">
      <b>CefSharp Required Visual C++ Version</b>
    </td>
  </tr>
  <tr>
    <th>Package</th>
    <th>Min .Net Version</th>
    <th>Min VC++ Version</th>
    <th>Download</th>
  </tr>
  <tr>
    <td>CefSharp.Wpf</td>
    <td>.Net 4.6.2</td>
    <td>VC++ 2019 or greater</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
  <tr>
    <td>CefSharp.WinForms</td>
    <td>.Net 4.6.2</td>
    <td>VC++ 2019 or greater</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
  <tr>
    <td>CefSharp.OffScreen</td>
    <td>.Net 4.6.2</td>
    <td>VC++ 2019 or greater</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
  <tr>
    <td>CefSharp.Wpf.NETCore</td>
    <td>.Net Core 3.1 or .Net 5.0</td>
    <td>VC++ 2019</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
  <tr>
    <td>CefSharp.WinForms.NETCore</td>
    <td>.Net Core 3.1 or .Net 5.0</td>
    <td>VC++ 2019</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
  <tr>
    <td>CefSharp.OffScreen.NETCore</td>
    <td>.Net Core 3.1 or .Net 5.0</td>
    <td>VC++ 2019</td>
    <td><a href="https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0">Visual C++ Redistributable Packages for Visual Studio 2019</a></td>
  </tr>
</table>