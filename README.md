# Litmiq

Litmiq is a free security scanner for MCP servers and AI agents. It runs static analysis on public GitHub repositories, grades them from A+ to F, and publishes a scorecard with the review signals it found.

**[Scan a repository](https://litmiq.com/)** · **[Security Index](https://litmiq.com/directory/)** · **[litmiq.com](https://litmiq.com)**

Findings are pattern-based review signals for human review, not proof of exploitability and not a certification.

## Projects

- [mcp-security-scanner](https://github.com/litmiq/mcp-security-scanner): MIT-licensed static security scanner, CLI and GitHub Action for MCP servers and AI agents. It fails CI when the score drops below a threshold. Docs: [GitHub Action](https://litmiq.com/github-action/).
- [guard](https://github.com/litmiq/guard): Apache 2.0 open-source MCP runtime firewall. It sits between AI agents and MCP servers and checks each tool call against your policy: server grades, secret redaction, destinations and the lethal trifecta. It is a control layer that lowers risk, not a guarantee. Install with `npx github:litmiq/guard wrap claude`. Docs: [litmiq.com/guard](https://litmiq.com/guard/).
- [llm-reliability-benchmark](https://github.com/litmiq/llm-reliability-benchmark): CC BY 4.0 dataset from the earlier LLM Reliability Benchmark 2026 (12 open models, 40 deterministic tests, measured 12 November 2026).

## Resources

- [2026 MCP and AI Agent Security Benchmark](https://litmiq.com/report/mcp-security-2026/)
- [MCP Server Security Checklist](https://litmiq.com/mcp-security-checklist/)
- [Litmiq MCP Security Server](https://litmiq.com/mcp): remote MCP server at `https://litmiq.com/api/mcp`, no API key needed

## Contact

hello@litmiq.com
