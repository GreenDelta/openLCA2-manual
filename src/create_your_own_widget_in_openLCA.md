# Build your own custom widgets in openLCA (openLCA v2.6.2 onwards)

When you repeat a task in openLCA, you can now build a widget using natural language and reuse it whenever you need to repeat the workflow. A widget is a small app that works with your active database. Describe what you want to select, what the tool should do, and what you want to see at the end.
Internally, widgets use a shared IPC server so they can read and write data sets or run calculations via the IPC protocol. They use web technology and can be displayed directly in openLCA via an embedded browser or opened in an external browser.

you can use AI to build the widgets, but it is not used to run them then. These are just stand-alone small applications that run on the IPC server on top of an activated database.  
When you use the MCP server to build an openLCA widget, the server can access the active database. You can develop the widget with an empty database or one that contains example data, then use it with a different database.

## Activating  the widget feature in openLCA

- Widgets are currently an experimental feature. To enable them, go to **File → Preferences → Experimental features → Enable widget tooling**.

![Enable widget tooling in openLCA Preferences](./media/widget_image-01.png)

- After restarting openLCA, you’ll see **Widgets** in the **Tools** menu.

![Widgets entry in the Tools menu](./media/widget_image-02.png)

- Select **Widgets** to open the widget manager. From there, you can open your widgets in openLCA or in a web browser, or export them to share with others.

![Widget manager with its context menu open](./media/widget_image-03.png)

- Here’s an example of a widget:

![Example widget running in openLCA](./media/widget_image-04.png)

## Building widgets with AI agents

- Once you enable widget tooling, the **MCP Server** dialog also shows a **Widget** menu.

![Widget menu in the MCP Server dialog](./media/widget_image-05.png)

- Select **New widget** to create a widget and start its server. An AI agent connected to the MCP server can then use the widget tools.

![Widget tools available to a connected AI agent](./media/widget_image-06.png)

- Register the openLCA MCP server URL in your AI client. The default URL is `http://127.0.0.1:8090/mcp`, and the server supports Streamable HTTP. If you change the port in openLCA, use the same port in your client. Once your agent is connected, you can ask it to build a widget.

![Example prompt for building a widget with an AI agent](./media/widget_image-07.png)

You can follow the agent’s progress in openLCA.

 ![Widget build progress in openLCA](./media/widget_image-08.png)

You can also connect the agent to an existing widget and refine it as you go.