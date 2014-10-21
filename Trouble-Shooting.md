Using the chrome embedded framework is not an easy task by any stretch of the imagination.  It's a complex process fitting something as powerful and feature rich as the entire Chrome browser into as small as possible windows DLL for others to make use of in their own programs.

Beacuse of this complexity things frequently can go wrong, and to many developers who are just used to plugging components together it can seem like the world in front of them has just fallen into a huge crater.

It doesn't have to be like this though, The CefSharp community realize that folks are going to have issues, and they do what they can to help, since they do this voluntarily however they may not always be there when you need them to be.

As a result this page is being added to the Wiki in order to help you help yourself when facing problems using CefSharp.

Initially the page is going to be split into sections, starting with coverage of Windows Forms (Win-Forms) and at a later date any WPF specific notes too.

Even though the page is going to be split however, much of what applies to Windows Forms does also apply to WPF.  This means that WPF users should also refer to the Win-Forms specific notes too as these will still be beneficial to helping them solve their issues.

### Trouble Shooting Windows Forms installations

The biggest problem that seems to be encountered by developers using CefSharp in their own applications is that the browser does not appear when programmed to do so.

There are a number of reasons for this, some are already outlined elsewhere, but will be repeated here for completeness.

**1)** _Did you initialize the CefSharp Libraries correctly?_

Before you can do anything at all with CefSharp you MUST ensure that you've initialized things correctly.

In the main repository there is a "Simple Winforms Example" that should serve as a template to how this is done correctly.  In essence however it boils down to creating a settings object, ensuring that the browser sub process property is set correctly, then calling the main initialization function using these settings.

The following code (Taken from Program.cs in the example) will do this for you:

    var settings = new CefSettings
    {
      BrowserSubprocessPath = "CefSharp.BrowserSubprocess.exe"
    };
    
    Cef.Initialize(settings);`

Remember to also include "using CefSharp;" at the beginning of your code file, so that the correct references can be resolved.

You can easily add this to your "Program.cs" file in a win-forms application as follows:

    using System;
    using System.Windows.Forms;
    using CefSharp;
    
    namespace CefBlog3
    {
      static class Program
      {
        [STAThread]
        static void Main()
        {
          var settings = new CefSettings
          {
            BrowserSubprocessPath = "CefSharp.BrowserSubprocess.exe"
          };
    
          Cef.Initialize(settings);
    
          Application.EnableVisualStyles();
          Application.SetCompatibleTextRenderingDefault(false);
          Application.Run(new Form1());
        }
      }
    }

Remembering to substitute 'Form1' for the name of your main form class.

**2)** _Where are you calling the initial invocation of the browser?_

Many people might realistically not want the browser to show anything when thier application starts.

As a result they may decide to create (or new) a copy of the browser object when a specific action occurs (EG: on a button press)

If you initialize an instance of "ChromiumWebBrowser" in this manner, it may not always work.

The BEST place to initialize the web browser object is in your forms constructor (Typically the same place that visual studio places the call to 'InitializeComponent()' when templateing an application for you.

If you need to have the browser not display at startup, then you simply need to pass in an empty string when creating the object, and all you'll receive is a blank browser window.

As above, the simple win-forms demo shows how to do this correctly, using the following bit of code:

    browser = new ChromiumWebBrowser("www.google.com")
    {
      Dock = DockStyle.Fill,
    };
    toolStripContainer.ContentPanel.Controls.Add(browser);

Replace the 'www.google.com' string with something like 'string.Empty' if you don't want to load anything initially.

_You'll notice in the above example, that the browser is loaded into a 'toolStripContainer' this is also an important point to note, and is covered in the next check point._

When newing up an instance of the browser as shown above, you'll want to ensure 2 things.

a) Make your browser instance global to your class but NOT global to your application, this way you can call the various methods in the browser from anywhere in your form

b) You MUST set the dock property correctly, this is the second most common reason why a browser window does NOT appear, usually if this is the reason and you manage to re-size the container the browser is rendered in, the browser page will suddenly appear.  AT start up the browser needs to know the size of it's display area, if it can't figure it out it won't draw anything.

**3)** _Where are you trying to render the browser?_

There are many examples out there on the internet that show the browser being added to an application's window by adding it directly to the controls collection of the form.

In the older versions of CefSharp this was the main window, and on the whole of it this does still work.

However, in some edge cases when doing things this way the browser does not render correctly, often re-appearing when the form is re-sized.

It's therefore recommended that you render the browser into a win-forms panel or similar object, there are 2 very good reasons for this.

a) The panel allows you to control the browser size, it will never overflow a panel component, but if attached to a form will attempt to use the full form surface often appearing behind regular win-form controls.

b) You can hide the browser (For example if you didn't want to show it at start up) by simply hiding the panel

Rendering into a common component gives you much more control over the render surface allowing you to do many more things not possible when adding direct to the forms controls.

