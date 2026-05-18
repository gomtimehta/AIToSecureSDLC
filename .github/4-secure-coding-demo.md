You want to make sure that everytime code is written, through chat, inline chat, cloud agent or cli, its written with all security best practices. Same goes for review. 

copilot-instructions.md — Inline + All Modes (always-on)
The global baseline. Loaded into every Copilot interaction — inline completions, chat, all agents. Enforces the non-negotiable rules.

path-based custom instructions.
Uses applyTo to auto-inject into context whenever any source file (.ts, .py, .java, .go, .cs, .rb, .cpp, etc.) is opened or edited — in chat, local agent, and background agent. No invocation needed; it fires automatically

Let's say that authentication and authorization must be part of your baseline instructions, show how you can add that to custom instructions and it will always be followed when copilot writes the code. 

Talk about how a secure-code skill can be useful in this scenario. Instantiated as needed.

prompt - Get orders by branch id - and show how custom instructions are followed and security instructions as part of that.

