🔄 Getting Started & Maintenance
Command	Purpose
gemini --help	View all available command-line options and flags
npm upgrade -g @google/gemini-cli	Update Gemini CLI to the latest version
gemini -v or gemini --version	Check your current Gemini CLI version
⚙️ Essential Command-Line Options
Option	Command	Purpose & Notes
YOLO Mode	gemini -y	Automatically approves all actions ⚠️ Use with caution!
Specify Model	gemini -m "gemini-2.5-flash"	Choose which AI model to use. Free tier may auto-switch to flash
Single Prompt	gemini -p "Your question here"	Ask one question and exit (non-interactive)
Positional Prompt	gemini "Your question here"	Same as -p but without the flag (newer method)
Debug Mode	gemini -d	Show detailed behind-the-scenes information
Checkpointing	gemini -c	Enable safety snapshots before file changes
Session Summary	gemini --session-summary "session.txt"	Save detailed usage metrics to a file
🔧 Interactive Session Commands
Once inside Gemini CLI, use these commands:

Command	Purpose
/help	View all available slash commands
/docs	Open official documentation in browser
/stats	View current session statistics (token usage, etc.)
/memory show	Display currently loaded context from GEMINI.md files
/memory refresh	Reload and update context from GEMINI.md files
/restore	Revert to a previous checkpoint (undo changes)
/quit or Ctrl-C twice	Exit Gemini CLI
!	Enter shell mode to run system commands
Esc	Exit shell mode and return to Gemini CLI
📁 Understanding GEMINI.md (Context/Memory Files)
What it is: A special Markdown file that provides instructions and context to Gemini CLI for your project.

Purpose: Tells the AI about your project's coding style, guidelines, dependencies, and rules.

Hierarchical Loading Order:

Global: ~/.gemini/GEMINI.md (rules for all projects)

Project Root: ./GEMINI.md (project-specific rules)

Sub-directories: ./subfolder/GEMINI.md (component-specific rules)

Key Insight: Files lower in the list override/supplement content from higher files.

🛡️ Checkpointing in Action
How to use the safety feature:

Enable checkpointing: gemini -c

Make changes (e.g., create or modify files)

View checkpoints: /restore

Select a checkpoint to revert to that state

Choose option 4 ("No, suggest changes") to undo modifications

Storage: Checkpoints are saved in ~/.gemini/tmp/ with names like timestamp-filename-toolname.json

📊 Session Metrics
When using --session-summary or checking /stats, you get information about:

Models used (gemini-2.5-pro, gemini-2.5-flash)

API requests and errors

Token usage (prompt, candidates, total)

Tool calls and success rates

File modifications (lines added/removed)

💡 Key Takeaways
Always start from your project folder for proper context

Use checkpointing (-c) for safety when making file changes

Debug mode (-d) helps understand context loading and troubleshoot issues

GEMINI.md files help customize AI behavior for your specific needs

Single prompt mode is great for quick questions without entering the full interface
