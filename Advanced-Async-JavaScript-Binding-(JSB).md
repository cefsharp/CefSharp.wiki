Work In progress, more coming soon!

Before starting here please make sure you've read https://github.com/cefsharp/CefSharp/wiki/General-Usage#async-javascript-binding-jsb as it's important you understand the fundamentals of how to bind an object as they are not covered in this article.

## Javascript Callback

- Can Execute at a later point in time
- Can return a result
- Can pass in simply structs/classes as param
- Takes param array so multiple arguments can be passed

A [IJavascriptCallback](http://cefsharp.github.io/api/79.1.x/html/T_CefSharp_IJavascriptCallback.htm) is a proxy for a method in `Javascript`. You can call a bound method and pass in a reference to a function, then at some later point in your `.Net` code you can execute the [IJavascriptCallback.ExecuteAsync]([IJavascriptCallback](http://cefsharp.github.io/api/79.1.x/html/M_CefSharp_IJavascriptCallback_ExecuteAsync.htm)) method and the Javascript function will be called.

```c#
public void TestCallback(IJavascriptCallback javascriptCallback)
{
	const int taskDelay = 1500;

	Task.Run(async () =>
	{
		await Task.Delay(taskDelay);

		using (javascriptCallback)
		{
			await javascriptCallback.ExecuteAsync("This callback from C# was delayed " + taskDelay + "ms");
		}
	});
}
```

```javascript
function MyCallback(string msg)
{
	alert("My callback returned - " + msg):
}

boundAsync.testCallback(MyCallback);
```

## Exception Handling

TODO: