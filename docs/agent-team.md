# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, divides work into phases, assigns file scopes, and verifies the integrated result. It does not implement changes directly. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan for the dashboard. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the Project Pulse UI/UX, visual clarity, accessibility, responsiveness, project cards, status badges, priority treatment, and dashboard styling. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and assigned support configuration, including runnable-app launch setup for an HTML preview, while keeping behavior deterministic and testable. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
