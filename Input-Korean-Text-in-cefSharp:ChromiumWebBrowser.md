Hi CefSharp Team,
- I just new member in cefSharp:ChromiumWebBrowser Framewwork and i have a big issue. I create new Wpf project and use a simple cefSharp:ChromiumWebBrowser but when app is running I can't type Korean text in every input text in browser (I can do that if use english text). my issue sinimar this issue: https://github.com/cefsharp/CefSharp/issues/1978
- I have checked few project and have result like that:
- 1.project wpf use <WebBrowser Source="https://www.google.com.vn/"/> : I can type korean text in input text on web.
- 2.project wpf use <cefSharp:ChromiumWebBrowser Source="https://www.google.com.vn/"/> : I can't type korean text in input text on web.
- 3.project WinForms use <WebBrowser Source="https://www.google.com.vn/"/> : I can type korean text in input text on web.
- 4.project WinForms use <cefSharp:ChromiumWebBrowser Source="https://www.google.com.vn/"/> : I can type korean text in input text on web. 
- So i think this issue belong cefSharp:ChromiumWebBrowser  for wpf version. please help me about this issue.
Thanks!