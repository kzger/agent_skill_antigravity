# Agent + Skills Architecture Guide

This project uses an Agent + Skills architecture to enhance AI coding capabilities. This structure allows the AI to leverage specialized knowledge (Skills) and adopt specific expert personas (Agents).

## Directory Structure

To enable this in any project, ensure the following directory structure exists in the project root:

```
.agent/
├── agents/       # AI Personas (e.g., fast-api-expert.md, security-auditor.md)
├── skills/       # Specialized Knowledge (e.g., fastapi-templates/, angular-migration/)
└── workflows/    # (Optional) Automatable workflows
```

## How to Use

### 1. Skills (Knowledge)

Skills are specialized knowledge modules located in `.agent/skills`.

* **Automatic Usage**: The AI (Antigravity) automatically scans these skills and uses them when relevant to your request.
* **Manual Trigger**: You can explicitly ask the AI to use a skill.
  * *Example*: "Use the `fastapi-templates` skill to scaffold a new API."
  * *Example*: "Apply `python-performance-optimization` techniques to this function."

### 2. Agents (Personas)

Agents are specific personas defined in `.agent/agents`. They define *who* the AI is acting as.

* **Activation**: To use an agent, simply tell the AI to adopt that persona.
  * *Example*: "Act as `fastapi-pro` to design this API architecture."
  * *Example*: "Switch to `security-auditor` and review this code."
* **Agent Files**: You can view the available agents in `.agent/agents`. Each `.md` file describes the agent's capabilities and behavioral traits.

## Setting Up in a New Project

To transfer these capabilities to a new project:

1. **Copy the `.agent` folder**: simply copy the entire `.agent` directory from this project to the root of your new project.
2. **That's it!**: The AI will automatically detect the `.agent` folder and have access to all the skills and agents contained within.

## Managing Skills & Agents

* **Adding New Skills**: Create a new directory in `.agent/skills/` and add a `SKILL.md` file with the skill definition.
* **Adding New Agents**: specific markdown file to `.agent/agents/`.
* **Source**: The original skills and agents are sourced from the [wshobson/agents](https://github.com/wshobson/agents) repository.
