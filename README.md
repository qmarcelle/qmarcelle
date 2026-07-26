# Qwynn Marcelle

I build **repository intelligence for coding agents**.

I’m the founder of [Marcelle Labs](https://marcellelabs.io) and the creator of [Vreko](https://vreko.dev). Vreko turns repository structure, history, and constraints into durable, machine-readable evidence that helps agents make better engineering decisions.

The open substrate beneath that work is **[workspace.json](https://workspacejson.dev)**—a portable specification for describing what agents need to understand about a codebase without repeatedly rediscovering it.

## What I’m building

- **[Vreko CLI](https://github.com/vreko-dev/vreko-cli)**  
  Local-first repository intelligence and agent-facing development workflows.

- **[agents-audit](https://github.com/workspace-json/agents-audit)**  
  The reference producer, validator, and CLI for `workspace.json`.

- **[Codex MCP](https://github.com/workspace-json/codex-mcp)**  
  Deterministic repository evidence and change-scope safeguards for Codex.

- **[SOPR MCP](https://github.com/vreko-dev/sopr-mcp)**  
  Research and tooling for reducing agent tool-selection overhead through structured routing.

## Current focus

- Machine-readable repository context
- MCP servers and agent interoperability
- Evidence-driven change safeguards
- Repository history and co-change intelligence
- Agent memory, routing, and context efficiency
- TypeScript, Node.js, Next.js, VS Code, and GitHub Actions

## Open-source approach

I favor small, compatibility-first contributions that solve a maintainer’s existing problem before proposing a broader integration.

A recent example: my additive `workspace.json` compatibility change for [Buildomator](https://github.com/buildomator/buildomator/pull/15) shipped in v3.4.6 with the original authorship and regression coverage preserved.

I’m currently exploring reporter and adapter boundaries where established analysis tools can produce portable repository evidence without taking a dependency on the full `workspace.json` ecosystem.

## Working thesis

> Agents should not have to rediscover the same repository facts every session—and safety-critical decisions should be grounded in inspectable evidence, not prompt folklore.

## Connect

- [Vreko](https://vreko.dev)
- [workspace.json](https://workspacejson.dev)
- [Marcelle Labs](https://marcellelabs.io)
