## Snapshot Management
![snapshots](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/main-snapshots.png)

To save and compare snapshots with the current status or with other stored snapshots, use the dropdowns at the top of the modal. Detailed memory information is available only for the current snapshot, as the information gets too big to be stored locally.

By using the two buttons on the right of the dropdowns you can:

- clear the information about the current session - useful if you need to clean the data before an action, so you can check only how it influence the interface
- save the current data to a snapshot locally, so you can later compare it to current or another stored snapshot. By default snapshots are labeled using the datetime of their creation. You can rename them from the "Snapshots" menu item.

## Navigation
![navigation](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/main-navigation.png)

There are two main elements that are traced:
- methods - these are traces logged on methods enter or exit
- signals - these are custom pings/events that you can place, to check how many times an event or action was performed.

You can sort the data by clicking on the corresponding menu item. 

## Auxiliary Navigation
![navigation](https://github.com/WebVella/WebVella.BlazorTrace/blob/main/images/main-navigation-aux.png)

On the right side you can review or manage some of the additional elements of the tool.
- RealTime On/Off - this will automatically refresh the information each second. Suitable for monitoring for memory leaks, loops or unnecessary rerenders without user interaction
- Muted - the list of all muted filters applied to the data with the option to remove them.
- Snapshots - a list of all snapshots stored locally in your browser, with the option to rename or remove them.
- Help - link to this wiki

## Filters