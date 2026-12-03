# Mateen Rahmat

I'm an applied AI engineer focused on building, evaluating and deploying AI agents. I come from AI evaluation, so I care less about whether a demo works once and more about whether an agent keeps working after the next prompt, model or data change.

## Projects

Each project is a working, tested tool for customer support automation. All of them run offline in a mock mode, and every README reports measured results with clear labels.

| Project | What it does |
|---|---|
| [agent-eval-harness](https://github.com/Mateen-Rahmat/agent-eval-harness) | Evaluation framework for LLM agents: graders for outputs and tool calls, metrics, reports and a regression gate for CI. |
| [support-agent-reference](https://github.com/Mateen-Rahmat/support-agent-reference) | Support agent that looks up orders and issues refunds behind code-enforced guardrails, with traces and a 40-conversation eval suite. |
| [rag-eval-kit](https://github.com/Mateen-Rahmat/rag-eval-kit) | Help-centre Q&A with citations on Postgres and pgvector, measuring retrieval and answer quality across chunking strategies. |
| [prompt-regression-action](https://github.com/Mateen-Rahmat/prompt-regression-action) | GitHub Action that evaluates prompt changes on every pull request and comments the metric diff against main. |
| [mcp-tools-server](https://github.com/Mateen-Rahmat/mcp-tools-server) | TypeScript MCP server giving assistants read-only access to help articles, a sandboxed folder and SELECT-only SQL. |

## What I work on

- **Agent evaluation:** test sets, graders and LLM judges, and regression gates that block a bad change before it merges.
- **Tool-using agents:** agents that act on real systems, with confirmation gates, limits and traces around every action.
- **RAG quality:** measuring retrieval and grounded answers, and changing chunking and search based on the numbers.
- **Production readiness:** guardrails in code, input validation, CI, Docker and honest reporting of what a system cannot do yet.
