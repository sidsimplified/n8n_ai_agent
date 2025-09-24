**How It Works: The Core Logic**
The entire process is orchestrated by a central AI Agent node that functions as the "brain" of
the operation. It decides which action to take at each step to fulfill the user's goal.
Here’s a step-by-step breakdown of a typical request, like "Find me the best current laptop
deals from amazon":
1. Input Received: The workflow is triggered when a user sends a message via the
"When chat message received" node.
2. AI Agent Activation: The message is passed to the AI Agent node. Using the
Google Gemini Chat Model, the agent analyzes the prompt and breaks it down into
a series of actionable steps.
3. Browser Initialization: The agent's first logical step is to get a browser ready. It calls
the create browser tool. This tool triggers a separate, dedicated sub-workflow that:
○ Creates a new browser session via the Airtop API.
○ Opens a new window within that session.
○ You can see the actual session going on behind the scenes where AI agent is
working on the Browser using a “liveURL”
○ Returns the sessionId and windowId to the main agent, which are required for
all subsequent browser actions.

4. Web Interaction Sequence: Now, with a live browser window under its control, the
AI agent performs a sequence of actions by calling its tools one by one. For the
laptop example, this would look like:
○ Load URL tool: Navigates to https://www.amazon.com.
○ Typing tool: Locates the search bar on the page and types in "best current
laptop deals".
○ Clicking tool: Clicks the search button to submit the query.
○ Query page in Airtop: After the results page loads, this tool is used to "read"
the page content. The agent specifically looks for laptop titles, prices, key
features, and the URLs of the product pages. It may perform several Query
and Click actions to navigate through pages or filter results.

5. Data Synthesis & Cleanup: Once the agent determines it has collected enough
information, it uses the Think tool to process and format the scraped data into a
clear, user-friendly summary.
6. Session Termination: Before delivering the answer, the agent calls the Terminate
session tool to properly close the browser window and session, releasing the
resources. This is a crucial cleanup step.
7. Output Generation: Finally, the AI agent provides the structured answer back to the
user, such as the list of top 5 laptop deals with their details. The Simple Memory
node helps the agent keep track of the conversation and the steps it has already
taken.
Workflow Components & Tools
This system is composed of a main workflow for agentic logic and a sub-workflow for
browser creation.
Main AI Agent Workflow
● When chat message received: The entry point for user prompts.
● AI Agent: The central orchestrator that connects the model, memory, and tools.
● Google Gemini Chat Model: The LLM that provides the reasoning power, deciding
which tool to use next based on the goal and the current state.
● Simple Memory: Stores the history of the conversation and actions taken, giving the
agent context.
● Think: An internal tool for the agent to reflect on its progress and plan subsequent
steps without taking an external action.
● create browser: A custom tool that calls the sub-workflow to initialize a new Airtop
browser session.
● Typing tool (type: interaction): Enters text into input fields on a webpage.
● Clicking tool (click: interaction): Clicks on buttons, links, and other interactive
elements.
● Query page in Airtop (query: extraction): Scrapes and extracts information from
the current state of the webpage.
● Load URL tool (load: window): Navigates the browser to a specified URL.
● Terminate tool (terminate: session): Closes the browser session cleanly.
Browser Session Sub-Workflow
● When Executed by Another Workflow: This trigger allows the main agent to call
this workflow on demand.
● Create a session: The first step, which establishes a connection with the Airtop
browser service.
● Create a window: Opens a fresh browser window within the newly created session.
This modular design keeps the main workflow clean and separates the browser setup logic
into a reusable component.
