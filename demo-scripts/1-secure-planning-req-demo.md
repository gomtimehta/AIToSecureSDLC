# AI for secure planning and requirements
Let's look at how you can use AI for secure planning and requirements. Some use cases I can think of are

- Using AI to identify security requirements early
- Turning compliance and policy requirements into actionable security stories
- Threat modeling
- Prioritizing risks.

**Talk about customization**
What is a Custom Prompt?
A custom prompt is a reusable, pre-written instruction file that contains detailed context, requirements, and guidelines for GitHub Copilot to generate specific types of output. Instead of typing out all the context and instructions each time you chat with Copilot, you save them in a file and invoke them whenever needed.


Show the custom prompt sage-secure-req .md created to generate secuity requirements with specific instructions.

- Say- you can even ask Copilot to help you create the custom prompt, refine it before you use it to create the requirements.

## Plan mode
explain the importance of plan mode. Switch to plan mode and show plan mode can create requirements and categorize them in phases of development. Talk about power of plan mode. Then show you convert the requirements from plan mode into individual task to be implemented as a user story in the plannng tool.

Ask Copilot to create each phase as epic and requirements under each phase as user stories linked to those epics.

`Prompt` - Create GitHub issues as epic for each section and create GitHub issues as users stories for each requirement uder the section and link them to the epic created for that section.

Explain that while you have created the epics and user stories in GitHub as issues - they can use other tools like Jira or Azure Board.

There isn't enough time to show threat modeling or risk analysis but you can ask copilot to use a specific threat modeling framework (e.g., STRIDE, PASTA, OCTAVE, VAST, LINDDUN, Trike, CVSS, FAIR, NIST SP 800-30, MITRE ATT&CK, NIST Cybersecurity Framework or any other framework) to analyze the requirements and identify potential threats and mitigations.

