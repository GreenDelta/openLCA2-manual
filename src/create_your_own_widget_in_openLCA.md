# Build your own custom widgets in openLCA (v2.6.2 onwards)

When you find yourself repeating a task in openLCA, you can build a widget and reuse it whenever you need that workflow. A widget is a small app that works with your active database. You might use one to compare calculation results, review flow mappings, reading data from BoMs and excels, and pother endless possibilities.
To test it, start with a task you know well. Describe what you want to select, what the widget should do, and what you want to see at the end. You can give that description to an AI agent to build a first version.
Widgets use openLCA’s IPC server so they can read and write data sets or run calculations via the IPC protocol. They use web technology and can be displayed directly in openLCA via an embedded browser widget or opened in an external browser.. Depending on how they are built, they can read or write datasets and run calculations. You can open a widget inside openLCA or in a web browser.

> **Note.** 
>While connected through MCP, the AI tool can access data from the active database. The widget can run locally and use the database without sending its data to the AI tool.
>Build your widget with an empty database or a dedicated test database. An empty database is useful for developing the interface and checking how it behaves without datasets. Use a test database with a small set of representative data to test searches, calculations, and dataset changes. Activate the test database before connecting your AI agent. If the widget creates or updates datasets, review exactly what changed during testing. Once the widget works as expected, disconnect the AI tool or stop the MCP server before activating your working database. Confirm that the intended database is active, then reopen the same widget from **Tools → Widgets**. If the widget writes data, try it on a copy of the working database first and review the result before using it on the original.

## Enable widget tooling

1. Go to **File → Preferences → Experimental features** and enable **Enable widget tooling**.

   ![Enable widget tooling in openLCA Preferences](./media/widget_image-01.png)

2. Restart openLCA. Then open **Tools → Widgets**.

   ![Widgets entry in the Tools menu](./media/widget_image-02.png)

3. In the widget manager, right-click a widget to open it in openLCA, open it in a web browser, or export it to share with someone else.

   ![Widget manager with its context menu open](./media/widget_image-03.png)

Here is an example of a widget running in openLCA.

![Example widget running in openLCA](./media/widget_image-04.png)

## Build a first version with an AI agent

1. Activate the database you want to use. For your first experiment, use a test database or a copy if the widget will write data.
2. Open the **MCP Server** dialog, select **New widget** in the **Widget** menu, and start the server.

   ![New widget option in the MCP Server dialog](./media/widget_image-05.png)

3. Add the openLCA MCP server to your AI client using **Streamable HTTP**. The default URL is `http://127.0.0.1:8090/mcp`. If you change the port in openLCA, use the same port in your client. Check that the client can see the widget tools.

   ![Widget tools available to a connected AI agent](./media/widget_image-06.png)

4. Ask the agent to build one complete workflow. Give it a small example you can check yourself.

   > Build a widget that lets me select a product system and an impact assessment method, run a calculation, and see the direct process contributions for each impact category. Show the unit next to each result. Show a loading message while the calculation runs and explain any error in the widget.

   ![Example prompt for building a widget with an AI agent](./media/widget_image-07.png)

5. Open the widget in openLCA and try the example yourself.

   ![Widget build progress in openLCA](./media/widget_image-08.png)

## Test and refine the widget - starting out

Like any tool developement process, developing a widget may require some iterations and general good practices are recommended. The tool you develop is as good as the clarity of your description.
The first version of your widget may open but still miss part of your workflow. It might not have a proper unit check for building something, skip an action while data is loading, or show an empty result without explaining why. Treat that first run as a test.

1. **Try a case you can verify.** Use a small dataset or a calculation you’ve already run in openLCA. Check that the widget reads the expected data and returns the result in the right units.
2. **Describe exactly what happened.** Tell the agent what you selected, what you clicked, what you expected, and what you saw. Include any error message or a screenshot.
3. **Continue with the same widget.** If you reconnect later, select the existing widget by name in the **MCP Server** dialog. Ask the agent to make a focused change, then repeat the same test.
4. **Try a second case.** Once the first case works, check what happens with missing inputs, an empty result, or a larger dataset. Export the widget when you have a version you want to keep or share.

