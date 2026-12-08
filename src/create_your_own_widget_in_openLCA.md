# Build your own custom widgets in openLCA (openLCA v2.6.2 onwards)

When you repeat a task in openLCA, you can now build a widget, using natural language to enable this workflow and reuse the wudget when you need to repeat it. A widget is a small app that works with your active database. Describe what you want to select, what the tool should do, and what you want to see at the end. 

Internally, they use a shared IPC server so they can read and write data sets or run calculations via the IPC protocol, giving you very advanced capabilities to build what you need and design highly customised workflows. They use web technology and can be displayed directly in openLCA via an embedded browser widget or opened in an external browser.

Widgets are currently an experimental feature that needs to be enabled under File \> Preferences \> Experimental features \> Enable widget tooling:

![](../media/widget_image-01.png)

After a restart, you can then see the Widgets entry in the Tools menu:

![](../media/widget_image-02.png)

When you click on this menu entry, the widget manager opens where you can see your current widgets. You can start them, open them in a web browser, or export and share them with others:

![](../media/widget_image-03.png)

This is how a widget can look like:

![](../media/widget_image-04.png)

## Building widgets with AI agents

When you enabled the widgets feature, you also see a widget menu in the MCP server dialog:

![](../media/widget_image-05.png)

When you select the "New widget" option, it will create a new widget and start the widget server with it. An AI agent that connects to the MCP server has then tools to create widgets:

![](../media/widget_image-06.png)

You can connect AI agents via the MCP protocol. In different UI tools you can register MCP tools via their URL. The default URL for the openLCA MCP tools is [http://127.0.0.1:8090/mcp](http://127.0.0.1:8090/mcp) and it supports streamable HTTP connections (you can change the port 8090 to something else, \*setting it to 0 will open it on a default port in future versions). When your agent is connected, you can quickly build widgets live in openLCA:

![](../media/widget_image-07.png)

You can track then in openLCA how it builds the widget:

![](../media/widget_image-08.png)

You can also connect to existing widgets and edit them or iterate with the agent until you like it.
