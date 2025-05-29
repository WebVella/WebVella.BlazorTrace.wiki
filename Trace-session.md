If not a saved snapshot, the trace information is always for the current reload of the page. If the page is reloaded, the previous not saved session will be lost and initialized again.
This also means that in different browser tabs you will get different trace session data.

Current modal menu and filters are saved by default in the current trace session, which means that if you debug a problem, without reloading the page, it will always open in the same state you closed it.

You can pin/bookmark traces by clicking on the star button in front of the trace. This will be stored in the local repository of the browser, and available in different tabs or page reloads.