> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# GLM Stock Swarm

### Four AI research agents. A single evidence-based stock report. Right in your terminal.

[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/managed_with-uv-DE5FE9?logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![GLM-5.3-Flash](https://img.shields.io/badge/model-GLM--5.3--Flash-6E5AE6)](https://docs.z.ai/guides/vlm/glm-5.3-flash)
[![CrewAI](https://img.shields.io/badge/orchestration-CrewAI-FF5A50)](https://www.crewai.com/)
[![Textual](https://img.shields.io/badge/interface-Textual-2498C7)](https://textual.textualize.io/)
[![Tests](https://img.shields.io/badge/tests-8%20passing-2EA44F)](#testing)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

GLM-5.3-Flash and CrewAI bring together specialists in fundamentals, technicals, and recent news; a portfolio manager then combines their work into a sourced `BUY`, `HOLD`, or `SELL` research signal.

</div>

<p align="center">
  <img src="docs/assets/tui-preview.svg" alt="GLM Stock Swarm interactive terminal showing a grounded portfolio-manager follow-up" width="100%">
</p>

> [!CAUTION]
> **Research only, not financial advice.** Model output and third-party data may be incomplete, delayed, or incorrect. Never trade based solely on this application.

## Why GLM Stock Swarm?

- **Four focused agents** covering fundamentals, technical analysis, recent news, and synthesis.
- **Real evidence** drawn from market APIs together with indicators calculated locally.
- **Grounded follow-ups** that stay within the finished report.
- **Compact and reproducible**, powered by Textual, uv, and Python 3.13.

## How it works

```mermaid
flowchart LR
    U([Stock ticker]) --> F[Fundamental Analyst]
    U --> T[Technical Analyst]
    U --> N[Recent-News Analyst]

    F --> P[Portfolio Manager]
    T --> P
    N --> P

    P --> R{Research signal}
    R --> B[BUY]
    R --> H[HOLD]
    R --> S[SELL]
    P --> Q[Grounded follow-up Q&A]
```

CrewAI runs the specialists one after another, then hands their reports to the portfolio manager for a balanced decision. Missing data is disclosed; when evidence is mixed, the default is `HOLD`.

## Quick start

### 1. Configure the APIs

In the tested local setup, the environment variables are already in place. For a new installation, create keys with each provider:

| Provider | Free access for getting started |
|:--|:--|
| [**Finnhub**](https://finnhub.io/pricing) | Free plan with US coverage and up to 60 API calls per minute |
| [**Tavily**](https://docs.tavily.com/documentation/api-credits) | 1,000 free API credits every month; no credit card required |
| [**Z.ai**](https://docs.z.ai/guides/overview/quick-start) | Limited promotional credit may be available for initial tests; availability varies |

#### Create a local `.env` file

This is the simplest way to keep the configuration persistent. Copy the included template:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

Open `.env` and replace the placeholders:

```dotenv
ZAI_API_KEY=your_standard_zai_api_key
FINNHUB_API_KEY=your_finnhub_api_key
TAVILY_API_KEY=your_tavily_api_key
```

The app loads `.env` automatically. Git ignores the file; `.env.example` holds placeholders only and is safe to commit.

> [!IMPORTANT]
> Each analysis invokes four agents, so Z.ai's starter credit may last only a few tests. Add at least **$3 of standard API credit** from the [billing page](https://z.ai/manage-apikey/billing). This app uses `glm-5.3-flash` through `https://api.z.ai/api/paas/v4/`.

> [!WARNING]
> Do **not** use a [GLM Coding Plan](https://docs.z.ai/devpack/tool/others) key or `/coding/paas/v4`; that quota does not cover this application.

> [!CAUTION]
> Never paste real API keys into source files, the notebook, screenshots, issues, or commits. If a key is exposed, revoke it at the provider immediately.

### 2. Install

Install the locked environment with [uv](https://docs.astral.sh/uv/):

```powershell
uv sync
```

`uv` creates or reuses `.venv`; manual activation is unnecessary.

### 3. Launch the TUI

```powershell
uv run glm-stock-swarm
```

Enter a ticker, select **Analyze**, and watch the agent progress rail move through
fundamentals, technicals, news, and the final decision. After the report completes,
use the lower input to ask a grounded follow-up question.

| Shortcut | Action |
|:--|:--|
| `Ctrl+R` | Analyze the current ticker |
| `Ctrl+L` | Clear the report |
| `Ctrl+Q` | Quit |
| `Ctrl+P` | Open the command palette |

## Data and model pipeline

| Component | Responsibility |
|:--|:--|
| **Finnhub** | Current quotes and company fundamentals |
| **Yahoo public chart** | Daily prices used for technical indicators |
| **pandas + NumPy** | SMA20/50/200, RSI14, MACD, returns, and trend calculations |
| **Tavily** | Material recent news, dates, and source links |
| **GLM-5.3-Flash** | Specialist interpretation, synthesis, and report-grounded Q&A |
| **CrewAI** | Sequential agent and task orchestration |

## Jupyter notebook

Prefer an inspectable, cell-by-cell workflow? Launch the included notebook in the
same locked environment:

```powershell
uv run jupyter notebook stock_analyst_crew.ipynb
```

It defaults to `NVDA`. Set `STOCK_TICKER` before launching Jupyter to analyze another
symbol.

## Project layout

```text
glm-stock-swarm/
├── tui.py                      # Compact interactive terminal interface
├── stock_swarm.py              # Agents, tools, data collection, and GLM client
├── stock_analyst_crew.ipynb    # Guided notebook workflow
├── pyproject.toml              # Project metadata and pinned direct dependencies
├── uv.lock                     # Reproducible dependency graph
├── LICENSE                     # Apache License 2.0 terms
└── tests/test_app.py           # Core and Textual integration tests
```

## Updating dependencies

Upgrade the lockfile intentionally, then synchronize the existing `.venv`:

```powershell
uv lock --upgrade
uv sync
```

## Testing

```powershell
uv run python -m unittest discover -s tests -v
```

## License

Licensed under the [Apache License 2.0](LICENSE).


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
