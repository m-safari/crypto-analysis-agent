# Crypto Analysis Agent

A command-line cryptocurrency research assistant built with LangGraph. Ask about current crypto-market data or recent coverage; the agent chooses tools to fetch the relevant information and summarizes it.

## Built with:

- **Python**, 
- **LangChain**
- **LangGraph**

## External dependencies:

- **[FreeCryptoAPI](https://api.freecryptoapi.com)** for supported crypto symbols and market data. It offers a free API.
- **[NewsAPI](https://newsapi.org)** for recent English-language articles. It offers a free developer plan.
- **[OpenRouter](https://openrouter.ai)** is the free LLM fallback; this project uses its `openrouter/free` model route when `OPENAI_API_KEY` is not set. You can use OpenAI instead by providing an OpenAI key; it takes precedence if both provider keys are configured.

With the free FreeCryptoAPI and NewsAPI access plus OpenRouter's free model route, you can run the project without paid API plans. Free plans may have usage limits.

## Setup

Requirements: Python 3.10+ and API credentials for FreeCryptoAPI, NewsAPI, and either OpenRouter or OpenAI.

```bash
git clone <repository-url>
cd crypto-analysis-agent-with-langgraph
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Edit `.env` and provide the required keys:

```dotenv
FREECRYPTO_TOKEN=your_freecryptoapi_key
NEWSAPI_KEY=your_newsapi_key

# Set one provider key (OpenAI takes precedence if both are set)
OPENROUTER_API_KEY=your_openrouter_key
# OPENAI_API_KEY=your_openai_key
```

## Start

```bash
python -m app.main
```

Type a question at the `You:` prompt; enter `exit` or `quit` to stop. The app writes a LangGraph diagram to `graph.png` when it starts.

## Tests

```bash
pytest -m "not external"  # offline tests
pytest -m external        # smoke tests against real APIs; requires credentials
```
