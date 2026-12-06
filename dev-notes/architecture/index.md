---
title: "Architecture Notes"
---

This section explains Tau's architecture as it is built, one phase at a time.

Tau is intentionally developed in small layers. Each layer should answer three questions:

1. What was added?
2. Why does it exist?
3. How will later phases use it?

## Current architecture layers

```text
tau_ai       provider/model streaming layer
tau_agent    portable agent harness, loop, tools, events, sessions
tau_coding   CLI app, resources, skills, extensions, commands, UI integration
```

The most important boundary is that `tau_agent` should stay portable. It can define the reusable agent brain, but it should not know about VS Code, Textual, Rich rendering, local config directories, slash commands, or project-specific prompts.

For the practical frontend contract, see [Building a Custom TUI](../custom-tui.md).

## Phase notes

- [Phase 1: Core Types and Events](./phase-1-core-types-and-events.md)
- [Phase 2: AI Provider Layer](./phase-2-ai-provider-layer.md)
- [Phase 3: Pure Agent Loop](./phase-3-agent-loop.md)
- [Phase 4: AgentHarness](./phase-4-agent-harness.md)
- [Phase 5: Built-in Coding Tools](./phase-5-coding-tools.md)
- [Phase 6: Non-interactive Print-mode CLI](./phase-6-print-mode-cli.md)
- [Phase 7: Session Tree and JSONL Persistence](./phase-7-session-tree.md)
- [Phase 8: Coding Session Wrapper](./phase-8-coding-session.md)
- [Phase 9: Skills and Prompt Templates](./phase-9-skills-prompts.md)
- [Phase 10: System Prompt Assembly](./phase-10-system-prompt.md)
- [Phase 11: Print and Event Rendering Modes](./phase-11-print-event-rendering.md)
- [Phase 12: Textual TUI](./phase-12-textual-tui.md)
- [Phase 13: Tau Home, Paths, and `.agents` Resources](./phase-13-paths-agents-resources.md)
- [Phase 14: Session Manager and Resume](./phase-14-session-manager-resume.md)
- [Phase 15: Slash Command Registry](./phase-15-slash-command-registry.md)
- [Phase 16: Robust Resource Discovery](./phase-16-resource-discovery.md)
- [Phase 17: TUI Slash-command Autocomplete](./phase-17-tui-autocomplete.md)
- [Phase 17.5: TUI Transcript Wrapping](./phase-17-5-transcript-wrapping.md)
- [Phase 18: Provider Configuration Foundation](./phase-18-provider-config-foundation.md)
- [Config-driven Provider Catalog](./config-driven-provider-catalog.md)
- [Provider Retry Events](./provider-retries.md)
- [Provider/model safety and HTTP error details](./provider-model-safety.md)
- [Phase 19: Project Context Discovery and Reload](./phase-19-context-discovery.md)
- [Phase 20: Installation and Configuration Docs](./phase-20-installation-docs.md)
- [Phase 20.1: Context Accounting Refresh](./phase-20-1-context-accounting.md)
- [Phase 20.2: Thinking Mode Controls](./phase-20-2-thinking-controls.md)
- [Phase 20.3: Skill Invocation Reliability](./phase-20-3-skill-invocation.md)
- [Phase 20.4: Session Export and Visualization](./phase-20-4-session-export.md)
- [Queued Steering and Follow-ups](./queued-steering-follow-ups.md)
- [Pre-extension Hardening Summary](./pre-extension-hardening.md)
- [Phase 22: Compaction Replay Foundation](./phase-22-compaction-foundation.md)
- [Phase 23: Advanced TUI and Product Polish](./phase-23-tui-polish.md)
- [Phase 24: Session Tree Branching](./phase-24-session-tree-branching.md)
- [Code Explained: tools.py (Chinese, Python-beginner oriented)](./tools-module-explained.md)
- [Code Explained: messages.py (Chinese, Python-beginner oriented)](./messages-module-explained.md)
- [Code Explained: events.py (Chinese, Python-beginner oriented)](./events-module-explained.md)
- [Code Explained: loop.py (Chinese, Python-beginner oriented)](./loop-module-explained.md)
- [Code Deep-dive: provider.stream_response (Chinese, Python-beginner oriented)](./provider-stream-response-explained.md)
- [Code Explained: tau_ai/anthropic.py (Chinese, Python-beginner oriented)](./anthropic-module-explained.md)
- [Code Explained: harness.py (Chinese, Python-beginner oriented)](./harness-module-explained.md)
- [Code Explained: tau_agent/session/ (Chinese, Python-beginner oriented)](./session-module-explained.md)
- [Code Explained: tau_ai package and contract layer (Chinese, Python-beginner oriented)](./tau-ai-package-explained.md)
- [Code Explained: tau_ai env/http/http_errors/retry (Chinese, Python-beginner oriented)](./tau-ai-infra-explained.md)
- [Code Explained: tau_ai/openai_compatible.py (Chinese, Python-beginner oriented)](./openai-compatible-module-explained.md)
- [Code Explained: tau_ai/openai_codex.py (Chinese, Python-beginner oriented)](./openai-codex-module-explained.md)
- [Code Explained: tau_ai/google.py + mistral.py (Chinese, Python-beginner oriented)](./google-mistral-module-explained.md)
- [Code Explained: AgentHarness._run × run_agent_loop run lifecycle (Chinese, Python-beginner oriented)](./harness-run-loop-explained.md)
- [Code Explained: driving the run with async for / __anext__ (Chinese, Python-beginner oriented)](./harness-run-async-iteration-explained.md)

Phase 21 extensions are intentionally deferred.
