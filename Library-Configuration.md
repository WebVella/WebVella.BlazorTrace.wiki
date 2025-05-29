When you add BlazorTrace in your ```Program.cs``` file you can specify various configuration options for it.

``` csharp
builder.Services.AddBlazorTrace(new WvBlazorTraceConfiguration()
{
	EnableTracing = true,
	EnableF1Shortcut = true,
});
```

These options are as follow:
| property | type | default | description |
|---|---|---|---|
| EnableTracing  | bool | true | enables or disables Blazor Trace globally. By default we process traces only in DEBUG, but this option can switch that off |

