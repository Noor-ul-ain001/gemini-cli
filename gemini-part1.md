What is Gemini CLI?
It's an AI tool that uses Google's Gemini models to help you with coding and other tasks right from your command line.

It's integrated with various tools and can connect to MCP servers to extend its capabilities.

It's open-source and has a generous free tier: 60 requests per minute and 1,000 requests per day with a personal Google account.

Two Ways to Get Started
Use Google Cloud Shell (Easiest): If you have a Google Cloud account, you can use Cloud Shell, which comes with Gemini CLI pre-installed. No local installation is needed.

Install on Your Computer:

Prerequisite: You need Node.js version 20 or higher installed.

Installation Command: Run npm install -g @google/gemini-cli in your terminal.

Verify Installation: Check it worked by typing gemini -v.

First-Time Setup
When you first run the gemini command, it will guide you through two steps:

Choose a Theme: Pick a visual style for the interface.

Authenticate: Log in with your Google account to access the free tier.

Understanding the Interface
Once running, you'll see a terminal interface with a status bar at the bottom showing:

Your current folder.

The AI model in use (e.g., gemini-2.5-pro).

The remaining context (memory for the conversation).

Key Commands to Know
You can type special commands (starting with a /) to perform actions:

/help: See a list of all available commands and keyboard shortcuts.

/docs: Open the official documentation in your browser.

/tools: View the built-in tools Gemini CLI can use (like reading files or web search).

/stats: See usage statistics for your current session.

/quit: Exit the application.

Interacting with Gemini CLI
Basic Chat: You can simply type questions or tasks, and it will respond.

Tool Usage: When a task requires using a tool (like a web search), Gemini CLI will ask for your permission before proceeding.

Shell Mode: Typing ! lets you temporarily switch to your system's shell to run commands (e.g., ! pwd to see your current directory). Press Esc to return to the chat.

Important Pro Tip
Gemini CLI is project-based. Always start it from the specific folder where you want to work, not from a generic home directory. This gives it the correct context for your files and tasks.

