Follow these steps to quickly get started with CefSharp.

### Project ###

**1)** Create a new project

![step](http://hgupta9.github.io/CefsharpSite/steps/step1.png)

**2)** Select Windows Forms Application (C#)

![step](http://hgupta9.github.io/CefsharpSite/steps/step2.png)

### DLLs ###

**3)** Right click your project & select "Add Reference"

![step](http://hgupta9.github.io/CefsharpSite/steps/step3.png)

**4)** Download the latest CefSharp binaries and select these DLLs :
- `CefSharp.dll`
- `CefSharp.Core.dll`
- `CefSharp.WinForms.dll`

![step](http://hgupta9.github.io/CefsharpSite/steps/step4.png)

**5)** Select all the following files provided with the CefSharp release

![step](http://hgupta9.github.io/CefsharpSite/steps/step5.png)

**6)** Copy those files into your Project's Debug folder (inside Bin)

![step](http://hgupta9.github.io/CefsharpSite/steps/step6.png)

### Code ###

**7)** Right click your main form and select "View Code"

![step](http://hgupta9.github.io/CefsharpSite/steps/step7.png)

**8)** Copy this into your import section:

	using CefSharp;
	using CefSharp.WinForms;     

Copy this into your code section:

	public ChromiumWebBrowser browser;
	public void InitBrowser(){
		Cef.Initialize(new CefSettings());
		browser = new ChromiumWebBrowser ("www.google.com");
		this.Controls.Add(browser);
		browser.Dock = DockStyle.Fill;
	}

Call `InitBrowser()` just after the call to `InitializeComponent()`.

Your code should look like this:

![step](http://hgupta9.github.io/CefsharpSite/steps/step8.png)

### Test ###

**9)** Press F5 and you will see the Google homepage!

![step](http://hgupta9.github.io/CefsharpSite/steps/step9.png)

If you get an error, ensure you have VC Runtime 2012 and 2013 installed.