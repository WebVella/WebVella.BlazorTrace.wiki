Get Started with WebVella.BlazorTrace!


To start using BlazorTrace you need to do the following simple steps:

1. Install the latest version of the [WebVella.BlazorTrace Nuget package](https://www.nuget.org/packages/WebVella.BlazorTrace)
2. Add the following line in your ```Program.cs``` file. You can get more info about options to fine tune it in the wiki.
``` csharp
builder.Services.AddBlazorTrace(new WvBlazorTraceConfiguration()
	{
#if DEBUG
	EnableTracing = true,
#else
	EnableTracing = false,
#endif
	});
#if DEBUG
//Snapshots require bigger hub message size
builder.Services.Configure<HubOptions>(options =>
{
options.MaximumReceiveMessageSize = 10 * 1024 * 1024; // 10MB
});
//To get the message size error if it got bigger than the above
builder.Services.AddSignalR(o =>
{
 o.EnableDetailedErrors = true;
});
#endif
```
3. Add the BlazorTrace component at the end of your ```App.razor``` or ```Routes.razor``` component
``` razor
<Router AppAssembly="@typeof(App).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    </Found>
</Router>
<WvBlazorTrace/> @* <-- INSERT HERE *@
```
4. Inject the service in your components
You can inject this in the component directly, or in _Imports.razor to make it available in all components.(Thanks LlamaNL :))
``` csharp
[Inject] protected IWvBlazorTraceService WvBlazorTraceService { get; set; }
```
5. Add tracers in your methods (start from LifeCycle methods). They will feed runtime data to the library. There are several arguments that you can call them with, but here is an example with the only required one (component):
``` csharp
	protected override void OnInitialized()
	{
		WvBlazorTraceService.OnEnter(component: this);
		base.OnInitialized();
		//Do something
		WvBlazorTraceService.OnExit(component: this);
	}
```
if there are many returns in the method you can also do it with try/finally block

``` csharp
	protected override void OnInitialized()
	{
		try
		{
			WvBlazorTraceService.OnEnter(component: this);
			base.OnInitialized();
			//Do something
		}
		finally
		{
			WvBlazorTraceService.OnExit(component: this);
		}
	}
```
6. Add signals in your methods. They are a way to track events in your components. There are several arguments that you can call them with, but here is an example with the only required one (component):
``` csharp
	private void _countTest()
	{
		_counter++;
		WvBlazorTraceService.OnSignal(caller: this, signalName: "counter");
	}
```
7. Thats it. You can start reviewing the data. PRO TIP: Use the F1 (show) and Esc (hide) to save time.

Method OnEnter/OnExit call information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-methods.png)

Log signals information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-signals.png)

Trace calls detail information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-list-modal.png)

Memory detail information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/memory-modal.png)