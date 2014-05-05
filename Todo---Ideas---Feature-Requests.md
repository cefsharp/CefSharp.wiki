Roughly ordered easiest to most difficult.  

* A few fields are missing from Settings (_extra_plugin_paths_) and BrowserSettings (_standard_font_family_, _fixed_font_family_, _serif_font_family_, _sans_serif_font_family_, _cursive_font_family_, _fantasy_font_family_, _default_encoding_, _user_style_sheet_location_)
* JS alert box handling, _see cef.h HandleJSAlert, HandleJSConfirm, HandleJSPrompt_
* Expose main frame methods _Undo,Redo,Cut,Copy,Paste,Delete,SelectAll,Print,ViewSource,GetSource,GetImage,GetText_ on CefWebBrowser
* Expose Post data on Request object.
* Add support for authentication, see _HandleAuthenticationRequest_
* Printing support, see _HandlePrintOptions_ and _HandlePrintHeaderFooter_
* Context menu, allow uses to override the display of the context menu and its actions.
* Download handlers
* Test and demonstrate usage of the control from WPF.
* Find functionality, find in page.  _see cef.h HandleFindResult_
* Further improvements to CLR object binding, should be able to dynamically bind returned objects enabling chaining of method calls _"obj.GetThing().DoStuff()"_
* Full AppDomain support
* Expose frame objects and methods: Add Undo,Redo,Cut,Copy,Paste,Delete,SelectAll,ViewSource,GetSource,GetText
* Mechanism for giving users control over the creation of pop-up windows
* Provide page load progress (will likely require modification to CEF)

Of course Automated Tests and Bug fixes always welcomed.  Whilst I should probably just create feature request issues for each of these, I'll wait until someone requests them.
