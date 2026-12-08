# Working with openLCA using AI tools

You can connect AI tools to openLCA using the new **MCP server** or existing IPC server. The MCP server is currently under development to allow users to build their own tools within openLCA as well.

The **IPC server, extensively documented** in the [openLCA IPC documentation](https://greendelta.github.io/openLCA-ApiDoc/intro.html), lets scripts and other applications work with openLCA. The **Model Context Protocol (MCP) server** lets an AI assistant use selected openLCA functions directly. Use the **IPC server** (which has been in place for many years now) when you want to automate tasks with scripts, for example importing data, creating data sets, running calculations, or exporting results. Use the **MCP server** when you want an AI assistant to use selected openLCA functions directly, for example searching for data sets, finding providers, or creating a product system.

The MCP server is a feature under development and its functionalities are being expanded to allow the user to implement most common LCA workflows and calculations. The MCP server allows you to access the modelling functionality to accomplish your modelling tasks, however at times the AI tool might make subjective decisions such as choosing electricity ‘medium voltage’ in Germany for your datasets instead of low voltage when you suggest modelling ‘electricity’ in Germany, you may need to oversee and introduce appropriate rules for such choices.

Both features can be found under **Tools > Developer tools**. Together they offer users an LCA copilot as well as powerful functionalities to automate foreground model building, reading BoMs, LCA data mapping, generation of large parameterised models in seconds. Users are advised to work with good AI practices as they would with any other tools.

![IPC and MCP server options under Developer tools](./media/openlca_mcp_and_ipc_servers.png)

*IPC and MCP server options under Developer tools*

## openLCA MCP server

The **Model Context Protocol (MCP) server** lets an AI assistant use selected openLCA functions directly. When an AI tool connects to the MCP server, openLCA tells it which tools are available and which inputs these tools require.
The AI assistant can then call these tools during a conversation as required for your use case.

For example, it can use:

- search_data to search for data sets (datasets include all database elements such as flows, processes, units, EPDs, product systems, LCIA methods, social indicators, results);
- get_data to inspect a data set
- get_providers to find possible providers
- save_data to save supported data
- create_product_system to create a product system

The available functions depend on the tools provided by the openLCA MCP server.

The current tool definitions can be found in the [openLCA MCP tool schemas](https://github.com/GreenDelta/olca-app/tree/master/olca-app/src/org/openlca/app/tools/mcp/tools/schemas).

> ***Note:*** MCP can only use functions that are provided as MCP tools, these tools are currently being expanded. Until they are all available, other tasks must be carried out directly in openLCA or through another interface such as IPC.

## Get started with the openLCA MCP server - Test it out in your LCA workflows!

1. Open a practice database or a copy of the database you want to use. (Note: when starting out testing, it is advised to work with open-source databases such as BAFU or an empty database)
2. Select **Tools > Developer tools > MCP Server** in openLCA and start the server. Copy the full URL shown in the dialog. With the default port it is `http://127.0.0.1:8090/mcp`.
3. In an MCP-compatible AI client running locally, add the URL as a **Streamable HTTP** MCP server. 
4. OR Enable it in an AI agent chat. When using a chat, you can also simply use natural language such as "connect to the MCP server on port 8090 and IPC server on port 8080".
5. Test the connection, for example ask the assistant to find the number of processes in the active database or look for a process you recognize and compare the answer with the data set you can find in openLCA. The MCP Server dialog's **Tool calls** list lets you confirm that the assistant queried openLCA.

After your session, closing the MCP dialog leaves the server running. To stop it, use the stop button in the dialog or close the database. If you connect a hosted AI service through your client, check whether you can share the database information returned to the assistant. [openLCA MCP server source](https://github.com/GreenDelta/olca-app/blob/v2.7.1/olca-app/src/org/openlca/app/tools/mcp/McpService.java) · [MCP Server dialog source](https://github.com/GreenDelta/olca-app/blob/v2.7.1/olca-app/src/org/openlca/app/tools/mcp/McpDialog.java)

> ***Note:*** AI tools can make mistakes when selecting data sets, units, providers, or parameters. Always check the model in openLCA before using the results.
> The MCP server allows you to access the modelling functionality to accomplish your modelling tasks, however at times the AI tool might make subjective decisions which must be reviewed by the user.

> ***Note:***If you would like to run calculations, in v2.7.1, you will additionally have to turn on the IPC server under **Tools > Developer tools > IPC Server** in openLCA and start the server. Then you can use natural language again to connect to the IPC server (on port 8080 by default or another)


### Example: Build an LCA model of a brick wall with BAFU with example prompts

Model the upstream supply of bricks for **one wall**. Open a practice database with brick production data and **EF 3.1 Method (adapted)** installed. Connect your assistant to openLCA through MCP and send these prompts in the same chat.

1. Find a brick provider

   > Find brick providers in the active openLCA database that supply bricks in kilograms. Show me the product, provider, and location. Look for **Brick, at plant {RER}** and wait for me to choose a provider.

   Tell the assistant which provider to use. The example result below uses **Brick, at plant {RER}**.

2. Plan the wall process

   > Using the provider I chose, plan a process named **Brick wall practice** with a reference output of one wall. Make brick volume (0.5 m³) and density (1,920 kg/m³) adjustable process parameters. Multiply them to get the brick input in kilograms. Show me the plan and wait for approval before saving.

   Check that the plan uses **960 kg of brick** for **one wall**.

3. Build and calculate

   > I approve the plan. Save the process and create a product system that prefers default providers.
   
4. Run a calculation
> ***Note 2:*** In v 2.7.1 the assistant can run the calculation through a connected IPC server (from v2.7.2, the MCP server is expected to have far more features. You can also open the product system in openLCA, select **Calculate**, and enter the same settings. [openLCA calculation documentation](https://greendelta.github.io/openLCA-ApiDoc/results/calculate.html)

   > Connect to the IPC server on port 8080, verify the brick link, then calculate **one wall** with **EF 3.1 Method (adapted)** and the processes’ default allocation settings. Show the impact results with their units.


In v2.7.1 the assistant can run the calculation through a connected IPC server (from v2.7.2, the MCP server is expected to have far more features. You can also open the product system in openLCA, select **Calculate**, and enter the same settings. [openLCA calculation documentation](https://greendelta.github.io/openLCA-ApiDoc/results/calculate.html)

Open the **Model graph** to check the brick provider link. In the example run, the climate change result was **227.83 kg CO₂ eq per wall**. A different database or provider can change the result.

![Brick wall practice model graph showing the brick provider linked to a 960 kg input for one wall](./media/brick-wall-practice-model-graph.png)

*Brick wall practice model graph in openLCA.*

### Example: Create a skeleton model for an EPD

Use the same practice database to set up an environmental product declaration (EPD) for **1 kg of brick**. Send both prompts in the same MCP chat.

### Example: create EPD modules for the brick

Prompt (requires your approval in the chat):

> Find the **Brick, at plant {RER}** product flow and confirm that it uses kilograms. If it is unavailable, show me alternative brick flows. Plan an EPD data set named **Brick EPD practice** with a declared unit of 1 kg. Include A1–A3 as one production module, A4 and A5 for transport to site and installation, B1 through B7 as individual use-stage modules, C1 through C4 as individual end-of-life modules, and D for benefits and loads beyond the system boundary. Show me the plan and wait for approval before saving.

![Brick EPD practice in the EPDs folder in openLCA](./media/brick-epd-practice-folder.png)

*Brick EPD practice in the EPDs folder.*

![Brick EPD practice showing a declared amount of 1 kg and the modules table](./media/brick-epd-practice-modules.png)

*Brick EPD practice showing the declared product and the module setup.*

## openLCA IPC server

The **IPC server, extensively documented** in the [openLCA IPC documentation](https://greendelta.github.io/openLCA-ApiDoc/intro.html), lets scripts and other applications work with openLCA.

With IPC, you can (for example):

- read data sets from an openLCA database
- create or update data sets (including processes, flows, parameters, etc.)
- run calculations
- retrieve calculation results
- automate repeated tasks
- connect to external tools and exchange data

Almost any workflow or function required when working with LCA or connecting to external tools can be handled with the IPC server.

AI tools can help create or run these scripts. Users can use AI tools with the IPC server to do the tasks or create a script which the user can reuse to perform the following tasks without further use of AI.
