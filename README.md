# Litmiq

A free, browser-based prompt evaluator. Paste a system prompt, add your own test cases, compare OpenAI model outputs side by side, and score them with a per-metric LLM judge. No signup. You bring your own OpenAI key; it stays in the browser and is sent only to OpenAI.

**[Open the app](https://litmiq.com/app)** · **[litmiq.com](https://litmiq.com)**

The tool itself is free. Providers bill API usage to your key. For merge gates and scheduled regression suites, use the open-source [litmiq-ci](https://github.com/litmiq/litmiq-ci) CLI, GitHub Action, and MCP connector (you bring your own keys). Litmiq is still primarily an interactive, side-by-side check in the browser.

## Repositories

- [litmiq-ci](https://github.com/litmiq/litmiq-ci) — CLI, GitHub Action (`litmiq/litmiq-ci@v1`) and MCP connector for regression suites. No dependencies; you bring your own provider keys.
- [openai-evals-converter](https://github.com/litmiq/openai-evals-converter) — export OpenAI Platform Evals (scheduled shutdown 30 November 2026) and convert them to Promptfoo YAML, CSV, or a Litmiq suite. Guide: [migrate-from-openai-evals](https://litmiq.com/migrate-from-openai-evals)
- [llm-reliability-benchmark](https://github.com/litmiq/llm-reliability-benchmark) — CC BY 4.0 dataset for the [LLM Reliability Benchmark 2026](https://litmiq.com/llm-reliability-benchmark) (12 open models, 40 deterministic tests, measured 12 November 2026)

## Other public data

Released on the site under CC BY 4.0, with source files on each page:

- [AI Chatbot Failures 2026](https://litmiq.com/ai-chatbot-failures) — 61 verified customer-support incidents
- [State of LLM API Pricing 2026](https://litmiq.com/llm-api-pricing) — 81-model snapshot
- [Model deprecation tracker](https://litmiq.com/model-deprecation-tracker) — OpenAI, Anthropic, and Google dates as of 13 November 2026

## Contact

hello@litmiq.com
