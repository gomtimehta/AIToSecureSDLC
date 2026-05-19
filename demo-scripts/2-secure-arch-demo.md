Let's dive into how AI can help us review design and arcitecture for security.
Before we dive into it, lets's talk about some customization features. 
Custom agents and skills.

# Custom agent and skill are different levels of customization:

## Custom agent
A full assistant mode with its own behavior, tone, rules, and tool access. Think of it as a subject matter expert.
You switch to it explicitly.
It controls end-to-end how Copilot works for a task.

## Skill
A focused capability or instruction pack for one type of task.
It is used by an agent when relevant.
It does not replace the agent; it augments it.
Simple way to remember:

Agent = the role
Skill = the technique the role can use
So if you want a different workflow personality, create a custom agent. If you want reusable task logic (like API endpoint generation or walkthrough formatting), create a skill.

I have created a custom agent that reviews the architecture. You can create global custom agents that are available to all repos under the enterprise. And architecture design reviewer is type of agent that can be useful globally.

https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents

Now let's use this custom agent to review the architecture.

'`prompt` - Perform security architecture review

You can use agent's response and ask Copilot to fix the issues. Or you can create bugs for eack of the issues for tracking and assign the issues to Cloud agent to fix them.

`prompt` - Create a GitHub issue to track the finding 1 - no authentication and authorization on any endpoints - take all the details related to this find and add to the issu description. Add a label securty bug to this issue


I have created a Skill for -Reviewing APIs, data flows, identity, and access patterns. 
Share that you can use GitHub Copilot you help you create new skills and update existing skills based on requirements written in natural language.

Let's use the skill now.
`prompt` - Review delivery api for data flow and trust boundry issues

