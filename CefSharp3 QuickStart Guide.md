### Platform Target
You **must** select either **x86** or **x64** when using the `NuGet` packages. If you select **AnyCPU** the NuGet magic won't work currently.

### Add `NuGet` Packages

### Missing call to `Cef.Initialize()`
Make sure you call `Cef.Initialize(settings)` before anything any other `CefSharp` related code is called.

### Check your bin Directory
Make sure the relevant files have been copied to your `bin` directory

### WinForms Related
Dock = DockStyle.Fill

### WPF Related

### BrowserSubProcess.exe
Rendering happens in separate application, they communicate through IPC.