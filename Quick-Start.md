Follow these steps to quickly get started with CefSharp.

1. Create a WinForms C# project (or open an existing project)
2. Add references to `CefSharp.dll` and `CefSharp.WinForms.dll`
3. Copy all these files into Bin/Debug folder of your project (https://github.com/cefsharp/CefSharp/wiki/Output-files-description-table-(Redistribution))
4. Copy this code in Main.cs

---------------
       public ChromiumWebBrowser browser;
       public void InitBrowser(){
               Cef.Initialize(new CefSettings());
               browser = new ChromiumWebBrowser ("www.google.com");
               this.Controls.Add(browser);
               browser.Dock = DockStyle.Fill;
       }
---------------

5. Call `InitBrowser()` just after the call to `InitializeComponent()`.
6. Press F5 and you will get a browser filling the window with the Google homepage!