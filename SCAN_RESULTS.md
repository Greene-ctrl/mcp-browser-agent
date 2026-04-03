# Project Scan & Deep Investigation: MCP Browser Agent

## 1. Overall Architecture
The project is a Model Context Protocol (MCP) server named `mcp-browser-agent`. It integrates with AI assistants like Claude Desktop to provide them with autonomous browser automation capabilities and HTTP API client tools.

The application operates as an stdio-based JSON-RPC server (utilizing the `@modelcontextprotocol/sdk`). Instead of launching a heavy browser environment eagerly upon startup, the server uses a **Lazy Initialization Architecture**. The Playwright browser instance is only spawned when an MCP client explicitly invokes a browser-related tool.

## 2. Internal Structure & Major Components
The application logic is well contained within the `src/` directory, divided into four primary modules:

- **`index.ts` (Entry Point & Server Initialization)**
  - Parses command-line arguments (e.g., `--browser`, `--viewport-width`) and synchronizes them with a local configuration file `~/.mcp_browser_agent_config.json`.
  - Initializes the MCP `Server` and establishes communication over standard input/output using the `StdioServerTransport`.
  - Wires together tool registrations and request handlers.

- **`tools.ts` (Registry & Schemas)**
  - Defines the JSON schemas for the available MCP tools.
  - Splits functionality into two arrays:
    - **Browser Tools:** `browser_navigate`, `browser_screenshot`, `browser_click`, `browser_fill`, `browser_select`, `browser_hover`, `browser_evaluate`, `browser_set_viewport`.
    - **API Tools:** `api_get`, `api_post`, `api_put`, `api_patch`, `api_delete`.

- **`handlers.ts` (Request Dispatcher)**
  - Sets up the MCP protocol request handlers (`ListResourcesRequestSchema`, `ReadResourceRequestSchema`, `ListToolsRequestSchema`, `CallToolRequestSchema`).
  - Exposes dynamic resources to the LLM:
    - `browser://logs`: To retrieve captured browser console logs.
    - `screenshot://[name]`: To fetch captured screenshots.
  - Routes tool execution requests to the core logic in `executor.ts`.

- **`executor.ts` (Core Logic & Browser Automation)**
  - Encapsulates all Playwright interactions and `request.newContext` HTTP calls.
  - **Does the MCP server spawn browser agent automatically?** **No.** It launches the browser *lazily*. The `initBrowser()` method checks `if (!browser)`, and is uniquely triggered inside `executeToolCall` if the requested tool belongs to the `BROWSER_TOOLS` array.
  - Manages a singleton `Browser` and `Page` session.
  - Intercepts page console logs and captures screenshots, storing them in memory for resource requests.

## 3. Key Workflows & Data Flows
1. **Server Startup**: `index.ts` reads configurations and connects to the client via `stdio`. The browser remains uninitialized.
2. **Tool Invocation**: The AI agent calls a browser tool (e.g., `browser_navigate`).
3. **Lazy Instantiation**: `executor.ts` identifies this as a `BROWSER_TOOLS` request and calls `initBrowser()`. It checks the environment (e.g., detecting if running inside Docker by reading `/.dockerenv`) and launches Playwright (headless in Docker, headful locally) before creating a persistent `Page` context.
4. **Action Execution**: The specific Playwright operation is performed (e.g., `page.goto()`).
5. **Return & Notifications**: The action's result is returned via a `CallToolResult`. If a screenshot is generated, it triggers an MCP notification (`notifications/resources/list_changed`) to inform the client that a new resource is available.
6. **Cleanup**: On `SIGINT`/`SIGTERM`, the process handles graceful degradation by attempting to close the browser cleanly.

## 4. Frameworks, Libraries, and External APIs
- **`@modelcontextprotocol/sdk`**: Standard SDK for the Model Context Protocol.
- **`playwright` / `@playwright/browser-*`**: The robust engine used to drive the Chromium/Firefox/WebKit browsers and perform HTTP operations.
- **Node.js Native APIs (`fs`, `path`, `os`)**: Utilized to read/write system configuration, detect Docker environments (`/proc/1/cgroup`), and manage local file downloads (screenshots saved to the user's Downloads folder).

## 5. Potential Issues, Risks, & Observations
- **Concurrency & State Mutations**: The server maintains a single global `browser` and `page` reference. If an AI client attempts asynchronous, concurrent tool invocations, race conditions will occur on the single active page.
- **Memory Leaks / Unbounded Collections**: `browserLogs` is a global array (`const browserLogs: string[] = []`). If left running for an extended duration on noisy web pages, this array grows infinitely, causing memory bloat. A similar risk exists for `screenshotRegistry`, which stores Base64 strings indefinitely.
- **Process Zombie Risk**: While `process.on('SIGINT')` and `process.on('SIGTERM')` correctly attempt to close the Playwright process, abrupt Node.js crashes could leave orphaned browser processes running in the background. The README explicitly outlines this known issue for Chromium/Chrome.

### Conclusion regarding the Investigation Topic
Regarding the question: **"Does the MCP server spawn browser agent or browser automation automatically?"**
**Answer:** The MCP Server does **NOT** spawn the browser instance automatically upon startup. Instead, it utilizes an **on-demand (lazy-loading)** strategy. The Playwright browser session is only instantiated when an LLM agent executes its first browser-related tool call.

I am **READY** to receive implementation instructions.
