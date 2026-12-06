# NIH NLM PubMed Biomedical Articles (39.92M Articles, 2026) (Python CLI & Loader)

Zero dependency Python loader and CLI for the 5,000 row open sample of **39,918,826 verified records** from SpecStream ([https://specstream.ai/data/pubmed](https://specstream.ai/data/pubmed)).

## Open dataset mirrors

* **Hugging Face:** [https://huggingface.co/datasets/SpecStreamAI/nih-pubmed-biomedical-articles-2026](https://huggingface.co/datasets/SpecStreamAI/nih-pubmed-biomedical-articles-2026)
* **Kaggle:** [https://www.kaggle.com/datasets/specstream/nih-pubmed-biomedical-articles-2026](https://www.kaggle.com/datasets/specstream/nih-pubmed-biomedical-articles-2026)
* **Full live index (39,918,826 records):** [https://specstream.ai/data/pubmed](https://specstream.ai/data/pubmed)
* **Free browser lookup tool:** [https://specstream.ai/tools/pubmed-biomedical-lookup](https://specstream.ai/tools/pubmed-biomedical-lookup)

## Quick start

```bash
python3 cli.py --limit 10
python3 cli.py --query "keyword" --limit 20
```

## Full API, MCP server, and Pro Pass

* **$2 free API credit (no card):** [https://specstream.ai/signup](https://specstream.ai/signup) ($1/1,000 fast search, $0.80/1,000 extract)
* **Monthly Pro Pass ($49/mo):** [https://specstream.ai/v1/billing/credit-plans/checkout?plan=starter](https://specstream.ai/v1/billing/credit-plans/checkout?plan=starter)
* **MCP server:** `npx -y @specstream/mcp-server`

Zero PII: zero personal emails, zero personal phone numbers, zero sole traders.
