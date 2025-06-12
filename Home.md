Get Started with WebVella.BlazorTrace!


To start using BlazorTrace you need to do the following simple steps:

1. Add the latest version of the [WebVella.BlazorTrace Nuget package](https://www.nuget.org/packages/WebVella.BlazorTrace) to your component holding project
2. Add the latest version of the [MethodDecorator.Fody Nuget package](https://www.nuget.org/packages/MethodDecorator.Fody) to your component holding project
3. Add the following lines in your ```Program.cs``` file. You can get more info about options to fine tune it in the wiki.

``` csharp
[module: WvBlazorTrace] //<-- This is important to be before the namespace declaration
namespace Your.Name.Space;

//code...

builder.Services.AddBlazorTrace();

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

//code...

```

4. Add ```FodyWeavers.xml``` file at the root of your component poject with the following content

``` xml
<?xml version="1.0" encoding="utf-8"?>
<Weavers xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="FodyWeavers.xsd">
	<MethodDecorator AsyncMethods="true" />
</Weavers>
```

5. Add the BlazorTrace component at the end of your ```App.razor``` or ```Routes.razor``` component

``` razor
<Router AppAssembly="@typeof(App).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
    </Found>
</Router>
<WvBlazorTrace/> @* <-- INSERT HERE *@
```

6. (BASIC) Add tracers in your components or methods. Decorate a method or a component class with the attribute ```[WvBlazorTrace]```

``` csharp
// if razor component without code behind
@attribute [WvBlazorTrace]
```

``` csharp
// if razor.cs code behind you can decorate the entire class
[WvBlazorTrace]
public partial class Test1 : ComponentBase
{
	//code...
}
```

``` csharp
// if razor.cs code behind you can decorate only several methods you need traced
public partial class Test1 : ComponentBase
{

	[WvBlazorTrace]
	private void _countTest1(){}

}
```

6. (ADVANCED) Add tracers with options that can be dynamically set. For all options, visit our wiki.

``` csharp
	[Inject] public IWvBlazorTraceService WvBlazorTraceService { get; set; } = default!;
	[Parameter] public string? InstanceTag { get; set; }

	protected override void OnInitialized()
	{
		WvBlazorTraceService.OnEnter(component: this, instanceTag: InstanceTag);
		base.OnInitialized();
		//Do something
		WvBlazorTraceService.OnExit(component: this, instanceTag: InstanceTag);
	}
```

7. Add signals in your methods. They are a way to track events in your components or look in details about what and how is going on.
There are several arguments that you can call them with, but here is an example with the only required one (component):

``` csharp
	[Inject] public IWvBlazorTraceService WvBlazorTraceService { get; set; } = default!;
	private void _countTest()
	{
		_counter++;
		WvBlazorTraceService.OnSignal(caller: this, signalName: "counter");
	}
```

8. Thats it. You can start reviewing the data. PRO TIP: Use the F1 (show) and Esc (hide) to save time.

### Method OnEnter/OnExit call information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-methods.png)

### Log signals information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-signals.png)

### Trace calls detail information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-list-modal.png)

### Memory detail information

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/memory-modal.png)

### Limit hits

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/limits-modal.png)

### Snapshots

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-snapshots.png)

### Muted traces

![BlazorTrace modal](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/trace-modal-muted.png)
