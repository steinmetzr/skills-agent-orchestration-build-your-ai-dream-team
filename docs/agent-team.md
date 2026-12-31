# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a custom agent team for building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; breaks work into phases, assigns file scopes, delegates tasks, and verifies the integrated result. It does not implement the dashboard itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app support, including clear, testable behavior and the VS Code launch configuration. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Creates the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, interaction flow, and polished Project Pulse styling. | `.github/agents/designer.agent.md` |
