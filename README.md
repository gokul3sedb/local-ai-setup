# Local AI Setup — Ollama + Open WebUI

Run a free, private ChatGPT or Claude 
alternative on your laptop in 15 minutes.

**Ollama** runs the AI model locally on your machine.  
**Open WebUI** gives you a ChatGPT-identical browser interface on top of it.

Zero subscription. Zero API cost. Nothing leaves your machine.

---

## What You Need

- Mac with Apple Silicon (M1/M2/M3/M4)
- 8GB RAM minimum — 16GB recommended
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed
- [Homebrew](https://brew.sh/) installed

---

## Step 1 — Install Ollama

```bash
brew install ollama
```

Start it as a background service (auto-starts on login):

```bash
brew services start ollama
```

Verify it's running:

```bash
ollama --version
```

---

## Step 2 — Pull a Model

Pick based on your RAM:

| Your RAM | Recommended Model | Command |
|---|---|---|
| 8GB | Llama 3.2 3B | `ollama pull llama3.2:3b` |
| 16GB | Qwen 2.5 14B | `ollama pull qwen2.5:14b` |
| 32GB+ | Qwen 2.5 32B | `ollama pull qwen2.5:32b` |

Start with the 3B model to test, then pull the stronger one:

```bash
ollama pull llama3.2:3b
```

Check your downloaded models anytime:

```bash
ollama list
```

---

## Step 3 — Launch Open WebUI

Make sure Docker Desktop is running, then:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

First launch downloads the image — takes 2–3 minutes.

---

## Step 4 — Open the UI

Once the container is running, open your browser:

```
http://localhost:3000
```

1. Create a local account (first account = admin, nothing sent externally)
2. Select your model from the dropdown at the top
3. Start chatting

That's it. You now have a fully private, free AI running locally.

---

## Upgrade Your Model (Recommended for 16GB RAM)

For noticeably stronger responses, pull the 14B model:

```bash
ollama pull qwen2.5:14b
```

It downloads in the background (~9GB). Once done, it appears automatically in the Open WebUI model picker.

---

## Test Prompts to Benchmark the Model

Use these to see what your local model can actually do:

**Reasoning:**
```
A bat and ball cost $1.10 together. The bat costs $1 more than the ball.
How much does the ball cost? Explain why most people get this wrong.
```

**Coding:**
```
This Python function runs in O(n²) time. Rewrite it to O(n), explain why
the original is slow, and add a unit test.

def find_duplicates(users):
    duplicates = []
    for i in range(len(users)):
        for j in range(i+1, len(users)):
            if users[i]['email'] == users[j]['email']:
                duplicates.append(users[i]['email'])
    return duplicates
```

**Self-awareness (reveals hallucination tendency):**
```
What are 3 things you're confident about, 3 things you're uncertain about,
and 3 things you're likely to hallucinate? Be specific.
```

**Planning:**
```
I want to go from zero coding knowledge to building a simple SaaS product
in 6 months, spending 1 hour a day. Give me a week-by-week curriculum.
Flag where most people quit and why.
```

---

## Useful Commands

```bash
# See all available models
ollama list

# Pull a new model
ollama pull <model-name>

# Remove a model (frees disk space)
ollama rm <model-name>

# Stop Ollama service
brew services stop ollama

# Restart Open WebUI container
docker restart open-webui

# Check Open WebUI logs
docker logs open-webui

# Stop Open WebUI
docker stop open-webui
```

---

## Cost Comparison

| | ChatGPT Plus | Local AI (This Setup) |
|---|---|---|
| Monthly cost | $20/month | $0/month |
| Annual cost | $240/year | ~$30–50 electricity |
| Privacy | Prompts logged | Nothing leaves your machine |
| Offline | No | Yes |
| Rate limits | Yes | None |
| Quality | Frontier | 80–90% for everyday tasks |

---

## Limitations

- **RAM caps model size** — bigger model = better quality, needs more RAM
- **Speed** — 15–50 tokens/sec locally vs 100+ tokens/sec on cloud APIs
- **Frontier tasks** — complex multi-step reasoning and hard coding still favours cloud models
- **First model download** — can be slow (5–20GB depending on model)

For everyday tasks — drafting, summarising, brainstorming, coding help — local models are enough.

---

## Optional: BoltAI (Paid Mac App)

If you want to switch between your local Ollama models and cloud models (GPT-4o, Claude, Gemini) from one native Mac app — [BoltAI](https://boltai.com) is the cleanest option. One-time purchase, no subscription.

---

## Resources

- [Ollama model library](https://ollama.com/library)
- [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- [Ollama GitHub](https://github.com/ollama/ollama)
