# Local LLM Text Processor -- n8n + Ollama (Free Version)

Run AI text processing entirely on your machine with this n8n Ollama workflow. No API keys, no costs, no data leaving your network. Summarize, extract key points, or classify text using a local LLM through Ollama.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Cost](https://img.shields.io/badge/cost-free-brightgreen)

---

## Why This Exists

Sending your text to OpenAI or Claude costs money and ships your data to someone else's servers. If you're processing internal docs, customer feedback, or anything sensitive -- you want that staying local.

This workflow connects n8n to Ollama running on your machine. You POST text, pick a task, and get structured results back. Zero API bills. Works offline.

## What It Does

Send a POST request with any text and one of three tasks:

| Task | What You Get Back |
|------|-------------------|
| `summarize` | 2-3 sentence summary |
| `extract` | JSON array of 5 key points |
| `classify` | Category (tech/business/health/science/other) + confidence score |

## Workflow Overview

```
Webhook --> Validate Input --> Build Prompt --> Ollama Generate --> Parse Response --> Respond
```

**6 nodes, straight pipeline:**
1. **Webhook** -- accepts POST requests with `{ "text": "...", "task": "..." }`
2. **Validate Input** -- checks required fields, enforces 5000 char limit
3. **Build Prompt** -- constructs task-specific prompt for the LLM
4. **Ollama Generate** -- sends prompt to local Ollama API (phi3 model)
5. **Parse Response** -- extracts and validates the LLM output
6. **Respond to Webhook** -- returns structured JSON response

## Setup (5 Minutes)

### 1. Install Ollama

Download from [ollama.com](https://ollama.com/) and install for your OS.

```bash
# Verify it's running
ollama --version
```

### 2. Pull the phi3 Model

```bash
ollama pull phi3
```

This downloads ~2.3GB. Once done, Ollama serves it at `http://localhost:11434`.

### 3. Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** > **Add workflow** > **Import from file**
3. Select `local-llm-text-processor-free.json`
4. Click **Save** then **Activate**

That's it. The webhook is live.

## Test It

### Summarize

```bash
curl -X POST http://localhost:5678/webhook/ollama-process \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Artificial intelligence has transformed how businesses operate. Machine learning models now handle everything from customer service chatbots to predictive analytics. Companies that adopt AI early gain significant competitive advantages in efficiency and decision-making speed.",
    "task": "summarize"
  }'
```

### Extract Key Points

```bash
curl -X POST http://localhost:5678/webhook/ollama-process \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Python 3.12 introduces several performance improvements including faster comprehensions, improved error messages, and better memory usage. The new type parameter syntax simplifies generic programming. Support for the Linux perf profiler has been added. Several deprecated modules have been removed.",
    "task": "extract"
  }'
```

### Classify

```bash
curl -X POST http://localhost:5678/webhook/ollama-process \
  -H "Content-Type: application/json" \
  -d '{
    "text": "The Federal Reserve held interest rates steady at its latest meeting, signaling potential cuts later this year as inflation shows signs of cooling.",
    "task": "classify"
  }'
```

### Example Response

```json
{
  "task": "summarize",
  "result": "AI has revolutionized business operations through ML models handling tasks from chatbots to analytics. Early adoption provides competitive advantages in efficiency and decision-making.",
  "model": "phi3",
  "processing_time_ms": 3420
}
```

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 4 GB free | 8 GB+ free |
| Disk | 3 GB (for phi3) | 5 GB+ |
| CPU | Any modern x86_64 | Multi-core |
| GPU | Not required | NVIDIA GPU speeds things up |
| n8n | v1.0+ | Latest |
| Ollama | v0.1.0+ | Latest |

## Free vs Full Version

| Feature | Free (This) | Full Version |
|---------|-------------|--------------|
| Tasks | summarize, extract, classify | + translate, rewrite, sentiment, custom prompts |
| Models | phi3 | phi3, mistral, llama3, codellama (switchable) |
| Batch processing | Single text | Process arrays of texts in one call |
| Output logging | None | Google Sheets auto-logging |
| Notifications | None | Slack/Discord delivery |
| Scheduled runs | Manual/webhook only | Cron-based scheduled processing |
| Error handling | Basic | Retry logic, fallback models, error notifications |
| Rate limiting | None | Built-in rate limiter |
| Response caching | None | Cache identical requests |

**[Get the Full Version on Gumroad](https://flowyantra.gumroad.com/l/local-llm-ollama)**

## Customization Tips

**Change the model:** Edit the "Ollama Generate" HTTP Request node. Replace `phi3` with any model you've pulled:

```bash
ollama pull mistral
ollama pull llama3
```

**Change the Ollama URL:** If Ollama runs on a different machine, update the URL in the HTTP Request node from `localhost:11434` to your server's address.

**Add new tasks:** Edit the "Build Prompt" Code node. Add a new entry to the `prompts` object with your custom prompt template.

## Troubleshooting

**"Connection refused" error:**
Ollama isn't running. Start it with `ollama serve` or check if the system service is active.

**Slow responses:**
phi3 runs on CPU by default. Expect 5-30 seconds depending on text length and hardware. A GPU cuts this to 1-3 seconds.

**"No response received" error:**
The 120-second timeout was hit. Your text might be too long for your hardware. Try shorter text or a smaller model.

**Ollama returns garbage:**
Some models handle structured output (JSON) better than others. phi3 is solid for this. If you swap models, test the extract and classify tasks first.

## More FlowYantra Templates

- [Video Processing Pipeline](https://github.com/flowyantra-dev/video-pipeline) -- Automated video-to-content workflow
- [Stripe Payment Notifier](https://github.com/flowyantra-dev/stripe-payment-notifier-n8n) -- Real-time Stripe payment alerts
- [Blog to Social AI](https://github.com/flowyantra-dev/blog-to-social-ai-n8n) -- Turn blog posts into social media content

Browse all templates at [flowyantra.gumroad.com](https://flowyantra.gumroad.com)

## About FlowYantra

FlowYantra builds automation templates for solo founders and small teams. Every template solves a real workflow problem -- no fluff, no enterprise bloat. We use n8n because it's open source, self-hostable, and doesn't lock you in.

**Website:** [flowyantra.com](https://flowyantra.com)
**Templates:** [flowyantra.gumroad.com](https://flowyantra.gumroad.com)
**GitHub:** [github.com/flowyantra-dev](https://github.com/flowyantra-dev)

## License

MIT -- see [LICENSE](LICENSE) for details.
