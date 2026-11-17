# Litmiq

A free, browser-based prompt evaluator. Paste a system prompt, add your own test cases, compare OpenAI model outputs side by side, and score them with a per-metric LLM judge. No signup. You bring your own OpenAI key; it stays in the browser and is sent only to OpenAI.

**[Open the app](https://litmiq.com/app)** · **[litmiq.com](https://litmiq.com)**

The tool itself is free. OpenAI bills API usage to your key. Honest limits: OpenAI models only, no CI plugin, no scheduling, and no production monitoring. For merge gates and CLI workflows, use something like [Promptfoo](https://www.promptfoo.dev/) or [DeepEval](https://github.com/confident-ai/deepeval). Litmiq is for interactive, side-by-side checks.

## Repositories

- [openai-evals-converter](https://github.com/litmiq/openai-evals-converter) — export OpenAI Platform Evals (scheduled shutdown 30 November 2026) and convert them to Promptfoo YAML, CSV, or a Litmiq suite. Guide: [migrate-from-openai-evals](https://litmiq.com/migrate-from-openai-evals)
- [llm-reliability-benchmark](https://github.com/litmiq/llm-reliability-benchmark) — CC BY 4.0 dataset for the [LLM Reliability Benchmark 2026](https://litmiq.com/llm-reliability-benchmark) (12 open models, 40 deterministic tests, measured 12 November 2026)

## Other public data

Released on the site under CC BY 4.0, with source files on each page:

- [AI Chatbot Failures 2026](https://litmiq.com/ai-chatbot-failures) — 61 verified customer-support incidents
- [State of LLM API Pricing 2026](https://litmiq.com/llm-api-pricing) — 81-model snapshot
- [Model deprecation tracker](https://litmiq.com/model-deprecation-tracker) — OpenAI, Anthropic, and Google dates as of 13 November 2026

## Contact

hello@litmiq.com
