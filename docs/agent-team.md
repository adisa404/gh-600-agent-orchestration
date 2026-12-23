# Agent team

I will build Mona's Project Pulse dashboard with GitHub Copilot CLI in a Codespace, using the following custom agent team:

| Agent | Target model | Responsibility | Agent definition |
|---|---|---|---|
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; separates work into phases and delegates tasks with explicit file scopes. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and polished Project Pulse styling. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard code and required runnable-app configuration, following repository patterns and validating the result. | `.github/agents/coder.agent.md` |
