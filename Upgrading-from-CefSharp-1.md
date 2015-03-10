Things to note when Upgrading from CefSharp 1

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
