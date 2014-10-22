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

### Compiling own Version for Deployment?
If you compile a version yourself, please make sure that you build `CefSharp` in release mode when deploying, the `VCRedist` doesn't include all the necessary pieces to run a `Debug` build.

### Still having problems?
When submitting an Issue on GitHub please provide detailed information about your issue and your environment.
- Operating System
- x86 or x64?
- WinForms or WPF
- What version are you using? Nuget? build from a branch? If so which branch? 
- A stack trace if available
- Any Exception information
- Does the cef log provide any relevant information? (By default there should be a `debug.log` file in your bin directory)
- Any other background information that's relevant? Are you doing something out of the ordinary?
