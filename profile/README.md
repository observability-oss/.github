# Agent observability, from your coding agent

Open-source skills, plugins, and templates that connect **Claude Code** and
**GitHub Copilot** to the [Progress Observability Platform](https://www.telerik.com/ai-observability-platform)
— read traces, track cost, and build evals over MCP, without leaving your editor.

**Start here → [observability-oss.github.io](https://observability-oss.github.io)**

## What's in this org

| Repo | What it is |
|---|---|
| [progress-observability-plugin](https://github.com/observability-oss/progress-observability-plugin) | Six skills for Claude Code and VS Code / Copilot: `trace-triage`, `cost-report`, `coverage-gaps`, `generate-eval`, `health-check`, and `scaffold-agent`. One read-only MCP connection underneath. |
| [dotnet-agent-starter](https://github.com/observability-oss/dotnet-agent-starter) | A .NET agent on Microsoft Agent Framework + Azure OpenAI, instrumented with the Progress SDK — clone it, add keys, and your first traces are in the platform. |
| [observability-oss.github.io](https://github.com/observability-oss/observability-oss.github.io) | The hub: [docs for every skill](https://observability-oss.github.io/docs.html) and a free, browser-only [LLM-as-a-Judge eval builder](https://observability-oss.github.io/eval-builder.html). |

## Install (Claude Code)

```
/plugin marketplace add observability-oss/progress-observability-plugin
/plugin install progress-observability@progress-observability
```

Then `/health-check` to verify your setup, and you're in the loop:
**triage a failure → find the eval gap → build the judge → track the cost.**

## Get involved

Using these tools, or want a say in what gets built next? Reach the maintainer
on [LinkedIn](https://www.linkedin.com/in/lyuata/) or Discord (`Lyubomir Atanasov`).

---

*Independent community project — not affiliated with or endorsed by Progress
Software. MIT-licensed.*
