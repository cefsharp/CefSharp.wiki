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

