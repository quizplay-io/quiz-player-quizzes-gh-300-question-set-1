# GH-300 Practice Set 1: plan

Blueprint: 50 questions, no case studies. Target mix is 32 single, 9 multi, 5 ordering and 4 matching, and the domain counts are 8/14/6/7/7/8.

Facts are verified against the GitHub Docs snapshot (github/docs commit 39be701, 2026-12-17, CC-BY-4.0). Doc paths are relative to `content/copilot/` in that repository unless noted. Questions 5 and 29 rely on Microsoft Learn because GitHub Docs does not cover the six responsible AI principles or few-shot prompting.

| Q# | Domain | Skill | Type | Source doc |
|---|---|---|---|---|
| 1 | Use GitHub Copilot responsibly | Why AI output must be validated | single | `content/copilot/responsible-use/inline-suggestions.md` |
| 2 | Use GitHub Copilot responsibly | Operating Copilot responsibly | single | `content/copilot/responsible-use/chat.md` |
| 3 | Use GitHub Copilot responsibly | Risks and limitations of generative AI tools | single | `content/copilot/responsible-use/agents.md` |
| 4 | Use GitHub Copilot responsibly | Why AI output must be validated | multi | `content/copilot/tutorials/review-ai-generated-code.md` |
| 5 | Use GitHub Copilot responsibly | Ethical and responsible AI use (six principles) | single | `Microsoft Learn: Responsible AI with GitHub Copilot` |
| 6 | Use GitHub Copilot responsibly | Potential harms and how to mitigate them | matching | `content/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations.md` |
| 7 | Use GitHub Copilot responsibly | Operating Copilot responsibly (safety layers) | multi | `content/copilot/responsible-use/inline-suggestions.md` |
| 8 | Use GitHub Copilot responsibly | Operating Copilot responsibly (human oversight of agents) | ordering | `content/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations.md` |
| 9 | Use GitHub Copilot features | Installation steps (Windows/PowerShell) | single | `content/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli.md` |
| 10 | Use GitHub Copilot features | Interactive use and sessions (start, resume) | single | `content/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle.md` |
| 11 | Use GitHub Copilot features | Key features and commands | matching | `content/copilot/reference/copilot-cli-reference/cli-command-reference.md` |
| 12 | Use GitHub Copilot features | Interactive use and sessions (tool permissions) | single | `content/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools.md` |
| 13 | Use GitHub Copilot features | Chat limits, options, feedback, slash commands; reusable prompt files | single | `content/copilot/concepts/prompting-and-context/prompt-files.md` |
| 14 | Use GitHub Copilot features | Review standards set in instructions files | single | `content/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions.md` |
| 15 | Use GitHub Copilot features | Copilot code review and coding help | single | `content/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review.md` |
| 16 | Use GitHub Copilot features | Org-wide policy management; Copilot code review policies | multi | `content/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review.md` |
| 17 | Use GitHub Copilot features | Org-wide policy management (policy conflicts) | single | `content/copilot/reference/enterprise-administrators/policy-conflicts.md` |
| 18 | Use GitHub Copilot features | Audit log events | single | `content/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs.md` |
| 19 | Use GitHub Copilot features | Managing subscriptions and seats with the REST API | multi | `content/copilot/how-tos/administer-copilot/manage-for-organization/review-activity/review-user-activity-data.md` |
| 20 | Use GitHub Copilot features | Agent sessions; delegating to sub-agents to save context | multi | `content/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-subagents.md` |
| 21 | Use GitHub Copilot features | Configure content exclusions for files or repos (testing) | ordering | `content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md` |
| 22 | Use GitHub Copilot features | Agent mode, Copilot Edits, MCP | single | `content/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/extend-copilot-chat-with-mcp.md` |
| 23 | Understand GitHub Copilot data and architecture | The lifecycle of a code suggestion | ordering | `content/copilot/responsible-use/inline-suggestions.md` |
| 24 | Understand GitHub Copilot data and architecture | How data is used, flows and is shared | single | `content/copilot/reference/ai-models/model-hosting.md` |
| 25 | Understand GitHub Copilot data and architecture | Proxy filtering and post-processing (toxicity, public-code matching) | single | `content/copilot/reference/ai-models/model-hosting.md` |
| 26 | Understand GitHub Copilot data and architecture | Input processing and how the prompt is built | single | `content/copilot/responsible-use/inline-suggestions.md` |
| 27 | Understand GitHub Copilot data and architecture | Proxy filtering and post-processing (public-code matching) | multi | `content/copilot/concepts/copilot-surfaces/copilot-in-ides.md` |
| 28 | Understand GitHub Copilot data and architecture | Limitations of LLMs and Copilot | single | `content/copilot/responsible-use/inline-suggestions.md` |
| 29 | Apply prompt engineering and context crafting | Zero-shot and few-shot prompting | single | `Microsoft Learn: Introduction to prompt engineering; concepts/prompting-and-context/prompt-engineering.md` |
| 30 | Apply prompt engineering and context crafting | Prompt-crafting best practices and principles | single | `content/copilot/concepts/prompting-and-context/prompt-engineering.md` |
| 31 | Apply prompt engineering and context crafting | How Copilot decides which context to use (@/#-references) | matching | `content/copilot/reference/chat-cheat-sheet.md` |
| 32 | Apply prompt engineering and context crafting | Prompt process flow and how chat history is used | single | `content/copilot/concepts/prompting-and-context/prompt-engineering.md` |
| 33 | Apply prompt engineering and context crafting | How Copilot decides which context to use (open tabs, files) | multi | `content/copilot/concepts/prompting-and-context/prompt-engineering.md` |
| 34 | Apply prompt engineering and context crafting | Prompt-crafting best practices and principles (unit tests as examples) | ordering | `content/copilot/concepts/prompting-and-context/prompt-engineering.md` |
| 35 | Apply prompt engineering and context crafting | Prompt-crafting best practices (custom instruction precedence) | single | `content/copilot/concepts/prompting-and-context/custom-instructions.md` |
| 36 | Improve developer productivity with GitHub Copilot | Unit and integration tests; edge cases and assertions | single | `content/copilot/tutorials/copilot-cookbook/testing-code/generate-unit-tests.md` |
| 37 | Improve developer productivity with GitHub Copilot | Unit and integration tests; edge cases and assertions (integration) | single | `content/copilot/tutorials/write-tests.md` |
| 38 | Improve developer productivity with GitHub Copilot | Security and performance suggestions | single | `content/copilot/reference/copilot-cli-reference/cli-command-reference.md` |
| 39 | Improve developer productivity with GitHub Copilot | Generating sample data; modernizing legacy code | single | `content/copilot/tutorials/copilot-cookbook/refactor-code/translate-code.md` |
| 40 | Improve developer productivity with GitHub Copilot | Learning faster and switching context less | single | `content/copilot/concepts/prompting-and-context/spaces.md` |
| 41 | Improve developer productivity with GitHub Copilot | PR summaries | single | `content/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary.md` |
| 42 | Improve developer productivity with GitHub Copilot | Code generation, refactoring, documentation (CLI workflow) | ordering | `content/copilot/tutorials/copilot-cookbook/generate-code/implement-a-feature.md` |
| 43 | Configure privacy, content exclusions, and safeguards | Content exclusions (repo, org and enterprise level) | single | `content/copilot/concepts/security-governance-and-network-settings/content-exclusion.md; content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md` |
| 44 | Configure privacy, content exclusions, and safeguards | Content exclusions (repo, org and enterprise level) | matching | `content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md; content/copilot/concepts/security-governance-and-network-settings/content-exclusion.md` |
| 45 | Configure privacy, content exclusions, and safeguards | Content exclusions (repo, org and enterprise level) and editor settings | single | `content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md` |
| 46 | Configure privacy, content exclusions, and safeguards | Troubleshooting suggestions and content exclusions | single | `content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md` |
| 47 | Configure privacy, content exclusions, and safeguards | Content exclusions (what the app does with them) | multi | `content/copilot/concepts/security-governance-and-network-settings/content-exclusion.md; content/copilot/reusables/copilot/content-exclusion-limitations.md` |
| 48 | Configure privacy, content exclusions, and safeguards | Filter for suggestions that match public code | single | `content/copilot/how-tos/manage-your-account/manage-policies.md` |
| 49 | Configure privacy, content exclusions, and safeguards | Troubleshooting suggestions and content exclusions | single | `content/copilot/how-tos/copilot-in-your-ide/copilot-for-common-tasks/get-ide-code-suggestions.md` |
| 50 | Configure privacy, content exclusions, and safeguards | Content exclusions; audit log events | multi | `content/copilot/how-tos/configure-content-exclusion/review-changes.md; content/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot.md` |
