# ai-news-digest

[![Weekly digest](https://github.com/AmeesAnsari/ai-news-digest/actions/workflows/weekly.yml/badge.svg)](https://github.com/AmeesAnsari/ai-news-digest/actions/workflows/weekly.yml) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A weekly digest of news on **AI agents, automation, models, safety, infrastructure and retrieval**, built automatically from 10 public RSS/Atom feeds by a GitHub Action every Monday.

<!-- latest:start -->
**Latest: [23 Nov 2026](digests/2026-11-23.md)**

- [How to build and maintain an agentic evaluation](https://huggingface.co/blog/agentic-evals) · Hugging Face
- [Here are the top AI agents that can live in your text messages](https://techcrunch.com/2026/11/21/all-the-ai-agents-that-can-live-in-your-text-messages/) · TechCrunch AI
- [New in AWS Quick: More capable flows, an updated web experience, and agents that work together](https://aws.amazon.com/blogs/machine-learning/new-in-aws-quick-more-capable-flows-an-updated-web-experience-and-agents-that-work-together/) · AWS Machine Learning
- [Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) · Google AI
- [Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/) · NVIDIA
<!-- latest:end -->

All past issues are in [`digests/`](digests/).

## How it works

1. [`digest.py`](digest.py) fetches every feed in [`feeds.json`](feeds.json) in parallel.
2. It keeps stories from the last 7 days, removes duplicates (same link, ignoring tracking parameters) and drops anything that matches none of the topics.
3. Topics are assigned by keyword (see `TOPICS` in `digest.py`), and each feed is capped at 4 stories so one busy blog can't take over.
4. It writes `digests/<date>.md` and refreshes the "Latest" block above.
5. [The workflow](.github/workflows/weekly.yml) commits the result.

Standard library only: no dependencies, nothing to install.

## Run it yourself

```bash
python digest.py --dry-run            # print this week's digest
python digest.py --days 3             # last 3 days, write files
python -m unittest -v                 # tests use fixtures, no network
```

Add a source by appending `{"name": ..., "url": ...}` to `feeds.json`. A feed that fails is logged and skipped; the run fails only if every feed is down.

## Limits

Topic tagging is keyword-based, so it is fast and transparent but literal: a story that mentions "security" in a business context lands under *Safety & security*. Swapping `tag()` for a small classifier or an LLM call would be the natural next step.

## Sources

OpenAI · Google AI · Hugging Face · Microsoft AI · AWS Machine Learning · NVIDIA · Berkeley AI Research · Simon Willison · MIT Technology Review · TechCrunch AI

Headlines and short excerpts link back to the original articles; all content belongs to its publishers.

## License

MIT (the code). Linked articles belong to their publishers.
