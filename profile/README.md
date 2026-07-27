# observability-oss

Open-source tools for **AI agent observability** — plugins, skills, and starter
templates that connect coding agents (Claude Code, GitHub Copilot, and ~70 more
via skills.sh) to the
[Progress Observability Platform](https://www.telerik.com/ai-observability-platform):
read traces, track cost, and build evals over MCP, straight from your editor.

> Independent community project — not affiliated with, or endorsed by, Progress Software.

## Start here

**[observability-oss.github.io](https://observability-oss.github.io)** — docs, install
paths, and a free in-browser [LLM-as-a-Judge eval builder](https://observability-oss.github.io/eval-builder.html).

```
/plugin marketplace add observability-oss/progress-observability-plugin
/plugin install progress-observability@progress-observability
```

or, for any other coding agent: `npx skills add observability-oss/progress-observability-plugin`

## What's in the org

| Repo | What it is |
|---|---|
| [progress-observability-plugin](https://github.com/observability-oss/progress-observability-plugin) | Seven skills over one MCP connection — **instrument-agent** (retrofit observability onto an existing Python/TypeScript/.NET agent), **scaffold-agent** (new instrumented .NET agent), **health-check**, **trace-triage**, **cost-report**, **coverage-gaps**, **generate-eval** — packaged for Claude Code, Copilot, and skills.sh |
| [dotnet-agent-starter](https://github.com/observability-oss/dotnet-agent-starter) | .NET agent template on Microsoft Agent Framework + Azure OpenAI, instrumented with the Progress SDK — clone it, or let `/scaffold-agent` tailor it |
| [observability-oss.github.io](https://github.com/observability-oss/observability-oss.github.io) | The hub site |

Everything is tested continuously: private fixture repos run the skills against
the live platform in CI every week, in all three languages.

## Maintainer

Lyubomir Atanasov — [LinkedIn](https://www.linkedin.com/in/lyuata/)

MIT licensed.
