Things to note when Upgrading from CefSharp 1

Switch CefSharp Version [on VS2013 it works. couldn't made it work on VS2012]
- Remove CefSharp1 References (CefSharp, CefSharp.WinForms)
- Delete all libs / locales of CefSharp1
- Close Visual Studio completely and then reopen
- Install CefSharp3 through Nuget (I just installed CefSharp.WinForms - it installs all required libraries as well)
- Close Visual Studio completely and then reopen
- Specify platform (x86 / x64)

Change class names
- Renamed `WebView` to `ChromiumWebBrowser`
- Renamed `LoadCompleted` to `FrameLoadEnd`
- Renamed `CEF` to `Cef`
- Renamed `CefSharp.Settings` to `CefSettings`
- Change BrowserSettings initialization
```c#
webView = new WebView(url, browserSettings);
to this 
webView = new ChromiumWebBrowser(url); 
webView.BrowserSettings = browserSettings;
```
- Rename `ExecuteScript` to `ExecuteScriptAsync`
- No more `webView.PropertyChanged` (Use individual events in `WinForms` or DataBinding in `WPF`)
- Change `RequestHandler`:
  1.  remove `RequestHandle` and `DownloadHandler` class implementations
  2.  add [DownloadHandler](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fcefsharp%2FCefSharp%2Fblob%2Fmaster%2FCefSharp.Example%2FDownloadHandler.cs&sa=D&sntz=1&usg=AFQjCNGVi5WKTkjcVqeBCSqB4E9QaGkR8A)
  3.  change
  ```c#
  webView.RequestHandler = new RequestHandler();
  to
  webView.DownloadHandler = new DownloadHandler();
  ```
- `ILifeSpanHandler.OnBeforePopup` has different parameters
  - so Implement Interface of `ILifeSpanHandler` and remove the old function signature

Your problem not listed here? Check out https://github.com/cefsharp/CefSharp/issues?q=is%3Aissue+label%3Acef1-cef3-upgrade or try searching on the `CefSharp Google Group`