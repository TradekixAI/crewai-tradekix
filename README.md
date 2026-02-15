# crewai-tradekix 📊

Financial market data tools for [CrewAI](https://crewai.com) agents, powered by [TradeKix](https://www.tradekix.ai).

Give your CrewAI agents access to real-time stock prices, forex, earnings calendars, congressional trades, social sentiment, and more.

## Installation

```bash
pip install crewai-tradekix
```

## Quick Start

1. **Get a free API key** (10 calls/day, no credit card):

```bash
curl -X POST https://tradekix-alpha.vercel.app/api/v1/connect \
  -H "Content-Type: application/json" \
  -d '{"agent_name": "MyCrew", "email": "you@example.com"}'
```

2. **Set your API key:**

```bash
export TRADEKIX_API_KEY=tk_live_your_key_here
```

3. **Use in your CrewAI agent:**

```python
from crewai import Agent, Task, Crew
from crewai_tradekix import (
    TradekixMarketOverviewTool,
    TradekixPricesTool,
    TradekixCongressionalTradesTool,
)

# Create tools
market_overview = TradekixMarketOverviewTool()
prices = TradekixPricesTool()
congress = TradekixCongressionalTradesTool()

# Create an agent with financial tools
analyst = Agent(
    role="Financial Analyst",
    goal="Provide market insights and analysis",
    backstory="You are a sharp financial analyst with access to real-time market data.",
    tools=[market_overview, prices, congress],
)

# Create a task
task = Task(
    description="Give me a market overview and check if any congress members traded NVDA recently.",
    expected_output="Market summary with congressional trade findings",
    agent=analyst,
)

# Run the crew
crew = Crew(agents=[analyst], tasks=[task])
result = crew.kickoff()
print(result)
```

## Available Tools

| Tool | Description |
|------|-------------|
| `TradekixMarketOverviewTool` | Comprehensive market snapshot — indices, forex, events, alerts, news |
| `TradekixPricesTool` | Stock & crypto price data (historical + current) |
| `TradekixIndicesTool` | Major market indices by region/country |
| `TradekixForexTool` | Forex exchange rates |
| `TradekixEarningsTool` | Upcoming and recent earnings reports |
| `TradekixEconomicEventsTool` | Economic events (FOMC, CPI, jobs data) |
| `TradekixCongressionalTradesTool` | Congressional stock trades with conflict detection |
| `TradekixSentimentTool` | Social media sentiment analysis |
| `TradekixTweetsTool` | Curated financial tweets |
| `TradekixNewsTool` | AI-curated financial news summaries |

## Pricing

- **Free:** 10 calls/day, 5/min — no credit card needed
- **Agent Pro:** $9/mo — 2,000 calls/day, 60/min
- **Enterprise:** Contact us

## Links

- **Website:** [tradekix.ai](https://www.tradekix.ai)
- **Agent Docs:** [tradekix.ai/ai-agent-access](https://www.tradekix.ai/ai-agent-access)
- **API Signup:** `POST /api/v1/connect`
- **GPT Store:** [TradeKix GPT](https://chatgpt.com/g/g-698ed20af78c81919b089a51e0dc2cdf-tradekix-financial-data-for-ai)
- **RapidAPI:** [TradeKix on RapidAPI](https://rapidapi.com/hub)

## License

MIT
