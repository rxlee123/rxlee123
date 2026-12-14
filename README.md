# RannyX
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Start with agent CI
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[Use this template](https://github.com/rxlee123/ai-agent-ci-template/generate)** — [ai-agent-ci-template](https://github.com/rxlee123/ai-agent-ci-template) runs Python tests, MCP checks, LLM budgets, retrieval quality gates and structured prompt comparisons on pull requests. Try `make check` with recorded samples and no model keys.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[agent-ci-mcp-server](https://github.com/rxlee123/agent-ci-mcp-server)** — run four local checks from Claude Desktop or Cursor: agent regressions, token costs, retrieval scores and MCP manifests. [Copy the client config](https://rxlee123.github.io/#start).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Official MCP Registry + GHCR servers
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
All ten servers are listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/) and shipped as public OCI images. Run any of them with `docker run -i --rm`, or inspect and deploy any of them from the [Glama listing set](https://glama.ai/mcp/servers?query=rxlee123) (one page per server, each with an [MCP Inspector](https://glama.ai/mcp/inspector) hand-off):
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/agent-ci-mcp-server](https://github.com/rxlee123/agent-ci-mcp-server)** — `ghcr.io/rxlee123/agent-ci-mcp-server:1.0.3`
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/mcp-guard-mcp-server](https://github.com/rxlee123/mcp-guard-mcp-server)** — `ghcr.io/rxlee123/mcp-guard-mcp-server:1.0.2`
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/rag-eval-mcp-server](https://github.com/rxlee123/rag-eval-mcp-server)** — `ghcr.io/rxlee123/rag-eval-mcp-server:1.0.3` (retrieval metrics, chunk audits, groundedness scoring, run diffs)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/mcp-migration-report](https://github.com/rxlee123/mcp-migration-report)** — `ghcr.io/rxlee123/mcp-migration-report:1.0.5`
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/repomemguard](https://github.com/rxlee123/repomemguard)** — `ghcr.io/rxlee123/repomemguard:1.0.4`
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/llm-cost-mcp-server](https://github.com/rxlee123/llm-cost-mcp-server)** — `ghcr.io/rxlee123/llm-cost-mcp-server:1.0.3`; try the [LLM Cost Calculator](https://rxlee123.github.io/tools/llm-cost-calculator.html), [LLM Cost Kit · $19](https://rxlee3.gumroad.com/l/qnrdk) or [5-in-1 Suite · $39](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/prompt-diff-mcp-server](https://github.com/rxlee123/prompt-diff-mcp-server)** — `ghcr.io/rxlee123/prompt-diff-mcp-server:1.0.2` (prompt diffs, schema compatibility, structured-output validation, guardrail audits); try the [Prompt Diff Sandbox](https://rxlee123.github.io/tools/prompt-diff-sandbox.html) or the MIT [prompt-diff-core](https://github.com/rxlee123/prompt-diff-core). Prompt Diff is not part of the [$39 5-in-1 Suite](https://rxlee3.gumroad.com/l/qklfjg) — it ships as the separate MIT `prompt-diff-action`.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/agent-trace-mcp-server](https://github.com/rxlee123/agent-trace-mcp-server)** — `ghcr.io/rxlee123/agent-trace-mcp-server:1.0.4`; try the [Agent Trace Waterfall](https://rxlee123.github.io/tools/agent-trace-waterfall.html), MIT [agent-trace-core](https://github.com/rxlee123/agent-trace-core) and [agent-trace-action](https://github.com/rxlee123/agent-trace-action). AgentTrace is not inside the [$39 5-in-1 Suite](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/mcp-server-starter-core](https://github.com/rxlee123/mcp-server-starter-core)** — `ghcr.io/rxlee123/mcp-server-starter-core:1.0.5` (zero-dependency Python MCP server to fork as your own tool base); pair it with the [MCP Server Production Starter Kit · $19](https://rxlee3.gumroad.com/l/cjxqmp) or the [$39 5-in-1 Suite](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **[io.github.rxlee123/agent-eval-mcp-server](https://github.com/rxlee123/agent-eval-mcp-server)** — `ghcr.io/rxlee123/agent-eval-mcp-server:1.0.5` (offline golden evaluations and regression checks); compare runs in the [Agent Eval Diff](https://rxlee123.github.io/tools/agent-eval-diff.html), use the MIT [agent-eval-core](https://github.com/rxlee123/agent-eval-core), or get the [AgentEval Kit · $19](https://rxlee3.gumroad.com/l/zslfej) and the [$39 5-in-1 Suite](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Use these Docker commands in a terminal or configure them in `.mcp.json`, Claude Desktop, or Cursor (`command: "docker"`, `args: ["run", "-i", "--rm", "ghcr.io/rxlee123/<server>:<version>"]`). Upgrade to [MCP Guard Pro · $15](https://rxlee3.gumroad.com/l/qbytca), the [RAG Eval Pro Kit · $19](https://rxlee3.gumroad.com/l/svysul) or the [5-in-1 Complete Suite · $39](https://rxlee3.gumroad.com/l/qklfjg); other individual Pro Kits are $19. Try the same retrieval metrics in the [free RAG eval sandbox](https://rxlee123.github.io/tools/rag-eval-sandbox.html).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## RannyX AI Agent & MCP Engineering Suite
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
All seven Python cores run locally under MIT. [Compare the free cores and optional Pro kits](https://rxlee123.github.io/). **9 live products on Gumroad:** seven individual kits and two bundles, each a one-time purchase.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| MIT core | What it checks | Pro kit (USD) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| --- | --- | --- |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [mcp-guard-core](https://github.com/rxlee123/mcp-guard-core) | Checks tool names and read paths against a local policy before dispatch. | [MCP Guard & Eval · $15](https://rxlee3.gumroad.com/l/qbytca) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [agent-eval-core](https://github.com/rxlee123/agent-eval-core) | Compares recorded tool calls with an expected sequence and reports mismatches as JSON for CI. | [AgentEval CI · $19](https://rxlee3.gumroad.com/l/zslfej) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [mcp-server-starter-core](https://github.com/rxlee123/mcp-server-starter-core) | Runs a local MCP server and checks five protocol expectations over stdio. | [MCP Server Production Starter · $19](https://rxlee3.gumroad.com/l/cjxqmp) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [llm-cost-core](https://github.com/rxlee123/llm-cost-core) | Estimates token spend from JSONL usage logs. | [LLM Cost & Retry-Storm Profiler · $19](https://rxlee3.gumroad.com/l/qnrdk) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [rag-eval-core](https://github.com/rxlee123/rag-eval-core) | Measures Recall@k and MRR@k on recorded search results. | [RAG & Chunking Eval · $19](https://rxlee3.gumroad.com/l/svysul) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [agent-trace-core](https://github.com/rxlee123/agent-trace-core) | Validates recorded spans and shows a timeline of tool calls. | [AgentTrace Pro Kit · $19](https://rxlee3.gumroad.com/l/bnngl) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [prompt-diff-core](https://github.com/rxlee123/prompt-diff-core) | Checks saved JSON outputs against a schema. | [PromptDiff Pro Kit · $19](https://rxlee3.gumroad.com/l/xeobr) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| **Complete 5-in-1 Suite Bundle** | The first five kits above, without AgentTrace or PromptDiff. | [Buy the bundle · $39](https://rxlee3.gumroad.com/l/qklfjg) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| **7-in-1 All-Access Suite** | All seven kits, including AgentTrace and PromptDiff. Save $80 compared with buying separately. | [Get all seven · $49](https://rxlee3.gumroad.com/l/memccg) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
The [homepage server section](https://rxlee123.github.io/#servers) includes Docker commands and the ten-server `.mcp.json` snippet, alongside the [$15 MCP Guard](https://rxlee3.gumroad.com/l/qbytca), [$19 RAG Eval](https://rxlee3.gumroad.com/l/svysul), and [$39 Complete 5-in-1 Suite](https://rxlee3.gumroad.com/l/qklfjg). See `#services` for fixed-scope RannyX Studio work and the [MCP Migration Diff tool](https://rxlee123.github.io/tools/mcp-migration-diff.html).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Engineering Guides
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- Plan a nightly suite and a smaller pull-request check with the [AI Agent Eval Sample-Size & CI Cost Planner](https://rxlee123.github.io/tools/agent-eval-suite-planner.html). It runs in your browser.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- Estimate sample size, CI cost and parallel runtime with [Gist #23: `agent_eval_power_calc.py`](https://gist.github.com/rxlee123/4bc55aa1eb02680cf772154713ea29e0) (Python 3.10+, standard library only).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Test an MCP read policy and response masking](https://github.com/rxlee123/mcp-guard-core/blob/main/docs/guides/mcp-guard-adversarial-testing.md) · [Gist](https://gist.github.com/rxlee123/83c741e1ec8a609e9831c68a030f5f8c)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Catch a missing retry with an ordered tool trace](https://github.com/rxlee123/agent-eval-core/blob/main/docs/guides/agent-eval-ci-regression-gates.md) · [Gist](https://gist.github.com/rxlee123/81c4d2f3183ae8e303b00d1e8dd15867)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Catch a retry storm that passes a dollar budget](https://github.com/rxlee123/llm-cost-core/blob/main/docs/guides/llm-cost-retry-storm-ci-gates.md) · [Gist](https://gist.github.com/rxlee123/cacb2466c7ff126f2214d3a2936a5926)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Catch a chunking regression that Recall@3 and MRR miss](https://github.com/rxlee123/rag-eval-core/blob/main/docs/guides/rag-chunking-eval-ci-gates.md) · [Gist](https://gist.github.com/rxlee123/ef1b7b21bccb4a49c3aac871a2c43433)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Check the same MCP tool contract over stdio and HTTP POST](https://github.com/rxlee123/mcp-server-starter-core/blob/main/docs/guides/mcp-server-production-contracts.md) · [Gist](https://gist.github.com/rxlee123/544489eedc1ab6bcd2bac57947056627)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Find the slow step in a multi-step agent tool loop](https://github.com/rxlee123/agent-trace-core/blob/main/docs/guides/agent-trace-flamegraph-debugging.md) · [Gist](https://gist.github.com/rxlee123/19b337175333c36934224767084049de)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- Audit OpenTelemetry agent traces for slow spans and token costs with [Gist: `otel_agent_trace_audit.py`](https://gist.github.com/rxlee123/be57248c9ad90f9885aee3e291ab5961) (Python standard library).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Catch structured-output regressions across prompt versions in CI](https://github.com/rxlee123/prompt-diff-core/blob/main/docs/guides/prompt-diff-structured-output-ci.md) · [Gist](https://gist.github.com/rxlee123/24abad096a56dc90cf65575911dace48)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- Generate Docker configs for Claude Desktop, Cursor, VS Code, Windsurf or Cline with [Gist #22: `mcp_client_config_gen.py`](https://gist.github.com/rxlee123/cfa4d60e3a15b285dba38f2f7d2155d0) (Python 3.10+, standard library only).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Test any MCP server's stdio contract with a stdlib-only JSON-RPC harness](https://github.com/rxlee123/mcp-server-starter-core) · [Gist: `mcp_stdio_harness.py`](https://gist.github.com/rxlee123/aaf2970d3edab0b02518839c84a1ce0c)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Gate agent PRs on schema drift, cost, and retry ratio with one workflow](https://github.com/rxlee123/prompt-diff-mcp-server) · [Gist: `agent-gates.yml`](https://gist.github.com/rxlee123/f07b02252b4582c448b61f45a00ab016)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Free Interactive Browser Tools
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
[Try all tools in your browser](https://rxlee123.github.io/tools/) with sample data loaded. No sign-up, no uploads.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Agent & Prompt Eval Diff](https://rxlee123.github.io/tools/agent-eval-diff.html): compare pass rates, latency and tokens by case ID and export a Markdown regression report.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Agent Trace Waterfall](https://rxlee123.github.io/tools/agent-trace-waterfall.html): profile overlapping LLM, tool and retrieval calls from JSON or OpenTelemetry and estimate token costs.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Agent CI Workflow Config Builder](https://rxlee123.github.io/tools/agent-ci-config-builder.html): generate CI workflow and `.mcp.json` for all ten live registry servers.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [LLM Token Cost & Retry-Storm Calculator](https://rxlee123.github.io/tools/llm-cost-calculator.html): monthly spend and retry waste per model.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [RAG Recall@k, MRR & nDCG@k Evaluator](https://rxlee123.github.io/tools/rag-eval-sandbox.html): per-query retrieval scores from JSON or JSONL.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [RAG Chunking & Context-Window Budget Visualizer](https://rxlee123.github.io/tools/rag-chunk-visualizer.html): compare four chunking strategies, inspect overlap and estimate token usage.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Multi-Client Config Generator](https://rxlee123.github.io/tools/mcp-client-config-generator.html): choose servers once and copy the JSON for Claude Desktop, Cursor, VS Code, Windsurf or Cline.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP JSON-RPC Debugger](https://rxlee123.github.io/tools/mcp-jsonrpc-debugger.html): spot unmatched IDs and malformed errors in stdio traces. [Offline Python linter](https://gist.github.com/rxlee123/b56d9a56025f1196ecb3f33c78b92141).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Tool Description Quality (TDQS) Scorer](https://rxlee123.github.io/tools/mcp-tdqs-scorer.html): find vague descriptions and missing examples in `tools/list` JSON. [Offline Python CLI](https://gist.github.com/rxlee123/2a8983b7045db001c60e654a8358eb1c).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Tool-Schema Contract Linter](https://rxlee123.github.io/tools/mcp-schema-linter.html): checks a tools/list manifest for schema and naming errors.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Server Security & Threat-Model Readiness Auditor](https://rxlee123.github.io/tools/mcp-security-auditor.html): review server controls before deployment.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Guard Policy Simulator](https://rxlee123.github.io/tools/mcp-guard-policy-simulator.html): try an MCP tool call against a local policy.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Manifest Validator](https://rxlee123.github.io/tools/mcp-manifest-validator.html): validate an MCP manifest interactively in your browser.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [MCP Breaking-Change & Migration Diff](https://rxlee123.github.io/tools/mcp-migration-diff.html): compare tools/list versions and export an upgrade checklist.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Prompt & JSON Schema Diff Sandbox](https://rxlee123.github.io/tools/prompt-diff-sandbox.html): diff base vs candidate prompts and JSON schemas, flag dropped {{variables}} and breaking schema changes, validate a sample output.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [LLM Prompt Diff & Regression Checker](https://rxlee123.github.io/tools/prompt-diff-checker.html): compare prompts offline for free and copy a Markdown PR summary.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Recent shipped builds — verified proof metrics
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **RepoMemGuard** — Meko `1.20261210.0` local MCP live E2E verified (`112e062f`); [live demo](https://rxlee123.github.io/repomemguard/), [Official MCP Registry](https://registry.modelcontextprotocol.io/) and `ghcr.io/rxlee123/repomemguard` image; listed on Glama.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **AgentGuard** — `sentry-sdk 3.1.0` span envelopes (`137bda0`); reduced input tokens **92.8%** (`3,863 → 278`) and retries **40 → 0**. [Live demo](https://rxlee123.github.io/agentguard-sentry-trace/) · [source repository](https://github.com/rxlee123/agentguard-sentry-trace).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- **HandoffGuard** — Atlassian Forge Production `v2.0.0` (`b7978813`); [source repository](https://github.com/rxlee123/handoffguard-forge-mcp).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Explore the [live AgentGuard demo](https://rxlee123.github.io/agentguard-sentry-trace/) and its [source repository](https://github.com/rxlee123/agentguard-sentry-trace). Browse our [10/10 live Glama directory listings](https://glama.ai/mcp/servers?query=rxlee123) or read [Gist #15: `mcp_security_audit.py`](https://gist.github.com/rxlee123/e5c9d77b58f7a62892fae62d1cdba23b).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## LLM retry-storm tools
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Retry-Storm Simulator](https://rxlee123.github.io/tools/llm-retry-storm-simulator.html) · [Stdlib audit CLI gist](https://gist.github.com/rxlee123/78c0ff33c2f18c1aa8094c0d263766ac)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Latest open-source tools
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [mcp-migration-report](https://github.com/rxlee123/mcp-migration-report) — offline MCP breaking-change CLI.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [VS Code MCP Manifest Guard](https://github.com/rxlee123/vscode-mcp-manifest-guard) — local manifest validation extension.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Interactive tools](https://rxlee123.github.io/tools/) · [Complete Suite · $39](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [prompt-diff-core](https://github.com/rxlee123/prompt-diff-core) — MIT prompt and JSON schema diff library with a CI gate.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Free MIT GitHub Actions (CI Gates)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Open a workflow example to see the required files and configure thresholds.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| CI gate | Workflow example | Optional upgrade |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| --- | --- | --- |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| AgentEval CI Regression Gate | [`rxlee123/agent-eval-action@v1`](https://github.com/rxlee123/agent-eval-action) | [AgentEval Pro Kit · $19](https://rxlee3.gumroad.com/l/zslfej) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| LLM Token Budget & Retry-Storm Gate | [`rxlee123/llm-cost-gate-action@v1`](https://github.com/rxlee123/llm-cost-gate-action) | [LLM Cost Pro Kit · $19](https://rxlee3.gumroad.com/l/qnrdk) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| RAG Recall/MRR/nDCG CI Gate | [`rxlee123/rag-eval-action@v1`](https://github.com/rxlee123/rag-eval-action) | [RAG Eval Pro Kit · $19](https://rxlee3.gumroad.com/l/svysul) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| MCP Contract Lint | [`rxlee123/mcp-contract-lint-action@v1`](https://github.com/rxlee123/mcp-contract-lint-action) | [MCP Server Production Starter · $19](https://rxlee3.gumroad.com/l/cjxqmp) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| Prompt Diff Structured Output Gate | [`rxlee123/prompt-diff-action@v1`](https://github.com/rxlee123/prompt-diff-action) | [PromptDiff Pro Kit · $19](https://rxlee3.gumroad.com/l/xeobr) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| Agent Trace Loop & Latency Gate | [`rxlee123/agent-trace-action@v1`](https://github.com/rxlee123/agent-trace-action) | [AgentTrace Pro Kit · $19](https://rxlee3.gumroad.com/l/bnngl) |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
[Complete 5-in-1 Suite · $39](https://rxlee3.gumroad.com/l/qklfjg) · [7-in-1 All-Access Suite with AgentTrace and PromptDiff · $49](https://rxlee3.gumroad.com/l/memccg)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Live Apify Store Data Monitors ($0.003/event)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Run a monitor from the [RannyX Apify Store](https://apify.com/rannyx):
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [Grants.gov opportunities](https://apify.com/rannyx/public-grants-opportunity-monitor) · [ClinicalTrials.gov study updates](https://apify.com/rannyx/clinicaltrials-monitor) · [Federal Register notices](https://apify.com/rannyx/us-federal-register-monitor)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [FDA recalls](https://apify.com/rannyx/openfda-recall-monitor) · [OpenAlex research papers](https://apify.com/rannyx/openalex-research-monitor)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Compare monthly costs for different schedules with the [Apify PPE & Data-Monitor Cost Calculator](https://rxlee123.github.io/tools/apify-ppe-roi-calculator.html).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Export new or changed records as Markdown, JSON, or Slack payloads with [Gist #21: `apify_monitor_client.py`](https://gist.github.com/rxlee123/dc73348be760a32b989b89b13afc5f38) (Python standard library).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Data & research monitors
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [SEC EDGAR Monitor](https://github.com/rxlee123/sec-edgar-monitor) — monitor SEC filings.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [arXiv Research Monitor](https://github.com/rxlee123/arxiv-research-monitor) — monitor arXiv research.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [US Treasury Monitor](https://github.com/rxlee123/us-treasury-monitor) — monitor Treasury data.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| Project | Tracks | License |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| --- | --- | --- |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [public-grants-opportunity-monitor](https://github.com/rxlee123/public-grants-opportunity-monitor) | Grants.gov funding opportunities and deadlines | Unspecified |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [us-federal-register-monitor](https://github.com/rxlee123/us-federal-register-monitor) | Federal rules, proposals and comment deadlines | MIT |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [clinicaltrials-monitor](https://github.com/rxlee123/clinicaltrials-monitor) | ClinicalTrials.gov recruitment and study updates | MIT |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [openfda-recall-monitor](https://github.com/rxlee123/openfda-recall-monitor) | FDA food, drug and device recalls | MIT |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [openalex-research-monitor](https://github.com/rxlee123/openalex-research-monitor) | OpenAlex papers, citations and funding | MIT |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
| [pypi-npm-package-monitor](https://github.com/rxlee123/pypi-npm-package-monitor) | Python and npm packages | MIT |
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Fixed-scope studio services
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
The RannyX Engineering Studio takes a small number of fixed-scope MCP and agent-eval engagements, delivered asynchronously over GitHub or email: MCP Server Audit & Security Hardening, Agent CI & Eval Setup, and MCP Schema Migration Audit. Async intake only, transparent AI-assisted delivery, written quote before work starts. See the [scope and intake details](https://rxlee123.github.io/#services), or self-serve immediately with the [MCP Guard Starter · $15](https://rxlee3.gumroad.com/l/qbytca) / [5-in-1 Complete Suite · $39](https://rxlee3.gumroad.com/l/qklfjg).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
## Hackathon & tooling projects (MIT)
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [qnx8-build-matrix](https://github.com/rxlee123/qnx8-build-matrix) compares QNX 8 builds across targets.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [handoffguard-forge-mcp](https://github.com/rxlee123/handoffguard-forge-mcp) checks Jira issues for handoff and release readiness.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
- [repomemguard](https://github.com/rxlee123/repomemguard) stores engineering notes across sessions through an MCP server and CLI.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Context tools: [Gist #24 — rag_chunk_audit.py](https://gist.github.com/rxlee123/2aab5d272cfcfad0874947cb269df134) · [Gist #25 — llm_context_pack_audit.py](https://gist.github.com/rxlee123/4a3962216671001a1d60c12f3ebbd478).
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.

Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
Tool #20: [LLM Context-Window Packer](https://rxlee123.github.io/tools/llm-context-window-packer.html) — fit prompts, RAG context, and tool output to a model budget.
Use [`agent_slo_burn_rate.py`](https://gist.github.com/rxlee123/6ae0f78da9bf10afd88d95822bcaa450) to check how quickly an agent is consuming its SLO error budget.
