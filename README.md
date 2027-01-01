# Litmiq

Litmiq is a security grading and monitoring platform for Model Context Protocol (MCP) servers and AI agents. It scans repositories for static security review signals, publishes A+ to F scorecards and an open specification, enforces runtime tool-call policy with Guard, and monitors teams' MCP inventories continuously.

**[Scan a repository](https://litmiq.com/)** · **[Security Index](https://litmiq.com/directory/)** · **[MCP-Score v1.0](https://github.com/litmiq/mcp-score)** · **[Public MCP Server](https://litmiq.com/mcp)** · **[litmiq.com](https://litmiq.com)**

> Findings are static review signals for human review, not proof of exploitability and not a certification.

## Pinned Projects

- **[mcp-score](https://github.com/litmiq/mcp-score)**: Open specification (**MCP-Score v1.0**) for grading MCP servers and AI agents from A+ to F. Text CC-BY-4.0, reference code Apache-2.0. Web edition: [litmiq.com/methodology](https://litmiq.com/methodology/).
- **[mcp-security-scanner](https://github.com/litmiq/mcp-security-scanner)**: MIT-licensed static security scanner, CLI, GitHub Action, `AGENTS.md` rules, and Claude Code skill for MCP servers and AI agents. Docs: [litmiq.com/github-action](https://litmiq.com/github-action/).
- **[guard](https://github.com/litmiq/guard)**: Apache-2.0 open-source MCP runtime firewall enforcing grade gates, secret redaction, egress rules, lethal trifecta checks, and approvals on every tool call. Docs: [litmiq.com/guard](https://litmiq.com/guard/).
- **[mcp-security-server](https://github.com/litmiq/mcp-security-server)**: Official remote MCP server (`com.litmiq/litmiq` on the Official MCP Registry) at `https://litmiq.com/api/mcp`, no API key required.
- **[vscode-litmiq](https://github.com/litmiq/vscode-litmiq)**: Security grades and risky-setting checks for MCP servers in VS Code, Cursor, and Claude config files.
- **[integrations](https://github.com/litmiq/integrations)**: Free CI, Kubernetes, Terraform, LangChain, CrewAI, n8n, and SIEM integrations for MCP security grading.

## Open Datasets

- **Hugging Face:** [litmiq/mcp-security-index](https://huggingface.co/datasets/litmiq/mcp-security-index) (CC-BY-4.0)
- **Kaggle:** [litmiq/litmiq-mcp-and-ai-agent-security-index](https://www.kaggle.com/datasets/litmiq/litmiq-mcp-and-ai-agent-security-index) (CC-BY-4.0)

## Public APIs and Resources

- **Grades API:** `https://litmiq.com/api/v1/grade` (OpenAPI: [litmiq.com/openapi.json](https://litmiq.com/openapi.json))
- **Public MCP Server:** `https://litmiq.com/api/mcp` (Workspace OAuth MCP: `https://app.litmiq.com/mcp`)
- **2026 MCP & AI Agent Security Benchmark:** [litmiq.com/report/mcp-security-2026](https://litmiq.com/report/mcp-security-2026/)
- **Coding Agents Docs:** [litmiq.com/coding-agents](https://litmiq.com/coding-agents/)

## Contact

hello@litmiq.com
