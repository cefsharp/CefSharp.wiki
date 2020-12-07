List of CEF/CefSharp required and optional resources. The Nuget packages copy both the required and optional files to your bin directory by default.
<br/>
It's **important** to note that whilst some of these files are officially classed as optional specific features won't run without them. It is recommended to redistribute all files with your application to avoid potential problems.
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
    <td>snapshot_blob.bin</td>
    <td><b>Yes</b></td>
    <td rowspan="2">V8 snapshot data.</td>
    <td>All</td>
  </tr>
  <tr>
    <td>v8_context_snapshot.bin</td>
    <td><b>Yes</b></td>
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
    <td>cef.pak</td>
    <td>No</td>
    <td rowspan="3">These files contain non-localized resources used by CEF, Chromium and Blink. Without these files arbitrary Web components may display incorrectly.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>cef_100_percent.pak</td>
    <td>No</td>
    <td>All</td>
  </tr>
  <tr>
    <td>cef_200_percent.pak</td>
    <td>No</td>
    <td>All</td>
  </tr>
  <tr>
    <td>cef_extensions.pak</td>
    <td>No</td>
    <td>This file contains non-localized resources required for extension loading.
    Pass the `--disable-extensions` command-line flag to disable use of this
    file. Without this file components that depend on the extension system,
    such as the PDF viewer, will not function.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>devtools_resources.pak</td>
    <td>No</td>
    <td>This file contains non-localized resources required for Chrome Developer
    Tools. Without this file Chrome Developer Tools will not function.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>d3dcompiler_47.dll</td>
    <td>No</td>
    <td rowspan="3">
      Angle and Direct3D support.
      <br/>
      Without these files HTML5 accelerated content like 2D canvas, 3D CSS and WebGL will not function.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>libEGL.dll</td>
    <td>No</td>
    <td>All</td>
  </tr>
  <tr>
    <td>libGLESv2.dll</td>
    <td>No</td>
    <td>All</td>
  </tr>
  <tr>
    <td>swiftshader\libEGL.dll</td>
    <td>No</td>
    <td rowspan="2">
      SwiftShader support
      <br/>
      Without these files WebGL will not function in software-only mode when the GPU is not available or disabled.
    </td>
    <td>All</td>
  </tr>
  <tr>
    <td>swiftshader\libGLESv2.dll</td>
    <td>No</td>
    <td>All</td>
  </tr>
</table>

This list might be out of date or incomplete, for further reference see:
- [CEF Redistribution Readme](https://bitbucket.org/chromiumembedded/cef/src/aefb5ccce879f308f0bcc3ac719c86defe2f9715/tools/distrib/win/README.redistrib.txt?at=master)
- [CefSharp DependencyChecker source](https://github.com/cefsharp/CefSharp/blob/master/CefSharp/DependencyChecker.cs)

### NOTE:
- Scrollbars will be red without `cef_100_percent.pak` or `cef_200_percent.pak` (depending on your `DPI`). If you disable pak loading you will also have the same problem. 
- ** Locales are conditionally required, features like context menus will show empty items without them. Fonts may show smaller than they should. The `CEF` documentation on the subject states: Without these files arbitrary Web components may display incorrectly.

## Visual C++
For the current version, you will need at a minimum [Visual C++ Redistributable Packages for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145). VC++ 2017/2019 are backwards compatible, if you have either installed that will be sufficient. If you are using an older version of CefSharp, then refer to the [Release Branches](https://github.com/cefsharp/CefSharp#release-branches) section of the homepage to determine the version required.

`VC++` is distributed in both `x86` and `x64` variants, make sure you install the version matching your target architecture. (i.e. when targeting x86, x86 redistributable packages are needed).

## .Net Framework

`.Net 4.5.2` or greater is required