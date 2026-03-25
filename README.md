# AI API Integration

A Python project that hooks into **5 different AI providers** — Groq, Ollama, Hugging Face, Google Gemini, and Cohere — through individual scripts and a unified multi-provider interface.

Built for the CampusPe Generative AI course assignment.

---

## Project Structure

```
AI-API-INTEGRATION/
├── screenshots/
│   ├── cohere.png
│   ├── gemini.png
│   ├── groq.png
│   ├── hugging_face.png
│   ├── llama.png
│   └── multi.png
├── .env                  # Your API keys — DO NOT commit this!
├── .gitignore            # Keeps .env out of Git
├── coh.py                # Cohere — Command-R (cloud)
├── gem.py                # Google Gemini 1.5 Flash (cloud)
├── groq.py               # Groq — LLaMA 3 (cloud, very fast)
├── hugfac.py             # Hugging Face — Mistral 7B (cloud)
├── multi.py              # Bonus: unified CLI interface + side-by-side comparison
├── ollama.py             # Ollama — local models (no API key needed)
└── requirements.txt      # Python dependencies
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd AI-API-INTEGRATION
```

### 2. Set up a virtual environment (recommended)

```bash
python -m venv venv

# Activate it:
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add your API keys to `.env`

Open the `.env` file and fill in your keys:

```
GROQ_API_KEY=your_groq_key_here
HUGGINGFACE_API_KEY=your_hf_key_here
GOOGLE_API_KEY=your_google_key_here
COHERE_API_KEY=your_cohere_key_here
```

> **Important:** Never commit your `.env` file to GitHub. It's already in `.gitignore`, so as long as you don't force-add it, you're good.

---

## How to Get Each API Key

| Provider          | Where to get it                                                              | Free tier? |
| ----------------- | ---------------------------------------------------------------------------- | ---------- |
| **Groq**          | [console.groq.com](https://console.groq.com/) → API Keys                    | ✅ Yes     |
| **Hugging Face**  | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)    | ✅ Yes     |
| **Google Gemini** | [makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)| ✅ Yes     |
| **Cohere**        | [dashboard.cohere.com](https://dashboard.cohere.com/) → API Keys            | ✅ Yes     |
| **Ollama**        | No key needed — runs entirely on your machine!                               | ✅ Free    |

---

## Running the Scripts

### Groq (`groq.py`)

```bash
python groq.py
```

Queries Groq's hosted LLaMA 3 model. Noticeably fast — usually responds in under a second.

**Output:**

![Groq output](screenshots/groq.png)

---

### Ollama (`ollama.py`)

```bash
# First, install Ollama from https://ollama.ai/
# Then pull a model (one-time download):
ollama pull llama3

# Now run the script:
python ollama.py
```

Runs fully on your local machine — no internet needed once the model is downloaded. Great for privacy-sensitive use cases.

**Output:**

![Ollama output](screenshots/llama.png)

---

### Hugging Face (`hugfac.py`)

```bash
python hugfac.py
```

Queries Mistral-7B via the Hugging Face Inference API. The very first request might take around 20 seconds while the model warms up — that's just how the free tier works, totally normal.

**Output:**

![Hugging Face output](screenshots/hugging_face.png)

---

### Google Gemini (`gem.py`)

```bash
python gem.py
```

Queries Gemini 1.5 Flash — Google's fast, lightweight model that works well within free tier limits.

**Output:**

![Gemini output](screenshots/gemini.png)

---

### Cohere (`coh.py`)

```bash
python coh.py
```

Queries Cohere's Command-R model.

**Output:**

![Cohere output](screenshots/cohere.png)

---

### Multi-API Query (`multi.py`) — Bonus

```bash
python multi.py
```

Pick a provider from a menu, or choose option **6** to hit all providers at once and compare their responses side-by-side. Really useful for seeing how different models handle the same prompt.

**Output:**

![Multi-API output](screenshots/multi.png)

---

## A Few Things to Keep in Mind

- API keys are loaded from `.env` using `python-dotenv` — nothing is hardcoded.
- Every script handles common errors like invalid keys, rate limits, and model loading failures.
- For `ollama.py` to work, the Ollama app needs to be running in the background on your machine.
- Hugging Face's free tier cold-starts its models, so the first call may feel slow — just wait it out.

---

_CampusPe | Generative AI Assignment 2026_