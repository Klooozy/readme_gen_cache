# vibe-trading-frontend

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Lines-240 033-blue?style=for-the-badge" alt="Lines of Code">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Files-1693-orange?style=for-the-badge" alt="Files">
</p>
## 📖 Overview

A comprehensive Python project built with ESLint, Prettier, PyTest containing 1693 files with 9460 functions and 1270 classes. Features include database, api, cli.
## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Statistics](#-statistics)
- [Testing](#-testing)
- [License](#-license)

## ✨ Features

- ✅ Database
- ✅ API
- ✅ CLI
- ✅ Containerization
- ✅ CI/CD
- ✅ Logging
- ✅ Error Handling
- ✅ Testing
- ✅ Validation
- ✅ Monitoring
- ✅ File Upload
- ✅ Caching
- ✅ Authentication
- ✅ Search
- ✅ Internationalization
- ✅ Payment
- ✅ Security
- ✅ WebSocket
- ✅ Email
- ✅ Async

## 🛠️ Tech Stack

**Primary Language:** Python

**Frameworks & Libraries:**
- ESLint
- Prettier
- PyTest
- Vite
- Bootstrap
- Docker
- Mocha
- FastAPI
- Jest
- Gin
- jQuery
- Tailwind
- Echo
- Next.js
- Kubernetes
- Babel
- React

**Dependencies:**
- `and`
- `sandbox`
- `pandas`
- `register`
- `ZooSignalEngine`
- `roots`
- `annotations`
- `logging`
- `os`
- `Path`
- `Any`
- `FastAPI`
- `FileResponse`
- `CORSMiddleware`
- `Console`
- *... and 965 more*

## 📁 Project Structure

```
└── Vibe-Trading-main/
    ├── .devcontainer/
    │   └── devcontainer.json
    ├── .github/
    │   ├── ISSUE_TEMPLATE/
    │   │   ├── bug_report.yml
    │   │   ├── config.yml
    │   │   └── feature_request.yml
    │   ├── workflows/
    │   │   ├── test.yml
    │   │   ├── wiki-deploy.yml
    │   │   └── wiki.yml
    │   └── pull_request_template.md
    ├── agent/
    │   ├── backtest/
    │   │   ├── engines/
    │   │   │   ├── __init__.py
    │   │   │   ├── _market_hooks.py
    │   │   │   ├── base.py
    │   │   │   ├── china_a.py
    │   │   │   ├── china_futures.py
    │   │   │   ├── composite.py
    │   │   │   ├── crypto.py
    │   │   │   ├── forex.py
    │   │   │   ├── futures_base.py
    │   │   │   ├── global_equity.py
    │   │   │   ├── global_futures.py
    │   │   │   ├── india_equity.py
    │   │   │   └── options_portfolio.py
    │   │   ├── loaders/
    │   │   │   ├── __init__.py
    │   │   │   ├── _fundamental_schema.py
    │   │   │   ├── _http.py
    │   │   │   ├── _symbol_utils.py
    │   │   │   ├── akshare_loader.py
    │   │   │   ├── alphavantage_loader.py
    │   │   │   ├── baostock_loader.py
    │   │   │   ├── base.py
    │   │   │   ├── ccxt_loader.py
    │   │   │   ├── eastmoney_client.py
    │   │   │   ├── eastmoney_loader.py
    │   │   │   ├── finnhub_loader.py
    │   │   │   ├── fmp_loader.py
    │   │   │   ├── fundamentals_loader.py
    │   │   │   ├── futu.py
    │   │   │   ├── india_broker_loader.py
    │   │   │   ├── local_loader.py
    │   │   │   ├── mootdx_loader.py
    │   │   │   ├── okx.py
    │   │   │   ├── qveris_loader.py
    │   │   │   ├── registry.py
    │   │   │   ├── rsshub_events.py
    │   │   │   ├── sec_edgar_client.py
    │   │   │   ├── sina_loader.py
    │   │   │   ├── stooq_loader.py
    │   │   │   ├── tencent_loader.py
    │   │   │   ├── tiingo_loader.py
    │   │   │   ├── tushare.py
    │   │   │   ├── tushare_fundamentals.py
    │   │   │   ├── yahoo_client.py
    │   │   │   ├── yahoo_loader.py
    │   │   │   └── yfinance_loader.py
    │   │   ├── optimizers/
    │   │   │   ├── __init__.py
    │   │   │   ├── base.py
    │   │   │   ├── equal_volatility.py
    │   │   │   ├── max_diversification.py
    │   │   │   ├── mean_variance.py
    │   │   │   ├── risk_parity.py
    │   │   │   └── turnover_aware.py
    │   │   ├── __init__.py
    │   │   ├── benchmark.py
    │   │   ├── correlation.py
    │   │   ├── metrics.py
    │   │   ├── models.py
    │   │   ├── run_card.py
    │   │   ├── runner.py
    │   │   └── validation.py
    │   ├── cli/
    │   │   ├── commands/
    │   │   │   ├── __init__.py
    │   │   │   ├── chat.py
    │   │   │   ├── goal.py
    │   │   │   ├── help.py
    │   │   │   ├── memory.py
    │   │   │   ├── session.py
    │   │   │   ├── show.py
    │   │   │   └── slash_router.py
    │   │   ├── components/
    │   │   │   ├── __init__.py
    │   │   │   ├── chat_log.py
    │   │   │   ├── hint_bar.py
    │   │   │   ├── tool_event.py
    │   │   │   └── working_indicator.py
    │   │   ├── ui/
    │   │   │   ├── __init__.py
    │   │   │   ├── banner.py
    │   │   │   ├── rail.py
    │   │   │   └── transcript.py
    │   │   ├── utils/
    │   │   │   ├── __init__.py
    │   │   │   ├── format.py
    │   │   │   └── thinking_verbs.py
    │   │   ├── __init__.py
    │   │   ├── __main__.py
    │   │   ├── _legacy.py
    │   │   ├── _version.py
    │   │   ├── completer.py
    │   │   ├── input.py
    │   │   ├── intro.py
    │   │   ├── main.py
    │   │   ├── onboard.py
    │   │   ├── stream.py
    │   │   └── theme.py
    │   ├── scripts/
    │   │   ├── bench_performance.py
    │   │   ├── w4a_patch_blog.py
    │   │   └── w4a_run_benches.py
    │   ├── skills/
    │   │   └── ashare-mootdx/
    │   │       └── references/
    │   │           └── a_mootdx_fetcher.py
    │   ├── src/
    │   │   ├── agent/
    │   │   │   ├── __init__.py
    │   │   │   ├── context.py
    │   │   │   ├── frontmatter.py
    │   │   │   ├── loop.py
    │   │   │   ├── memory.py
    │   │   │   ├── progress.py
    │   │   │   ├── skills.py
    │   │   │   ├── tools.py
    │   │   │   └── trace.py
    │   │   ├── api/
    │   │   │   ├── __init__.py
    │   │   │   ├── _compat.py
    │   │   │   ├── alpha_routes.py
    │   │   │   ├── channels_routes.py
    │   │   │   ├── helpers.py
    │   │   │   ├── live_routes.py
    │   │   │   ├── models.py
    │   │   │   ├── qveris_routes.py
    │   │   │   ├── runs_routes.py
    │   │   │   ├── scheduled_routes.py
    │   │   │   ├── security.py
    │   │   │   ├── sessions_routes.py
    │   │   │   ├── settings_routes.py
    │   │   │   ├── state.py
    │   │   │   ├── swarm_routes.py
    │   │   │   ├── system_routes.py
    │   │   │   └── uploads_routes.py
    │   │   ├── channels/
    │   │   │   ├── bus/
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── events.py
    │   │   │   │   └── queue.py
    │   │   │   ├── pairing/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── store.py
    │   │   │   ├── __init__.py
    │   │   │   ├── base.py
    │   │   │   ├── config.py
    │   │   │   ├── dingtalk.py
    │   │   │   ├── discord.py
    │   │   │   ├── email.py
    │   │   │   ├── feishu.py
    │   │   │   ├── manager.py
    │   │   │   ├── matrix.py
    │   │   │   ├── mochat.py
    │   │   │   ├── msteams.py
    │   │   │   ├── napcat.py
    │   │   │   ├── qq.py
    │   │   │   ├── registry.py
    │   │   │   ├── runtime.py
    │   │   │   ├── signal.py
    │   │   │   ├── slack.py
    │   │   │   ├── telegram.py
    │   │   │   ├── utils.py
    │   │   │   ├── websocket.py
    │   │   │   ├── wecom.py
    │   │   │   ├── weixin.py
    │   │   │   └── whatsapp.py
    │   │   ├── channelsui/
    │   │   │   ├── __init__.py
    │   │   │   ├── cli_apps_api.py
    │   │   │   ├── forking.py
    │   │   │   ├── gateway_services.py
    │   │   │   ├── http_utils.py
    │   │   │   ├── mcp_presets_api.py
    │   │   │   ├── transcription_ws.py
    │   │   │   └── websocket_logging.py
    │   │   ├── config/
    │   │   │   ├── __init__.py
    │   │   │   ├── accessor.py
    │   │   │   ├── env_schema.py
    │   │   │   ├── loader.py
    │   │   │   ├── paths.py
    │   │   │   └── schema.py
    │   │   ├── core/
    │   │   │   ├── __init__.py
    │   │   │   ├── runner.py
    │   │   │   └── state.py
    │   │   ├── factors/
    │   │   │   ├── zoo/
    │   │   │   │   ├── academic/
    │   │   │   │   │   ├── LICENSE.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── carhart_mom.py
    │   │   │   │   │   ├── cma.py
    │   │   │   │   │   ├── high52w.py
    │   │   │   │   │   ├── hml.py
    │   │   │   │   │   ├── illiq.py
    │   │   │   │   │   ├── mkt_rf.py
    │   │   │   │   │   ├── retskew.py
    │   │   │   │   │   ├── rmw.py
    │   │   │   │   │   ├── smb.py
    │   │   │   │   │   └── strev.py
    │   │   │   │   ├── alpha101/
    │   │   │   │   │   ├── LICENSE.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── alpha_001.py
    │   │   │   │   │   ├── alpha_002.py
    │   │   │   │   │   ├── alpha_003.py
    │   │   │   │   │   ├── alpha_004.py
    │   │   │   │   │   ├── alpha_005.py
    │   │   │   │   │   ├── alpha_006.py
    │   │   │   │   │   ├── alpha_007.py
    │   │   │   │   │   ├── alpha_008.py
    │   │   │   │   │   ├── alpha_009.py
    │   │   │   │   │   ├── alpha_010.py
    │   │   │   │   │   ├── alpha_011.py
    │   │   │   │   │   ├── alpha_012.py
    │   │   │   │   │   ├── alpha_013.py
    │   │   │   │   │   ├── alpha_014.py
    │   │   │   │   │   ├── alpha_015.py
    │   │   │   │   │   ├── alpha_016.py
    │   │   │   │   │   ├── alpha_017.py
    │   │   │   │   │   ├── alpha_018.py
    │   │   │   │   │   ├── alpha_019.py
    │   │   │   │   │   ├── alpha_020.py
    │   │   │   │   │   ├── alpha_021.py
    │   │   │   │   │   ├── alpha_022.py
    │   │   │   │   │   ├── alpha_023.py
    │   │   │   │   │   ├── alpha_024.py
    │   │   │   │   │   ├── alpha_025.py
    │   │   │   │   │   ├── alpha_026.py
    │   │   │   │   │   ├── alpha_027.py
    │   │   │   │   │   ├── alpha_028.py
    │   │   │   │   │   ├── alpha_029.py
    │   │   │   │   │   ├── alpha_030.py
    │   │   │   │   │   ├── alpha_031.py
    │   │   │   │   │   ├── alpha_032.py
    │   │   │   │   │   ├── alpha_033.py
    │   │   │   │   │   ├── alpha_034.py
    │   │   │   │   │   ├── alpha_035.py
    │   │   │   │   │   ├── alpha_036.py
    │   │   │   │   │   ├── alpha_037.py
    │   │   │   │   │   ├── alpha_038.py
    │   │   │   │   │   ├── alpha_039.py
    │   │   │   │   │   ├── alpha_040.py
    │   │   │   │   │   ├── alpha_041.py
    │   │   │   │   │   ├── alpha_042.py
    │   │   │   │   │   ├── alpha_043.py
    │   │   │   │   │   ├── alpha_044.py
    │   │   │   │   │   ├── alpha_045.py
    │   │   │   │   │   ├── alpha_046.py
    │   │   │   │   │   ├── alpha_047.py
    │   │   │   │   │   ├── alpha_048.py
    │   │   │   │   │   ├── alpha_049.py
    │   │   │   │   │   ├── alpha_050.py
    │   │   │   │   │   ├── alpha_051.py
    │   │   │   │   │   ├── alpha_052.py
    │   │   │   │   │   ├── alpha_053.py
    │   │   │   │   │   ├── alpha_054.py
    │   │   │   │   │   ├── alpha_055.py
    │   │   │   │   │   ├── alpha_056.py
    │   │   │   │   │   ├── alpha_057.py
    │   │   │   │   │   ├── alpha_058.py
    │   │   │   │   │   ├── alpha_059.py
    │   │   │   │   │   ├── alpha_060.py
    │   │   │   │   │   ├── alpha_061.py
    │   │   │   │   │   ├── alpha_062.py
    │   │   │   │   │   ├── alpha_063.py
    │   │   │   │   │   ├── alpha_064.py
    │   │   │   │   │   ├── alpha_065.py
    │   │   │   │   │   ├── alpha_066.py
    │   │   │   │   │   ├── alpha_067.py
    │   │   │   │   │   ├── alpha_068.py
    │   │   │   │   │   ├── alpha_069.py
    │   │   │   │   │   ├── alpha_070.py
    │   │   │   │   │   ├── alpha_071.py
    │   │   │   │   │   ├── alpha_072.py
    │   │   │   │   │   ├── alpha_073.py
    │   │   │   │   │   ├── alpha_074.py
    │   │   │   │   │   ├── alpha_075.py
    │   │   │   │   │   ├── alpha_076.py
    │   │   │   │   │   ├── alpha_077.py
    │   │   │   │   │   ├── alpha_078.py
    │   │   │   │   │   ├── alpha_079.py
    │   │   │   │   │   ├── alpha_080.py
    │   │   │   │   │   ├── alpha_081.py
    │   │   │   │   │   ├── alpha_082.py
    │   │   │   │   │   ├── alpha_083.py
    │   │   │   │   │   ├── alpha_084.py
    │   │   │   │   │   ├── alpha_085.py
    │   │   │   │   │   ├── alpha_086.py
    │   │   │   │   │   ├── alpha_087.py
    │   │   │   │   │   ├── alpha_088.py
    │   │   │   │   │   ├── alpha_089.py
    │   │   │   │   │   ├── alpha_090.py
    │   │   │   │   │   ├── alpha_091.py
    │   │   │   │   │   ├── alpha_092.py
    │   │   │   │   │   ├── alpha_093.py
    │   │   │   │   │   ├── alpha_094.py
    │   │   │   │   │   ├── alpha_095.py
    │   │   │   │   │   ├── alpha_096.py
    │   │   │   │   │   ├── alpha_097.py
    │   │   │   │   │   ├── alpha_098.py
    │   │   │   │   │   ├── alpha_099.py
    │   │   │   │   │   ├── alpha_100.py
    │   │   │   │   │   └── alpha_101.py
    │   │   │   │   ├── fundamental/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── asset_growth.py
    │   │   │   │   │   ├── earnings_yield.py
    │   │   │   │   │   ├── gross_profitability.py
    │   │   │   │   │   └── roe.py
    │   │   │   │   ├── gtja191/
    │   │   │   │   │   ├── LICENSE.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── alpha_001.py
    │   │   │   │   │   ├── alpha_002.py
    │   │   │   │   │   ├── alpha_003.py
    │   │   │   │   │   ├── alpha_004.py
    │   │   │   │   │   ├── alpha_005.py
    │   │   │   │   │   ├── alpha_006.py
    │   │   │   │   │   ├── alpha_007.py
    │   │   │   │   │   ├── alpha_008.py
    │   │   │   │   │   ├── alpha_009.py
    │   │   │   │   │   ├── alpha_010.py
    │   │   │   │   │   ├── alpha_011.py
    │   │   │   │   │   ├── alpha_012.py
    │   │   │   │   │   ├── alpha_013.py
    │   │   │   │   │   ├── alpha_014.py
    │   │   │   │   │   ├── alpha_015.py
    │   │   │   │   │   ├── alpha_016.py
    │   │   │   │   │   ├── alpha_017.py
    │   │   │   │   │   ├── alpha_018.py
    │   │   │   │   │   ├── alpha_019.py
    │   │   │   │   │   ├── alpha_020.py
    │   │   │   │   │   ├── alpha_021.py
    │   │   │   │   │   ├── alpha_022.py
    │   │   │   │   │   ├── alpha_023.py
    │   │   │   │   │   ├── alpha_024.py
    │   │   │   │   │   ├── alpha_025.py
    │   │   │   │   │   ├── alpha_026.py
    │   │   │   │   │   ├── alpha_027.py
    │   │   │   │   │   ├── alpha_028.py
    │   │   │   │   │   ├── alpha_029.py
    │   │   │   │   │   ├── alpha_030.py
    │   │   │   │   │   ├── alpha_031.py
    │   │   │   │   │   ├── alpha_032.py
    │   │   │   │   │   ├── alpha_033.py
    │   │   │   │   │   ├── alpha_034.py
    │   │   │   │   │   ├── alpha_035.py
    │   │   │   │   │   ├── alpha_036.py
    │   │   │   │   │   ├── alpha_037.py
    │   │   │   │   │   ├── alpha_038.py
    │   │   │   │   │   ├── alpha_039.py
    │   │   │   │   │   ├── alpha_040.py
    │   │   │   │   │   ├── alpha_041.py
    │   │   │   │   │   ├── alpha_042.py
    │   │   │   │   │   ├── alpha_043.py
    │   │   │   │   │   ├── alpha_044.py
    │   │   │   │   │   ├── alpha_045.py
    │   │   │   │   │   ├── alpha_046.py
    │   │   │   │   │   ├── alpha_047.py
    │   │   │   │   │   ├── alpha_048.py
    │   │   │   │   │   ├── alpha_049.py
    │   │   │   │   │   ├── alpha_050.py
    │   │   │   │   │   ├── alpha_051.py
    │   │   │   │   │   ├── alpha_052.py
    │   │   │   │   │   ├── alpha_053.py
    │   │   │   │   │   ├── alpha_054.py
    │   │   │   │   │   ├── alpha_055.py
    │   │   │   │   │   ├── alpha_056.py
    │   │   │   │   │   ├── alpha_057.py
    │   │   │   │   │   ├── alpha_058.py
    │   │   │   │   │   ├── alpha_059.py
    │   │   │   │   │   ├── alpha_060.py
    │   │   │   │   │   ├── alpha_061.py
    │   │   │   │   │   ├── alpha_062.py
    │   │   │   │   │   ├── alpha_063.py
    │   │   │   │   │   ├── alpha_064.py
    │   │   │   │   │   ├── alpha_065.py
    │   │   │   │   │   ├── alpha_066.py
    │   │   │   │   │   ├── alpha_067.py
    │   │   │   │   │   ├── alpha_068.py
    │   │   │   │   │   ├── alpha_069.py
    │   │   │   │   │   ├── alpha_070.py
    │   │   │   │   │   ├── alpha_071.py
    │   │   │   │   │   ├── alpha_072.py
    │   │   │   │   │   ├── alpha_073.py
    │   │   │   │   │   ├── alpha_074.py
    │   │   │   │   │   ├── alpha_075.py
    │   │   │   │   │   ├── alpha_076.py
    │   │   │   │   │   ├── alpha_077.py
    │   │   │   │   │   ├── alpha_078.py
    │   │   │   │   │   ├── alpha_079.py
    │   │   │   │   │   ├── alpha_080.py
    │   │   │   │   │   ├── alpha_081.py
    │   │   │   │   │   ├── alpha_082.py
    │   │   │   │   │   ├── alpha_083.py
    │   │   │   │   │   ├── alpha_084.py
    │   │   │   │   │   ├── alpha_085.py
    │   │   │   │   │   ├── alpha_086.py
    │   │   │   │   │   ├── alpha_087.py
    │   │   │   │   │   ├── alpha_088.py
    │   │   │   │   │   ├── alpha_089.py
    │   │   │   │   │   ├── alpha_090.py
    │   │   │   │   │   ├── alpha_091.py
    │   │   │   │   │   ├── alpha_092.py
    │   │   │   │   │   ├── alpha_093.py
    │   │   │   │   │   ├── alpha_094.py
    │   │   │   │   │   ├── alpha_095.py
    │   │   │   │   │   ├── alpha_096.py
    │   │   │   │   │   ├── alpha_097.py
    │   │   │   │   │   ├── alpha_098.py
    │   │   │   │   │   ├── alpha_099.py
    │   │   │   │   │   ├── alpha_100.py
    │   │   │   │   │   ├── alpha_101.py
    │   │   │   │   │   ├── alpha_102.py
    │   │   │   │   │   ├── alpha_103.py
    │   │   │   │   │   ├── alpha_104.py
    │   │   │   │   │   ├── alpha_105.py
    │   │   │   │   │   ├── alpha_106.py
    │   │   │   │   │   ├── alpha_107.py
    │   │   │   │   │   ├── alpha_108.py
    │   │   │   │   │   ├── alpha_109.py
    │   │   │   │   │   ├── alpha_110.py
    │   │   │   │   │   ├── alpha_111.py
    │   │   │   │   │   ├── alpha_112.py
    │   │   │   │   │   ├── alpha_113.py
    │   │   │   │   │   ├── alpha_114.py
    │   │   │   │   │   ├── alpha_115.py
    │   │   │   │   │   ├── alpha_116.py
    │   │   │   │   │   ├── alpha_117.py
    │   │   │   │   │   ├── alpha_118.py
    │   │   │   │   │   ├── alpha_119.py
    │   │   │   │   │   ├── alpha_120.py
    │   │   │   │   │   ├── alpha_121.py
    │   │   │   │   │   ├── alpha_122.py
    │   │   │   │   │   ├── alpha_123.py
    │   │   │   │   │   ├── alpha_124.py
    │   │   │   │   │   ├── alpha_125.py
    │   │   │   │   │   ├── alpha_126.py
    │   │   │   │   │   ├── alpha_127.py
    │   │   │   │   │   ├── alpha_128.py
    │   │   │   │   │   ├── alpha_129.py
    │   │   │   │   │   ├── alpha_130.py
    │   │   │   │   │   ├── alpha_131.py
    │   │   │   │   │   ├── alpha_132.py
    │   │   │   │   │   ├── alpha_133.py
    │   │   │   │   │   ├── alpha_134.py
    │   │   │   │   │   ├── alpha_135.py
    │   │   │   │   │   ├── alpha_136.py
    │   │   │   │   │   ├── alpha_137.py
    │   │   │   │   │   ├── alpha_138.py
    │   │   │   │   │   ├── alpha_139.py
    │   │   │   │   │   ├── alpha_140.py
    │   │   │   │   │   ├── alpha_141.py
    │   │   │   │   │   ├── alpha_142.py
    │   │   │   │   │   ├── alpha_143.py
    │   │   │   │   │   ├── alpha_144.py
    │   │   │   │   │   ├── alpha_145.py
    │   │   │   │   │   ├── alpha_146.py
    │   │   │   │   │   ├── alpha_147.py
    │   │   │   │   │   ├── alpha_148.py
    │   │   │   │   │   ├── alpha_149.py
    │   │   │   │   │   ├── alpha_150.py
    │   │   │   │   │   ├── alpha_151.py
    │   │   │   │   │   ├── alpha_152.py
    │   │   │   │   │   ├── alpha_153.py
    │   │   │   │   │   ├── alpha_154.py
    │   │   │   │   │   ├── alpha_155.py
    │   │   │   │   │   ├── alpha_156.py
    │   │   │   │   │   ├── alpha_157.py
    │   │   │   │   │   ├── alpha_158.py
    │   │   │   │   │   ├── alpha_159.py
    │   │   │   │   │   ├── alpha_160.py
    │   │   │   │   │   ├── alpha_161.py
    │   │   │   │   │   ├── alpha_162.py
    │   │   │   │   │   ├── alpha_163.py
    │   │   │   │   │   ├── alpha_164.py
    │   │   │   │   │   ├── alpha_165.py
    │   │   │   │   │   ├── alpha_166.py
    │   │   │   │   │   ├── alpha_167.py
    │   │   │   │   │   ├── alpha_168.py
    │   │   │   │   │   ├── alpha_169.py
    │   │   │   │   │   ├── alpha_170.py
    │   │   │   │   │   ├── alpha_171.py
    │   │   │   │   │   ├── alpha_172.py
    │   │   │   │   │   ├── alpha_173.py
    │   │   │   │   │   ├── alpha_174.py
    │   │   │   │   │   ├── alpha_175.py
    │   │   │   │   │   ├── alpha_176.py
    │   │   │   │   │   ├── alpha_177.py
    │   │   │   │   │   ├── alpha_178.py
    │   │   │   │   │   ├── alpha_179.py
    │   │   │   │   │   ├── alpha_180.py
    │   │   │   │   │   ├── alpha_181.py
    │   │   │   │   │   ├── alpha_182.py
    │   │   │   │   │   ├── alpha_183.py
    │   │   │   │   │   ├── alpha_184.py
    │   │   │   │   │   ├── alpha_185.py
    │   │   │   │   │   ├── alpha_186.py
    │   │   │   │   │   ├── alpha_187.py
    │   │   │   │   │   ├── alpha_188.py
    │   │   │   │   │   ├── alpha_189.py
    │   │   │   │   │   ├── alpha_190.py
    │   │   │   │   │   └── alpha_191.py
    │   │   │   │   ├── qlib158/
    │   │   │   │   │   ├── LICENSE.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── beta10.py
    │   │   │   │   │   ├── beta20.py
    │   │   │   │   │   ├── beta30.py
    │   │   │   │   │   ├── beta5.py
    │   │   │   │   │   ├── beta60.py
    │   │   │   │   │   ├── cntd10.py
    │   │   │   │   │   ├── cntd20.py
    │   │   │   │   │   ├── cntd30.py
    │   │   │   │   │   ├── cntd5.py
    │   │   │   │   │   ├── cntd60.py
    │   │   │   │   │   ├── cntn10.py
    │   │   │   │   │   ├── cntn20.py
    │   │   │   │   │   ├── cntn30.py
    │   │   │   │   │   ├── cntn5.py
    │   │   │   │   │   ├── cntn60.py
    │   │   │   │   │   ├── cntp10.py
    │   │   │   │   │   ├── cntp20.py
    │   │   │   │   │   ├── cntp30.py
    │   │   │   │   │   ├── cntp5.py
    │   │   │   │   │   ├── cntp60.py
    │   │   │   │   │   ├── cord10.py
    │   │   │   │   │   ├── cord20.py
    │   │   │   │   │   ├── cord30.py
    │   │   │   │   │   ├── cord5.py
    │   │   │   │   │   ├── cord60.py
    │   │   │   │   │   ├── corr10.py
    │   │   │   │   │   ├── corr20.py
    │   │   │   │   │   ├── corr30.py
    │   │   │   │   │   ├── corr5.py
    │   │   │   │   │   ├── corr60.py
    │   │   │   │   │   ├── imax10.py
    │   │   │   │   │   ├── imax20.py
    │   │   │   │   │   ├── imax30.py
    │   │   │   │   │   ├── imax5.py
    │   │   │   │   │   ├── imax60.py
    │   │   │   │   │   ├── imin10.py
    │   │   │   │   │   ├── imin20.py
    │   │   │   │   │   ├── imin30.py
    │   │   │   │   │   ├── imin5.py
    │   │   │   │   │   ├── imin60.py
    │   │   │   │   │   ├── imxd10.py
    │   │   │   │   │   ├── imxd20.py
    │   │   │   │   │   ├── imxd30.py
    │   │   │   │   │   ├── imxd5.py
    │   │   │   │   │   ├── imxd60.py
    │   │   │   │   │   ├── klen.py
    │   │   │   │   │   ├── klow.py
    │   │   │   │   │   ├── klow2.py
    │   │   │   │   │   ├── kmid.py
    │   │   │   │   │   ├── kmid2.py
    │   │   │   │   │   ├── ksft.py
    │   │   │   │   │   ├── ksft2.py
    │   │   │   │   │   ├── kup.py
    │   │   │   │   │   ├── kup2.py
    │   │   │   │   │   ├── ma10.py
    │   │   │   │   │   ├── ma20.py
    │   │   │   │   │   ├── ma30.py
    │   │   │   │   │   ├── ma5.py
    │   │   │   │   │   ├── ma60.py
    │   │   │   │   │   ├── max10.py
    │   │   │   │   │   ├── max20.py
    │   │   │   │   │   ├── max30.py
    │   │   │   │   │   ├── max5.py
    │   │   │   │   │   ├── max60.py
    │   │   │   │   │   ├── min10.py
    │   │   │   │   │   ├── min20.py
    │   │   │   │   │   ├── min30.py
    │   │   │   │   │   ├── min5.py
    │   │   │   │   │   ├── min60.py
    │   │   │   │   │   ├── qtld10.py
    │   │   │   │   │   ├── qtld20.py
    │   │   │   │   │   ├── qtld30.py
    │   │   │   │   │   ├── qtld5.py
    │   │   │   │   │   ├── qtld60.py
    │   │   │   │   │   ├── qtlu10.py
    │   │   │   │   │   ├── qtlu20.py
    │   │   │   │   │   ├── qtlu30.py
    │   │   │   │   │   ├── qtlu5.py
    │   │   │   │   │   ├── qtlu60.py
    │   │   │   │   │   ├── rank10.py
    │   │   │   │   │   ├── rank20.py
    │   │   │   │   │   ├── rank30.py
    │   │   │   │   │   ├── rank5.py
    │   │   │   │   │   ├── rank60.py
    │   │   │   │   │   ├── resi10.py
    │   │   │   │   │   ├── resi20.py
    │   │   │   │   │   ├── resi30.py
    │   │   │   │   │   ├── resi5.py
    │   │   │   │   │   ├── resi60.py
    │   │   │   │   │   ├── roc10.py
    │   │   │   │   │   ├── roc20.py
    │   │   │   │   │   ├── roc30.py
    │   │   │   │   │   ├── roc5.py
    │   │   │   │   │   ├── roc60.py
    │   │   │   │   │   ├── rsqr10.py
    │   │   │   │   │   ├── rsqr20.py
    │   │   │   │   │   ├── rsqr30.py
    │   │   │   │   │   ├── rsqr5.py
    │   │   │   │   │   ├── rsqr60.py
    │   │   │   │   │   ├── rsv10.py
    │   │   │   │   │   ├── rsv20.py
    │   │   │   │   │   ├── rsv30.py
    │   │   │   │   │   ├── rsv5.py
    │   │   │   │   │   ├── rsv60.py
    │   │   │   │   │   ├── std10.py
    │   │   │   │   │   ├── std20.py
    │   │   │   │   │   ├── std30.py
    │   │   │   │   │   ├── std5.py
    │   │   │   │   │   ├── std60.py
    │   │   │   │   │   ├── sumd10.py
    │   │   │   │   │   ├── sumd20.py
    │   │   │   │   │   ├── sumd30.py
    │   │   │   │   │   ├── sumd5.py
    │   │   │   │   │   ├── sumd60.py
    │   │   │   │   │   ├── sumn10.py
    │   │   │   │   │   ├── sumn20.py
    │   │   │   │   │   ├── sumn30.py
    │   │   │   │   │   ├── sumn5.py
    │   │   │   │   │   ├── sumn60.py
    │   │   │   │   │   ├── sump10.py
    │   │   │   │   │   ├── sump20.py
    │   │   │   │   │   ├── sump30.py
    │   │   │   │   │   ├── sump5.py
    │   │   │   │   │   ├── sump60.py
    │   │   │   │   │   ├── vma10.py
    │   │   │   │   │   ├── vma20.py
    │   │   │   │   │   ├── vma30.py
    │   │   │   │   │   ├── vma5.py
    │   │   │   │   │   ├── vma60.py
    │   │   │   │   │   ├── vstd10.py
    │   │   │   │   │   ├── vstd20.py
    │   │   │   │   │   ├── vstd30.py
    │   │   │   │   │   ├── vstd5.py
    │   │   │   │   │   ├── vstd60.py
    │   │   │   │   │   ├── vsumd10.py
    │   │   │   │   │   ├── vsumd20.py
    │   │   │   │   │   ├── vsumd30.py
    │   │   │   │   │   ├── vsumd5.py
    │   │   │   │   │   ├── vsumd60.py
    │   │   │   │   │   ├── vsumn10.py
    │   │   │   │   │   ├── vsumn20.py
    │   │   │   │   │   ├── vsumn30.py
    │   │   │   │   │   ├── vsumn5.py
    │   │   │   │   │   ├── vsumn60.py
    │   │   │   │   │   ├── vsump10.py
    │   │   │   │   │   ├── vsump20.py
    │   │   │   │   │   ├── vsump30.py
    │   │   │   │   │   ├── vsump5.py
    │   │   │   │   │   ├── vsump60.py
    │   │   │   │   │   ├── wvma10.py
    │   │   │   │   │   ├── wvma20.py
    │   │   │   │   │   ├── wvma30.py
    │   │   │   │   │   ├── wvma5.py
    │   │   │   │   │   └── wvma60.py
    │   │   │   │   └── __init__.py
    │   │   │   ├── __init__.py
    │   │   │   ├── _backend.py
    │   │   │   ├── base.py
    │   │   │   ├── bench_runner.py
    │   │   │   ├── bench_runner_strict.py
    │   │   │   ├── cli_handlers.py
    │   │   │   ├── compare_runner.py
    │   │   │   ├── factor_analysis_core.py
    │   │   │   └── registry.py
    │   │   ├── goal/
    │   │   │   ├── __init__.py
    │   │   │   ├── context.py
    │   │   │   ├── models.py
    │   │   │   ├── policy.py
    │   │   │   └── store.py
    │   │   ├── hypotheses/
    │   │   │   ├── __init__.py
    │   │   │   ├── cli_handlers.py
    │   │   │   └── registry.py
    │   │   ├── live/
    │   │   │   ├── advisory/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── mock.py
    │   │   │   ├── extractors/
    │   │   │   │   └── __init__.py
    │   │   │   ├── mandate/
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── commit.py
    │   │   │   │   ├── model.py
    │   │   │   │   └── store.py
    │   │   │   ├── runtime/
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── flatten.py
    │   │   │   │   ├── jobstore.py
    │   │   │   │   ├── liveness.py
    │   │   │   │   ├── reconcile.py
    │   │   │   │   ├── runner.py
    │   │   │   │   ├── scheduler.py
    │   │   │   │   └── triggers.py
    │   │   │   ├── __init__.py
    │   │   │   ├── audit.py
    │   │   │   ├── classification.py
    │   │   │   ├── daily_count.py
    │   │   │   ├── enforcement.py
    │   │   │   ├── halt.py
    │   │   │   ├── order_guard.py
    │   │   │   ├── paths.py
    │   │   │   ├── registry.py
    │   │   │   └── sdk_order_gate.py
    │   │   ├── memory/
    │   │   │   ├── __init__.py
    │   │   │   └── persistent.py
    │   │   ├── providers/
    │   │   │   ├── __init__.py
    │   │   │   ├── capabilities.py
    │   │   │   ├── chat.py
    │   │   │   ├── content_filter.py
    │   │   │   ├── llm.py
    │   │   │   ├── llm_providers.json
    │   │   │   └── openai_codex.py
    │   │   ├── scheduled_research/
    │   │   │   ├── __init__.py
    │   │   │   ├── executor.py
    │   │   │   ├── models.py
    │   │   │   └── store.py
    │   │   ├── security/
    │   │   │   ├── __init__.py
    │   │   │   ├── network.py
    │   │   │   ├── scanner.py
    │   │   │   ├── workspace_access.py
    │   │   │   └── workspace_policy.py
    │   │   ├── session/
    │   │   │   ├── __init__.py
    │   │   │   ├── events.py
    │   │   │   ├── goal_state.py
    │   │   │   ├── models.py
    │   │   │   ├── search.py
    │   │   │   ├── service.py
    │   │   │   ├── store.py
    │   │   │   └── webui_turns.py
    │   │   ├── shadow_account/
    │   │   │   ├── templates/
    │   │   │   │   ├── shadow_report.css
    │   │   │   │   └── shadow_report.html
    │   │   │   ├── __init__.py
    │   │   │   ├── backtester.py
    │   │   │   ├── codegen.py
    │   │   │   ├── extractor.py
    │   │   │   ├── fonts.py
    │   │   │   ├── models.py
    │   │   │   ├── reporter.py
    │   │   │   ├── scanner.py
    │   │   │   └── storage.py
    │   │   ├── skills/
    │   │   │   ├── adr-hshare/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── akshare/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── alpha-zoo/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── ashare-pre-st-filter/
    │   │   │   │   ├── scripts/
    │   │   │   │   │   └── fetch_sina_penalties.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── asset-allocation/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── backtest-diagnose/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── behavioral-finance/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── bottleneck-hunter/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── candlestick/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── ccxt/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── chanlun/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── 买卖点/
    │   │   │   │   │   │   ├── 一买一卖.md
    │   │   │   │   │   │   ├── 三买三卖.md
    │   │   │   │   │   │   └── 二买二卖.md
    │   │   │   │   │   └── 核心概念/
    │   │   │   │   │       ├── 中枢.md
    │   │   │   │   │       ├── 分型.md
    │   │   │   │   │       └── 笔.md
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── commodity-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── convertible-bond/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── corporate-events/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── correlation-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── credit-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── cross-market-strategy/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── crypto-derivatives/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── data-routing/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── deep-company-series/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── defi-yield/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── dividend-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── doc-reader/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── earnings-forecast/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── earnings-revision/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── eastmoney/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── 参考数据/
    │   │   │   │   │   │   ├── 大宗交易.md
    │   │   │   │   │   │   ├── 股东户数.md
    │   │   │   │   │   │   ├── 融资融券.md
    │   │   │   │   │   │   └── 限售解禁.md
    │   │   │   │   │   ├── 板块/
    │   │   │   │   │   │   └── 行业概念板块.md
    │   │   │   │   │   ├── 研报舆情/
    │   │   │   │   │   │   ├── 券商研报.md
    │   │   │   │   │   │   └── 财经新闻.md
    │   │   │   │   │   ├── 财务报表/
    │   │   │   │   │   │   └── 三大报表与主要指标.md
    │   │   │   │   │   ├── 资金面/
    │   │   │   │   │   │   └── 资金流向.md
    │   │   │   │   │   ├── 选股检索/
    │   │   │   │   │   │   ├── 代码搜索.md
    │   │   │   │   │   │   └── 全市场选股.md
    │   │   │   │   │   └── 龙虎榜/
    │   │   │   │   │       └── 龙虎榜.md
    │   │   │   │   ├── scripts/
    │   │   │   │   │   ├── disclosure_example.py
    │   │   │   │   │   ├── fund_flow_example.py
    │   │   │   │   │   ├── fundamentals_example.py
    │   │   │   │   │   └── screen_search_example.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── edgar-sec-filings/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── elliott-wave/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── Fibonacci浪间关系.md
    │   │   │   │   │   └── 波浪结构.md
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── etf-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── event-driven/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── execution-model/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── factor-research/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── financial-statement/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── fund-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── fundamental-filter/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── geopolitical-risk/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── global-macro/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── harmonic/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── PRZ交易.md
    │   │   │   │   │   └── XABCD形态.md
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── hedging-strategy/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── hk-connect-flow/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── ichimoku/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── 五线计算.md
    │   │   │   │   │   └── 信号系统.md
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── liquidation-heatmap/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── macro-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── management-deep-dive/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── market-microstructure/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── minute-analysis/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── ml-strategy/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── mootdx/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── multi-factor/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   ├── example_signal_engine.py
    │   │   │   │   └── zoo_signal_engine.py
    │   │   │   ├── okx-market/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── 合约行情/
    │   │   │   │   │   │   ├── 历史资金费率.md
    │   │   │   │   │   │   ├── 持仓量.md
    │   │   │   │   │   │   ├── 标记价格.md
    │   │   │   │   │   │   ├── 资金费率.md
    │   │   │   │   │   │   └── 限价.md
    │   │   │   │   │   ├── 指数行情/
    │   │   │   │   │   │   ├── 指数K线.md
    │   │   │   │   │   │   └── 指数行情.md
    │   │   │   │   │   └── 现货行情/
    │   │   │   │   │       ├── K线数据.md
    │   │   │   │   │       ├── 交易产品列表.md
    │   │   │   │   │       ├── 单个行情.md
    │   │   │   │   │       ├── 批量行情.md
    │   │   │   │   │       ├── 最近成交.md
    │   │   │   │   │       └── 深度数据.md
    │   │   │   │   ├── scripts/
    │   │   │   │   │   ├── candle_data_example.py
    │   │   │   │   │   └── market_data_example.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── onchain-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── options-advanced/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── options-payoff/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── options-strategy/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── pair-trading/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── performance-attribution/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── perp-funding-basis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── pine-script/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── private-company-research/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── quant-statistics/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── qveris/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── coverage.md
    │   │   │   │   │   └── rest-api.md
    │   │   │   │   └── SKILL.md
    │   │   │   ├── regulatory-knowledge/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── report-generate/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── research-discipline/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── research-goal/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── risk-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── seasonal/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── sec-edgar/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── endpoints_and_limits.md
    │   │   │   │   │   ├── forms_and_concepts.md
    │   │   │   │   │   ├── get_sec_filings_tool.md
    │   │   │   │   │   └── sec_edgar_client.md
    │   │   │   │   ├── scripts/
    │   │   │   │   │   └── sec_filings_example.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── sector-rotation/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── sentiment-analysis/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── shadow-account/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── smc/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── 结构突破.md
    │   │   │   │   │   └── 订单块与缺口.md
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── social-media-intelligence/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── stablecoin-flow/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── strategy-dev-manager/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── decay_thresholds.md
    │   │   │   │   │   ├── scheduled_decay_scan.md
    │   │   │   │   │   ├── strategy_extraction_guide.md
    │   │   │   │   │   └── strategy_metrics.md
    │   │   │   │   ├── templates/
    │   │   │   │   │   ├── decay_report.md
    │   │   │   │   │   ├── factor_signal_engine.py
    │   │   │   │   │   └── strategy_signal_engine.py
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── examples.md
    │   │   │   ├── strategy-generate/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── examples.md
    │   │   │   ├── technical-basic/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── thesis-tracker/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── token-unlock-treasury/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── trade-journal/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── tushare/
    │   │   │   │   ├── references/
    │   │   │   │   │   ├── ETF专题/
    │   │   │   │   │   │   ├── ETF份额规模.md
    │   │   │   │   │   │   ├── ETF历史分钟.md
    │   │   │   │   │   │   ├── ETF基准指数.md
    │   │   │   │   │   │   ├── ETF基本信息.md
    │   │   │   │   │   │   ├── ETF复权因子.md
    │   │   │   │   │   │   ├── ETF实时分钟.md
    │   │   │   │   │   │   ├── ETF实时日线.md
    │   │   │   │   │   │   └── ETF日线行情.md
    │   │   │   │   │   ├── 债券专题/
    │   │   │   │   │   │   ├── 债券回购日行情.md
    │   │   │   │   │   │   ├── 全球财经事件.md
    │   │   │   │   │   │   ├── 可转债发行.md
    │   │   │   │   │   │   ├── 可转债基础信息.md
    │   │   │   │   │   │   ├── 可转债技术面因子(专业版).md
    │   │   │   │   │   │   ├── 可转债票面利率.md
    │   │   │   │   │   │   ├── 可转债行情.md
    │   │   │   │   │   │   ├── 可转债赎回信息.md
    │   │   │   │   │   │   ├── 可转债转股价变动.md
    │   │   │   │   │   │   ├── 可转债转股结果.md
    │   │   │   │   │   │   ├── 国债收益率曲线.md
    │   │   │   │   │   │   ├── 大宗交易.md
    │   │   │   │   │   │   ├── 大宗交易明细.md
    │   │   │   │   │   │   ├── 柜台流通式债券报价.md
    │   │   │   │   │   │   └── 柜台流通式债券最优报价.md
    │   │   │   │   │   ├── 公募基金/
    │   │   │   │   │   │   ├── 基金净值.md
    │   │   │   │   │   │   ├── 基金分红.md
    │   │   │   │   │   │   ├── 基金列表.md
    │   │   │   │   │   │   ├── 基金技术面因子(专业版).md
    │   │   │   │   │   │   ├── 基金持仓.md
    │   │   │   │   │   │   ├── 基金管理人.md
    │   │   │   │   │   │   ├── 基金经理.md
    │   │   │   │   │   │   └── 基金规模.md
    │   │   │   │   │   ├── 外汇数据/
    │   │   │   │   │   │   ├── 外汇基础信息(海外).md
    │   │   │   │   │   │   └── 外汇日线行情.md
    │   │   │   │   │   ├── 大模型语料专题数据/
    │   │   │   │   │   │   ├── 上市公司公告.md
    │   │   │   │   │   │   ├── 上证e互动问答.md
    │   │   │   │   │   │   ├── 券商研究报告.md
    │   │   │   │   │   │   ├── 国家政策库.md
    │   │   │   │   │   │   ├── 新闻快讯(短讯).md
    │   │   │   │   │   │   ├── 新闻联播文字稿.md
    │   │   │   │   │   │   ├── 新闻通讯(长篇).md
    │   │   │   │   │   │   └── 深证易互动问答.md
    │   │   │   │   │   ├── 宏观经济/
    │   │   │   │   │   │   ├── 国内宏观/
    │   │   │   │   │   │   │   ├── 价格指数/
    │   │   │   │   │   │   │   │   ├── 居民消费价格指数(CPI).md
    │   │   │   │   │   │   │   │   └── 工业生产者出厂价格指数(PPI).md
    │   │   │   │   │   │   │   ├── 利率数据/
    │   │   │   │   │   │   │   │   ├── Hibor利率.md
    │   │   │   │   │   │   │   │   ├── LPR贷款基础利率.md
    │   │   │   │   │   │   │   │   ├── Libor利率.md
    │   │   │   │   │   │   │   │   ├── Shibor利率.md
    │   │   │   │   │   │   │   │   ├── Shibor报价数据.md
    │   │   │   │   │   │   │   │   ├── 广州民间借贷利率.md
    │   │   │   │   │   │   │   │   └── 温州民间借贷利率.md
    │   │   │   │   │   │   │   ├── 国民经济/
    │   │   │   │   │   │   │   │   └── 国内生产总值(GDP).md
    │   │   │   │   │   │   │   ├── 景气度/
    │   │   │   │   │   │   │   │   └── 采购经理指数(PMI).md
    │   │   │   │   │   │   │   └── 金融/
    │   │   │   │   │   │   │       ├── 社会融资/
    │   │   │   │   │   │   │       │   └── 社融增量(月度).md
    │   │   │   │   │   │   │       └── 货币供应量/
    │   │   │   │   │   │   │           └── 货币供应量(月).md
    │   │   │   │   │   │   └── 国际宏观/
    │   │   │   │   │   │       └── 美国利率/
    │   │   │   │   │   │           ├── 国债实际收益率曲线利率.md
    │   │   │   │   │   │           ├── 国债收益率曲线利率.md
    │   │   │   │   │   │           ├── 国债长期利率.md
    │   │   │   │   │   │           ├── 国债长期利率平均值.md
    │   │   │   │   │   │           └── 短期国债利率.md
    │   │   │   │   │   ├── 指数专题/
    │   │   │   │   │   │   ├── 中信行业成分.md
    │   │   │   │   │   │   ├── 中信行业指数日行情.md
    │   │   │   │   │   │   ├── 国际主要指数.md
    │   │   │   │   │   │   ├── 大盘指数每日指标.md
    │   │   │   │   │   │   ├── 指数历史分钟.md
    │   │   │   │   │   │   ├── 指数周线行情.md
    │   │   │   │   │   │   ├── 指数基本信息.md
    │   │   │   │   │   │   ├── 指数实时分钟.md
    │   │   │   │   │   │   ├── 指数实时日线.md
    │   │   │   │   │   │   ├── 指数成分和权重.md
    │   │   │   │   │   │   ├── 指数技术面因子(专业版).md
    │   │   │   │   │   │   ├── 指数日线行情.md
    │   │   │   │   │   │   ├── 指数月线行情.md
    │   │   │   │   │   │   ├── 沪深市场每日交易统计.md
    │   │   │   │   │   │   ├── 深圳市场每日交易情况.md
    │   │   │   │   │   │   ├── 申万实时行情.md
    │   │   │   │   │   │   ├── 申万行业分类.md
    │   │   │   │   │   │   ├── 申万行业成分(分级).md
    │   │   │   │   │   │   └── 申万行业指数日行情.md
    │   │   │   │   │   ├── 期权数据/
    │   │   │   │   │   │   ├── 期权分钟行情.md
    │   │   │   │   │   │   ├── 期权合约信息.md
    │   │   │   │   │   │   └── 期权日线行情.md
    │   │   │   │   │   ├── 期货数据/
    │   │   │   │   │   │   ├── 交易日历.md
    │   │   │   │   │   │   ├── 仓单日报.md
    │   │   │   │   │   │   ├── 南华期货指数行情.md
    │   │   │   │   │   │   ├── 历史分钟行情.md
    │   │   │   │   │   │   ├── 合约信息.md
    │   │   │   │   │   │   ├── 实时分钟行情.md
    │   │   │   │   │   │   ├── 日线行情.md
    │   │   │   │   │   │   ├── 期货主力与连续合约.md
    │   │   │   │   │   │   ├── 期货主要品种交易周报.md
    │   │   │   │   │   │   ├── 期货合约涨跌停价格.md
    │   │   │   │   │   │   ├── 期货周月线行情(每日更新).md
    │   │   │   │   │   │   ├── 每日持仓排名.md
    │   │   │   │   │   │   └── 每日结算参数.md
    │   │   │   │   │   ├── 港股数据/
    │   │   │   │   │   │   ├── 港股交易日历.md
    │   │   │   │   │   │   ├── 港股分钟行情.md
    │   │   │   │   │   │   ├── 港股利润表.md
    │   │   │   │   │   │   ├── 港股基础信息.md
    │   │   │   │   │   │   ├── 港股复权因子.md
    │   │   │   │   │   │   ├── 港股复权行情.md
    │   │   │   │   │   │   ├── 港股实时日线.md
    │   │   │   │   │   │   ├── 港股日线行情.md
    │   │   │   │   │   │   ├── 港股现金流量表.md
    │   │   │   │   │   │   ├── 港股财务指标数据.md
    │   │   │   │   │   │   └── 港股资产负债表.md
    │   │   │   │   │   ├── 现货数据/
    │   │   │   │   │   │   ├── 上海黄金基础信息.md
    │   │   │   │   │   │   └── 上海黄金现货日行情.md
    │   │   │   │   │   ├── 美股数据/
    │   │   │   │   │   │   ├── 美股交易日历.md
    │   │   │   │   │   │   ├── 美股利润表.md
    │   │   │   │   │   │   ├── 美股基础信息.md
    │   │   │   │   │   │   ├── 美股复权因子.md
    │   │   │   │   │   │   ├── 美股复权行情.md
    │   │   │   │   │   │   ├── 美股日线行情.md
    │   │   │   │   │   │   ├── 美股现金流量表.md
    │   │   │   │   │   │   ├── 美股财务指标数据.md
    │   │   │   │   │   │   └── 美股资产负债表.md
    │   │   │   │   │   ├── 股票数据/
    │   │   │   │   │   │   ├── 两融及转融通/
    │   │   │   │   │   │   │   ├── 做市借券交易汇总(停).md
    │   │   │   │   │   │   │   ├── 融资融券交易明细.md
    │   │   │   │   │   │   │   ├── 融资融券交易汇总.md
    │   │   │   │   │   │   │   ├── 融资融券标的(盘前).md
    │   │   │   │   │   │   │   ├── 转融券交易明细(停).md
    │   │   │   │   │   │   │   ├── 转融券交易汇总(停).md
    │   │   │   │   │   │   │   └── 转融资交易汇总.md
    │   │   │   │   │   │   ├── 参考数据/
    │   │   │   │   │   │   │   ├── 前十大流通股东.md
    │   │   │   │   │   │   │   ├── 前十大股东.md
    │   │   │   │   │   │   │   ├── 大宗交易.md
    │   │   │   │   │   │   │   ├── 股东人数.md
    │   │   │   │   │   │   │   ├── 股东增减持.md
    │   │   │   │   │   │   │   ├── 股权质押明细数据.md
    │   │   │   │   │   │   │   ├── 股权质押统计数据.md
    │   │   │   │   │   │   │   ├── 股票回购.md
    │   │   │   │   │   │   │   ├── 股票开户数据(停).md
    │   │   │   │   │   │   │   ├── 股票开户数据(旧).md
    │   │   │   │   │   │   │   └── 限售股解禁.md
    │   │   │   │   │   │   ├── 基础数据/
    │   │   │   │   │   │   │   ├── IPO新股上市.md
    │   │   │   │   │   │   │   ├── ST股票列表.md
    │   │   │   │   │   │   │   ├── ST风险警示板股票.md
    │   │   │   │   │   │   │   ├── 上市公司基本信息.md
    │   │   │   │   │   │   │   ├── 上市公司管理层.md
    │   │   │   │   │   │   │   ├── 交易日历.md
    │   │   │   │   │   │   │   ├── 北交所新旧代码对照.md
    │   │   │   │   │   │   │   ├── 每日股本(盘前).md
    │   │   │   │   │   │   │   ├── 沪深港通股票列表.md
    │   │   │   │   │   │   │   ├── 管理层薪酬和持股.md
    │   │   │   │   │   │   │   ├── 股票列表.md
    │   │   │   │   │   │   │   ├── 股票历史列表.md
    │   │   │   │   │   │   │   └── 股票曾用名.md
    │   │   │   │   │   │   ├── 打板专题数据/
    │   │   │   │   │   │   │   ├── 东方财富App热榜.md
    │   │   │   │   │   │   │   ├── 东方财富概念成分.md
    │   │   │   │   │   │   │   ├── 东方财富概念板块.md
    │   │   │   │   │   │   │   ├── 东财概念和行业指数行情.md
    │   │   │   │   │   │   │   ├── 同花顺App热榜数.md
    │   │   │   │   │   │   │   ├── 同花顺概念和行业指数行情.md
    │   │   │   │   │   │   │   ├── 同花顺涨跌停榜单.md
    │   │   │   │   │   │   │   ├── 同花顺行业概念成分.md
    │   │   │   │   │   │   │   ├── 同花顺行业概念板块.md
    │   │   │   │   │   │   │   ├── 市场游资最全名录.md
    │   │   │   │   │   │   │   ├── 开盘竞价成交(当日).md
    │   │   │   │   │   │   │   ├── 榜单数据(开盘啦).md
    │   │   │   │   │   │   │   ├── 涨停最强板块统计.md
    │   │   │   │   │   │   │   ├── 涨停股票连板天梯.md
    │   │   │   │   │   │   │   ├── 涨跌停和炸板数据.md
    │   │   │   │   │   │   │   ├── 游资交易每日明细.md
    │   │   │   │   │   │   │   ├── 通达信板块信息.md
    │   │   │   │   │   │   │   ├── 通达信板块成分.md
    │   │   │   │   │   │   │   ├── 通达信板块行情.md
    │   │   │   │   │   │   │   ├── 题材成分(开盘啦).md
    │   │   │   │   │   │   │   ├── 龙虎榜机构交易单.md
    │   │   │   │   │   │   │   └── 龙虎榜每日统计单.md
    │   │   │   │   │   │   ├── 特色数据/
    │   │   │   │   │   │   │   ├── AH股比价.md
    │   │   │   │   │   │   │   ├── 中央结算系统持股明细.md
    │   │   │   │   │   │   │   ├── 中央结算系统持股统计.md
    │   │   │   │   │   │   │   ├── 券商月度金股.md
    │   │   │   │   │   │   │   ├── 券商盈利预测数据.md
    │   │   │   │   │   │   │   ├── 机构调研数据.md
    │   │   │   │   │   │   │   ├── 每日筹码分布.md
    │   │   │   │   │   │   │   ├── 每日筹码及胜率.md
    │   │   │   │   │   │   │   ├── 沪深股通持股明细.md
    │   │   │   │   │   │   │   ├── 神奇九转指标.md
    │   │   │   │   │   │   │   ├── 股票开盘集合竞价数据.md
    │   │   │   │   │   │   │   ├── 股票技术面因子(专业版).md
    │   │   │   │   │   │   │   └── 股票收盘集合竞价数据.md
    │   │   │   │   │   │   ├── 行情数据/
    │   │   │   │   │   │   │   ├── 历史分钟.md
    │   │   │   │   │   │   │   ├── 历史日线.md
    │   │   │   │   │   │   │   ├── 周月线复权行情(每日更新).md
    │   │   │   │   │   │   │   ├── 周月线行情(每日更新).md
    │   │   │   │   │   │   │   ├── 周线行情.md
    │   │   │   │   │   │   │   ├── 备用行情.md
    │   │   │   │   │   │   │   ├── 复权因子.md
    │   │   │   │   │   │   │   ├── 复权行情.md
    │   │   │   │   │   │   │   ├── 实时分钟.md
    │   │   │   │   │   │   │   ├── 实时日线.md
    │   │   │   │   │   │   │   ├── 月线行情.md
    │   │   │   │   │   │   │   ├── 每日停复牌信息.md
    │   │   │   │   │   │   │   ├── 每日指标.md
    │   │   │   │   │   │   │   ├── 每日涨跌停价格.md
    │   │   │   │   │   │   │   ├── 沪深股通十大成交股.md
    │   │   │   │   │   │   │   ├── 港股通十大成交股.md
    │   │   │   │   │   │   │   ├── 港股通每日成交统计.md
    │   │   │   │   │   │   │   ├── 港股通每月成交统计.md
    │   │   │   │   │   │   │   └── 通用行情接口.md
    │   │   │   │   │   │   ├── 财务数据/
    │   │   │   │   │   │   │   ├── 业绩快报.md
    │   │   │   │   │   │   │   ├── 业绩预告.md
    │   │   │   │   │   │   │   ├── 主营业务构成.md
    │   │   │   │   │   │   │   ├── 分红送股数据.md
    │   │   │   │   │   │   │   ├── 利润表.md
    │   │   │   │   │   │   │   ├── 现金流量表.md
    │   │   │   │   │   │   │   ├── 财务审计意见.md
    │   │   │   │   │   │   │   ├── 财务指标数据.md
    │   │   │   │   │   │   │   ├── 财报披露日期表.md
    │   │   │   │   │   │   │   └── 资产负债表.md
    │   │   │   │   │   │   └── 资金流向数据/
    │   │   │   │   │   │       ├── 个股资金流向(DC).md
    │   │   │   │   │   │       ├── 个股资金流向(THS).md
    │   │   │   │   │   │       ├── 个股资金流向.md
    │   │   │   │   │   │       ├── 大盘资金流向(DC).md
    │   │   │   │   │   │       ├── 板块资金流向(DC).md
    │   │   │   │   │   │       ├── 板块资金流向(THS).md
    │   │   │   │   │   │       ├── 沪深港通资金流向.md
    │   │   │   │   │   │       └── 行业资金流向(THS).md
    │   │   │   │   │   ├── 行业经济/
    │   │   │   │   │   │   └── TMT行业/
    │   │   │   │   │   │       ├── 全国电影剧本备案数据.md
    │   │   │   │   │   │       ├── 全国电视剧备案公示数据.md
    │   │   │   │   │   │       ├── 台湾电子产业月营收.md
    │   │   │   │   │   │       ├── 台湾电子产业月营收明细.md
    │   │   │   │   │   │       ├── 影院日度票房.md
    │   │   │   │   │   │       ├── 电影周度票房.md
    │   │   │   │   │   │       ├── 电影日度票房.md
    │   │   │   │   │   │       └── 电影月度票房.md
    │   │   │   │   │   └── 财富管理/
    │   │   │   │   │       └── 基金销售行业数据/
    │   │   │   │   │           ├── 各渠道公募基金销售保有规模占比.md
    │   │   │   │   │           └── 销售机构公募基金销售保有规模.md
    │   │   │   │   ├── scripts/
    │   │   │   │   │   ├── fund_data_example.py
    │   │   │   │   │   └── stock_data_example.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── us-etf-flow/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── valuation-model/
    │   │   │   │   └── SKILL.md
    │   │   │   ├── vnpy-export/
    │   │   │   │   ├── scripts/
    │   │   │   │   │   └── cta_template.py
    │   │   │   │   └── SKILL.md
    │   │   │   ├── volatility/
    │   │   │   │   ├── SKILL.md
    │   │   │   │   └── example_signal_engine.py
    │   │   │   ├── web-reader/
    │   │   │   │   └── SKILL.md
    │   │   │   └── yfinance/
    │   │   │       ├── references/
    │   │   │       │   ├── tool_get_options_chain.md
    │   │   │       │   ├── tool_get_stock_profile.md
    │   │   │       │   ├── yahoo_client_get_chart.md
    │   │   │       │   ├── yahoo_client_get_options.md
    │   │   │       │   ├── yahoo_client_get_quote_summary.md
    │   │   │       │   └── yahoo_client_search.md
    │   │   │       └── SKILL.md
    │   │   ├── strategy_store/
    │   │   │   ├── __init__.py
    │   │   │   ├── _shared.py
    │   │   │   ├── decay.py
    │   │   │   ├── metrics.py
    │   │   │   ├── models.py
    │   │   │   ├── sqlite_store.py
    │   │   │   └── store.py
    │   │   ├── swarm/
    │   │   │   ├── presets/
    │   │   │   │   ├── commodity_research_team.yaml
    │   │   │   │   ├── convertible_bond_team.yaml
    │   │   │   │   ├── credit_research_team.yaml
    │   │   │   │   ├── crypto_research_lab.yaml
    │   │   │   │   ├── crypto_trading_desk.yaml
    │   │   │   │   ├── derivatives_strategy_desk.yaml
    │   │   │   │   ├── earnings_research_desk.yaml
    │   │   │   │   ├── equity_research_team.yaml
    │   │   │   │   ├── etf_allocation_desk.yaml
    │   │   │   │   ├── event_driven_task_force.yaml
    │   │   │   │   ├── factor_research_committee.yaml
    │   │   │   │   ├── fund_selection_panel.yaml
    │   │   │   │   ├── fundamental_research_team.yaml
    │   │   │   │   ├── geopolitical_war_room.yaml
    │   │   │   │   ├── global_allocation_committee.yaml
    │   │   │   │   ├── global_equities_desk.yaml
    │   │   │   │   ├── investment_committee.yaml
    │   │   │   │   ├── macro_rates_fx_desk.yaml
    │   │   │   │   ├── macro_strategy_forum.yaml
    │   │   │   │   ├── ml_quant_lab.yaml
    │   │   │   │   ├── pairs_research_lab.yaml
    │   │   │   │   ├── portfolio_review_board.yaml
    │   │   │   │   ├── quant_strategy_desk.yaml
    │   │   │   │   ├── risk_committee.yaml
    │   │   │   │   ├── sector_rotation_team.yaml
    │   │   │   │   ├── sentiment_intelligence_team.yaml
    │   │   │   │   ├── social_alpha_team.yaml
    │   │   │   │   ├── statistical_arbitrage_desk.yaml
    │   │   │   │   ├── technical_analysis_panel.yaml
    │   │   │   │   └── value_investing_committee.yaml
    │   │   │   ├── __init__.py
    │   │   │   ├── grounding.py
    │   │   │   ├── models.py
    │   │   │   ├── presets.py
    │   │   │   ├── runtime.py
    │   │   │   ├── serialization.py
    │   │   │   ├── store.py
    │   │   │   ├── task_store.py
    │   │   │   └── worker.py
    │   │   ├── tools/
    │   │   │   ├── ocr/
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── engine.py
    │   │   │   │   ├── qwen_vision_ocr.py
    │   │   │   │   └── rapid_ocr.py
    │   │   │   ├── __init__.py
    │   │   │   ├── alpha_bench_tool.py
    │   │   │   ├── alpha_compare_tool.py
    │   │   │   ├── alpha_zoo_tool.py
    │   │   │   ├── autopilot_tool.py
    │   │   │   ├── background_tools.py
    │   │   │   ├── backtest_tool.py
    │   │   │   ├── bash_tool.py
    │   │   │   ├── block_trades_tool.py
    │   │   │   ├── compact_tool.py
    │   │   │   ├── doc_reader_tool.py
    │   │   │   ├── dragon_tiger_tool.py
    │   │   │   ├── edit_file_tool.py
    │   │   │   ├── factor_analysis_tool.py
    │   │   │   ├── financial_rigor_tool.py
    │   │   │   ├── financial_statements_tool.py
    │   │   │   ├── fred_macro_tool.py
    │   │   │   ├── fund_flow_tool.py
    │   │   │   ├── get_fundamentals_tool.py
    │   │   │   ├── goal_tool.py
    │   │   │   ├── hypothesis_tool.py
    │   │   │   ├── image_vision_tool.py
    │   │   │   ├── iwencai_tool.py
    │   │   │   ├── load_skill_tool.py
    │   │   │   ├── lockup_expiry_tool.py
    │   │   │   ├── margin_trading_tool.py
    │   │   │   ├── market_data_tool.py
    │   │   │   ├── market_screener_tool.py
    │   │   │   ├── mcp.py
    │   │   │   ├── northbound_tool.py
    │   │   │   ├── options_chain_tool.py
    │   │   │   ├── options_pricing_tool.py
    │   │   │   ├── path_utils.py
    │   │   │   ├── pattern_tool.py
    │   │   │   ├── propose_mandate_tool.py
    │   │   │   ├── qveris_tool.py
    │   │   │   ├── read_file_tool.py
    │   │   │   ├── redaction.py
    │   │   │   ├── remember_tool.py
    │   │   │   ├── report_audit_tool.py
    │   │   │   ├── research_reports_tool.py
    │   │   │   ├── sdm_decay_scan_tool.py
    │   │   │   ├── sdm_register_tool.py
    │   │   │   ├── sdm_status_tool.py
    │   │   │   ├── sec_filings_tool.py
    │   │   │   ├── sector_tool.py
    │   │   │   ├── session_search_tool.py
    │   │   │   ├── shadow_account_tool.py
    │   │   │   ├── shareholder_count_tool.py
    │   │   │   ├── skill_writer_tool.py
    │   │   │   ├── stock_news_tool.py
    │   │   │   ├── stock_profile_tool.py
    │   │   │   ├── swarm_tool.py
    │   │   │   ├── symbol_search_tool.py
    │   │   │   ├── trade_journal_parsers.py
    │   │   │   ├── trade_journal_tool.py
    │   │   │   ├── trading_connector_tool.py
    │   │   │   ├── web_reader_tool.py
    │   │   │   ├── web_search_tool.py
    │   │   │   └── write_file_tool.py
    │   │   ├── trading/
    │   │   │   ├── connectors/
    │   │   │   │   ├── alpaca/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── binance/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── dhan/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── futu/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── ibkr/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── local.py
    │   │   │   │   │   └── profiles.py
    │   │   │   │   ├── longbridge/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── okx/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── robinhood/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── extractor.py
    │   │   │   │   │   ├── mcp.py
    │   │   │   │   │   └── profiles.py
    │   │   │   │   ├── shoonya/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── tiger/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   ├── trading212/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── classification.py
    │   │   │   │   │   ├── profiles.py
    │   │   │   │   │   └── sdk.py
    │   │   │   │   └── __init__.py
    │   │   │   ├── __init__.py
    │   │   │   ├── profiles.py
    │   │   │   ├── service.py
    │   │   │   └── types.py
    │   │   ├── utils/
    │   │   │   └── media_decode.py
    │   │   ├── __init__.py
    │   │   ├── market_data.py
    │   │   ├── preflight.py
    │   │   └── ui_services.py
    │   ├── tests/
    │   │   ├── factors/
    │   │   │   ├── __init__.py
    │   │   │   ├── conftest.py
    │   │   │   ├── test_academic_samples.py
    │   │   │   ├── test_alpha101_samples.py
    │   │   │   ├── test_alpha_compare.py
    │   │   │   ├── test_alpha_purity.py
    │   │   │   ├── test_base.py
    │   │   │   ├── test_bench_strict.py
    │   │   │   ├── test_gtja191_part1_samples.py
    │   │   │   ├── test_gtja191_part2_samples.py
    │   │   │   ├── test_india_universe.py
    │   │   │   ├── test_lookahead.py
    │   │   │   ├── test_qlib158_samples.py
    │   │   │   └── test_registry.py
    │   │   ├── fixtures/
    │   │   │   ├── sec/
    │   │   │   │   ├── aapl_like_companyfacts.json
    │   │   │   │   └── old_standard_companyfacts.json
    │   │   │   ├── fake_mcp_server.py
    │   │   │   ├── fake_mcp_sse_server.py
    │   │   │   └── fake_mcp_streamable_http_server.py
    │   │   ├── __init__.py
    │   │   ├── conftest.py
    │   │   ├── mcp_http_test_helpers.py
    │   │   ├── test_advisory.py
    │   │   ├── test_agent_config.py
    │   │   ├── test_agent_goal_context.py
    │   │   ├── test_agent_guide_paths.py
    │   │   ├── test_agent_loop_content_filter.py
    │   │   ├── test_agent_loop_dsml_tool_calls.py
    │   │   ├── test_agent_loop_no_assistant_prefill.py
    │   │   ├── test_agent_loop_stream_retry.py
    │   │   ├── test_agent_loop_terminal_state.py
    │   │   ├── test_agent_loop_thought_signature.py
    │   │   ├── test_agent_loop_trace.py
    │   │   ├── test_akshare_loader.py
    │   │   ├── test_alpha_compare_api.py
    │   │   ├── test_alpha_compare_tool.py
    │   │   ├── test_alphavantage_loader.py
    │   │   ├── test_api_infrastructure.py
    │   │   ├── test_api_live_runtime.py
    │   │   ├── test_audit_redact.py
    │   │   ├── test_autopilot_phase3.py
    │   │   ├── test_autopilot_tool.py
    │   │   ├── test_backtest_runner_security.py
    │   │   ├── test_baostock_loader.py
    │   │   ├── test_base_engine.py
    │   │   ├── test_bench_parallel.py
    │   │   ├── test_block_trades_tool.py
    │   │   ├── test_ccxt_loader_bounded.py
    │   │   ├── test_ccxt_loader_proxy.py
    │   │   ├── test_ccxt_perpetual_loader.py
    │   │   ├── test_channel_media_roots.py
    │   │   ├── test_channels_api.py
    │   │   ├── test_channels_runtime.py
    │   │   ├── test_chat_llm_streaming.py
    │   │   ├── test_china_a_engine.py
    │   │   ├── test_china_futures_engine.py
    │   │   ├── test_classification.py
    │   │   ├── test_cli_channels.py
    │   │   ├── test_cli_data.py
    │   │   ├── test_cli_goal.py
    │   │   ├── test_cli_hypothesis.py
    │   │   ├── test_cli_init.py
    │   │   ├── test_cli_interactive.py
    │   │   ├── test_cli_live.py
    │   │   ├── test_cli_memory.py
    │   │   ├── test_cli_runtime.py
    │   │   ├── test_cli_setup_dev.py
    │   │   ├── test_cli_swarm_run_args.py
    │   │   ├── test_cli_ui_redesign.py
    │   │   ├── test_cli_version.py
    │   │   ├── test_consent_commit.py
    │   │   ├── test_content_filter_e2e.py
    │   │   ├── test_content_filter_gemini_detection.py
    │   │   ├── test_context_attribution_layers.py
    │   │   ├── test_correlation.py
    │   │   ├── test_crypto_engine.py
    │   │   ├── test_data_routing_sources_subset.py
    │   │   ├── test_default_deny_unknown_robinhood_tool.py
    │   │   ├── test_distribution_skill_manifest.py
    │   │   ├── test_dividend_analysis_skill.py
    │   │   ├── test_doc_reader.py
    │   │   ├── test_doc_reader_security.py
    │   │   ├── test_dotenv_observability.py
    │   │   ├── test_dragon_tiger_tool.py
    │   │   ├── test_eastmoney_client.py
    │   │   ├── test_eastmoney_loader.py
    │   │   ├── test_enforcement_l6.py
    │   │   ├── test_engine_robustness.py
    │   │   ├── test_env_schema.py
    │   │   ├── test_equity_regression.py
    │   │   ├── test_error_path_redaction.py
    │   │   ├── test_factor_gate_fund_prefix.py
    │   │   ├── test_factor_operators.py
    │   │   ├── test_fetch_sina_penalties.py
    │   │   ├── test_file_tool_sandbox_security.py
    │   │   ├── test_financial_rigor_tool.py
    │   │   ├── test_financial_statements_tool.py
    │   │   ├── test_finnhub_loader.py
    │   │   ├── test_fmp_loader.py
    │   │   ├── test_forex_engine.py
    │   │   ├── test_fred_macro_tool.py
    │   │   ├── test_fund_flow_tool.py
    │   │   ├── test_fundamental_filter_example.py
    │   │   ├── test_fundamental_schema.py
    │   │   ├── test_fundamentals_pit.py
    │   │   ├── test_futu_loader.py
    │   │   ├── test_get_fundamentals_tool.py
    │   │   ├── test_get_market_data_size.py
    │   │   ├── test_get_market_data_unresolved.py
    │   │   ├── test_global_equity_engine.py
    │   │   ├── test_global_futures_engine.py
    │   │   ├── test_goal_api.py
    │   │   ├── test_goal_store.py
    │   │   ├── test_goal_tools.py
    │   │   ├── test_halt.py
    │   │   ├── test_hypothesis_registry.py
    │   │   ├── test_ibkr_local.py
    │   │   ├── test_ibkr_mcp_seed.py
    │   │   ├── test_image_vision_tool.py
    │   │   ├── test_india_backtest_smoke.py
    │   │   ├── test_india_broker_loader.py
    │   │   ├── test_india_equity_engine.py
    │   │   ├── test_india_mandate.py
    │   │   ├── test_iwencai_tool.py
    │   │   ├── test_killswitch_blocks_orders.py
    │   │   ├── test_kimi_reasoning_content.py
    │   │   ├── test_llm.py
    │   │   ├── test_llm_provider_defaults.py
    │   │   ├── test_loader_retry_helpers.py
    │   │   ├── test_local_loader.py
    │   │   ├── test_lockup_expiry_tool.py
    │   │   ├── test_loop_helpers.py
    │   │   ├── test_mandate_commit_security.py
    │   │   ├── test_mandate_enforcement.py
    │   │   ├── test_mandate_model.py
    │   │   ├── test_margin_trading_tool.py
    │   │   ├── test_market_data.py
    │   │   ├── test_market_data_tool.py
    │   │   ├── test_market_detection.py
    │   │   ├── test_market_screener_tool.py
    │   │   ├── test_mcp_client_adapter.py
    │   │   ├── test_mcp_oauth_schema.py
    │   │   ├── test_mcp_regression.py
    │   │   ├── test_mcp_server_smoke.py
    │   │   ├── test_mcp_sse_integration.py
    │   │   ├── test_mcp_stdio_integration.py
    │   │   ├── test_mcp_streamable_http_integration.py
    │   │   ├── test_metrics.py
    │   │   ├── test_models.py
    │   │   ├── test_mootdx_loader.py
    │   │   ├── test_no_set_mandate_tool.py
    │   │   ├── test_northbound_tool.py
    │   │   ├── test_oauth_token_cache.py
    │   │   ├── test_ocr_engine.py
    │   │   ├── test_ohlc_validation.py
    │   │   ├── test_okx_loader_bounded.py
    │   │   ├── test_openai_codex.py
    │   │   ├── test_options_chain_tool.py
    │   │   ├── test_options_pricing_degenerate.py
    │   │   ├── test_packaging_dependencies.py
    │   │   ├── test_path_safety.py
    │   │   ├── test_pattern_tool.py
    │   │   ├── test_persistent_memory.py
    │   │   ├── test_preflight.py
    │   │   ├── test_progress.py
    │   │   ├── test_provider_diagnostics.py
    │   │   ├── test_qveris_loader.py
    │   │   ├── test_qveris_routes.py
    │   │   ├── test_qveris_tool.py
    │   │   ├── test_readonly_default.py
    │   │   ├── test_reasoning_delta_throttle.py
    │   │   ├── test_redaction.py
    │   │   ├── test_redaction_shared.py
    │   │   ├── test_registry.py
    │   │   ├── test_registry_mcp_integration.py
    │   │   ├── test_remember_tool.py
    │   │   ├── test_remember_tool_security.py
    │   │   ├── test_report_audit_tool.py
    │   │   ├── test_research_reports_tool.py
    │   │   ├── test_risk_parity.py
    │   │   ├── test_rsshub_events_lookahead.py
    │   │   ├── test_rsshub_events_provider.py
    │   │   ├── test_run_card.py
    │   │   ├── test_run_card_content_filter.py
    │   │   ├── test_run_card_strict_json.py
    │   │   ├── test_runner_env.py
    │   │   ├── test_runtime_flatten.py
    │   │   ├── test_runtime_jobstore.py
    │   │   ├── test_runtime_liveness.py
    │   │   ├── test_runtime_reconcile.py
    │   │   ├── test_runtime_runner.py
    │   │   ├── test_runtime_scheduler.py
    │   │   ├── test_runtime_triggers.py
    │   │   ├── test_scheduled_research_executor.py
    │   │   ├── test_scheduled_research_store.py
    │   │   ├── test_scheduled_routes.py
    │   │   ├── test_sdk_connectors.py
    │   │   ├── test_sdk_order_gate.py
    │   │   ├── test_sec_edgar_client.py
    │   │   ├── test_sec_filings_tool.py
    │   │   ├── test_sector_tool.py
    │   │   ├── test_security_auth_api.py
    │   │   ├── test_security_scanner.py
    │   │   ├── test_serve_bind.py
    │   │   ├── test_session_events.py
    │   │   ├── test_session_search.py
    │   │   ├── test_session_service_mcp.py
    │   │   ├── test_session_timestamp_timezone.py
    │   │   ├── test_settings_api.py
    │   │   ├── test_shadow_account.py
    │   │   ├── test_shadow_codegen_security.py
    │   │   ├── test_shadow_scanner.py
    │   │   ├── test_shareholder_count_tool.py
    │   │   ├── test_sina_loader.py
    │   │   ├── test_skill_reference_links.py
    │   │   ├── test_skill_writer_tools.py
    │   │   ├── test_skills.py
    │   │   ├── test_spa_deep_link.py
    │   │   ├── test_stock_news_tool.py
    │   │   ├── test_stock_profile_tool.py
    │   │   ├── test_stooq_loader.py
    │   │   ├── test_strategy_store.py
    │   │   ├── test_swarm_dag_gating.py
    │   │   ├── test_swarm_error_surfacing.py
    │   │   ├── test_swarm_grounding.py
    │   │   ├── test_swarm_m1_config_plumbing.py
    │   │   ├── test_swarm_m2_registry_assembly.py
    │   │   ├── test_swarm_m3_boot_wiring.py
    │   │   ├── test_swarm_m4_e2e.py
    │   │   ├── test_swarm_m5_trust_model.py
    │   │   ├── test_swarm_output_contract.py
    │   │   ├── test_swarm_preset_inspect.py
    │   │   ├── test_swarm_presets_packaging.py
    │   │   ├── test_swarm_retry.py
    │   │   ├── test_swarm_run_metadata.py
    │   │   ├── test_swarm_runs_root_and_shell_tools.py
    │   │   ├── test_swarm_status_hydration.py
    │   │   ├── test_swarm_store_atomic_write.py
    │   │   ├── test_swarm_token_tracking.py
    │   │   ├── test_swarm_tool_preset_matching.py
    │   │   ├── test_swarm_worker_content_filter.py
    │   │   ├── test_swarm_worker_report.py
    │   │   ├── test_swarm_worker_stream_retry.py
    │   │   ├── test_symbol_search_tool.py
    │   │   ├── test_tiingo_loader.py
    │   │   ├── test_tool_registry_security.py
    │   │   ├── test_tool_timeout.py
    │   │   ├── test_trace_writer.py
    │   │   ├── test_trade_journal.py
    │   │   ├── test_trading212_connector.py
    │   │   ├── test_trading_connections.py
    │   │   ├── test_turnover_aware_optimizer.py
    │   │   ├── test_tushare_fundamentals_provider.py
    │   │   ├── test_tushare_loader.py
    │   │   ├── test_upload_api.py
    │   │   ├── test_upload_security.py
    │   │   ├── test_url_target_security.py
    │   │   ├── test_validation.py
    │   │   ├── test_validation_cli.py
    │   │   ├── test_vnpy_export.py
    │   │   ├── test_web_reader_privacy.py
    │   │   ├── test_web_reader_security.py
    │   │   ├── test_web_search_tool.py
    │   │   ├── test_yahoo_client.py
    │   │   ├── test_yahoo_loader.py
    │   │   └── test_yfinance_crypto.py
    │   ├── SKILL.md
    │   ├── api_server.py
    │   ├── mcp_server.py
    │   └── requirements.txt
    ├── frontend/
    │   ├── src/
    │   │   ├── __tests__/
    │   │   │   └── viteProxy.test.ts
    │   │   ├── components/
    │   │   │   ├── charts/
    │   │   │   │   ├── CandlestickChart.tsx
    │   │   │   │   ├── CorrelationMatrix.tsx
    │   │   │   │   ├── EquityChart.tsx
    │   │   │   │   ├── MiniEquityChart.tsx
    │   │   │   │   └── ValidationPanel.tsx
    │   │   │   ├── chat/
    │   │   │   │   ├── __tests__/
    │   │   │   │   │   ├── AgentAvatar.test.tsx
    │   │   │   │   │   ├── MessageBubble.test.tsx
    │   │   │   │   │   ├── MetricsCard.test.tsx
    │   │   │   │   │   ├── ProgressBar.test.tsx
    │   │   │   │   │   ├── SwarmStatusCard.test.tsx
    │   │   │   │   │   ├── ThinkingTimeline.test.tsx
    │   │   │   │   │   ├── ToolProgressIndicator.test.tsx
    │   │   │   │   │   └── WelcomeScreen.test.tsx
    │   │   │   │   ├── AgentAvatar.tsx
    │   │   │   │   ├── ConversationTimeline.tsx
    │   │   │   │   ├── MandateProposalCard.tsx
    │   │   │   │   ├── MessageBubble.tsx
    │   │   │   │   ├── MetricsCard.tsx
    │   │   │   │   ├── PineScriptViewer.tsx
    │   │   │   │   ├── ProgressBar.tsx
    │   │   │   │   ├── RunCompleteCard.tsx
    │   │   │   │   ├── RunnerStatus.tsx
    │   │   │   │   ├── SwarmStatusCard.tsx
    │   │   │   │   ├── ThinkingTimeline.tsx
    │   │   │   │   ├── ToolProgressIndicator.tsx
    │   │   │   │   └── WelcomeScreen.tsx
    │   │   │   ├── common/
    │   │   │   │   ├── __tests__/
    │   │   │   │   │   ├── ErrorBoundary.test.tsx
    │   │   │   │   │   └── Skeleton.test.tsx
    │   │   │   │   ├── ConfirmDialog.tsx
    │   │   │   │   ├── ErrorBoundary.tsx
    │   │   │   │   └── Skeleton.tsx
    │   │   │   ├── layout/
    │   │   │   │   ├── __tests__/
    │   │   │   │   │   └── ConnectionBanner.test.tsx
    │   │   │   │   ├── ConnectionBanner.tsx
    │   │   │   │   └── Layout.tsx
    │   │   │   └── settings/
    │   │   │       └── QVerisSettings.tsx
    │   │   ├── hooks/
    │   │   │   ├── __tests__/
    │   │   │   │   ├── useDarkMode.test.ts
    │   │   │   │   └── useSSE.test.ts
    │   │   │   ├── useDarkMode.ts
    │   │   │   └── useSSE.ts
    │   │   ├── i18n/
    │   │   │   ├── __tests__/
    │   │   │   │   └── i18n.test.ts
    │   │   │   ├── locales/
    │   │   │   │   ├── ar.json
    │   │   │   │   ├── en.json
    │   │   │   │   ├── ja.json
    │   │   │   │   ├── ko.json
    │   │   │   │   ├── tsconfig.json
    │   │   │   │   └── zh-CN.json
    │   │   │   └── index.ts
    │   │   ├── lib/
    │   │   │   ├── __tests__/
    │   │   │   │   ├── api.test.ts
    │   │   │   │   ├── apiAuth.test.ts
    │   │   │   │   ├── formatters.test.ts
    │   │   │   │   ├── indicators.test.ts
    │   │   │   │   ├── runReports.test.ts
    │   │   │   │   ├── tools.test.ts
    │   │   │   │   └── utils.test.ts
    │   │   │   ├── api.ts
    │   │   │   ├── apiAuth.ts
    │   │   │   ├── chart-theme.ts
    │   │   │   ├── echarts.ts
    │   │   │   ├── formatters.ts
    │   │   │   ├── indicators.ts
    │   │   │   ├── runReports.ts
    │   │   │   ├── swarmStatus.ts
    │   │   │   ├── tools.ts
    │   │   │   └── utils.ts
    │   │   ├── pages/
    │   │   │   ├── __tests__/
    │   │   │   │   ├── Reports.test.tsx
    │   │   │   │   ├── Runtime.test.tsx
    │   │   │   │   ├── SettingsChannels.test.tsx
    │   │   │   │   └── SettingsQVeris.test.tsx
    │   │   │   ├── Agent.tsx
    │   │   │   ├── AlphaZoo.tsx
    │   │   │   ├── Compare.tsx
    │   │   │   ├── Correlation.tsx
    │   │   │   ├── Home.tsx
    │   │   │   ├── Reports.tsx
    │   │   │   ├── RunDetail.tsx
    │   │   │   ├── Runtime.tsx
    │   │   │   └── Settings.tsx
    │   │   ├── stores/
    │   │   │   ├── __tests__/
    │   │   │   │   └── agent.test.ts
    │   │   │   └── agent.ts
    │   │   ├── tests/
    │   │   │   ├── helpers/
    │   │   │   │   └── factories.ts
    │   │   │   └── setup.ts
    │   │   ├── types/
    │   │   │   └── agent.ts
    │   │   ├── i18next.d.ts
    │   │   ├── index.css
    │   │   ├── main.tsx
    │   │   └── router.tsx
    │   ├── index.html
    │   ├── package-lock.json
    │   ├── package.json
    │   ├── postcss.config.js
    │   ├── tailwind.config.ts
    │   ├── tsconfig.json
    │   ├── vite.config.ts
    │   └── vitest.config.ts
    ├── tools/
    │   ├── ci_env_var_gate.py
    │   ├── ci_grep_gates.sh
    │   └── test_ci_env_var_gate.py
    ├── wiki/
    │   ├── alpha-library/
    │   │   └── index.html
    │   ├── docs/
    │   │   ├── content.js
    │   │   ├── index.html
    │   │   ├── main.js
    │   │   └── styles.css
    │   ├── functions/
    │   │   ├── api/
    │   │   │   └── stats.js
    │   │   └── _middleware.js
    │   ├── home/
    │   │   └── index.html
    │   ├── locales/
    │   │   └── en.json
    │   ├── research-lab/
    │   │   ├── posts/
    │   │   │   └── alpha-191-in-2026.html
    │   │   └── index.html
    │   ├── scripts/
    │   │   ├── build_alpha_library.py
    │   │   └── check_social_cards.py
    │   ├── tutorials/
    │   │   ├── index.html
    │   │   └── vibe-trading-beginner-zh.html
    │   ├── README.md
    │   ├── index.html
    │   ├── main.js
    │   ├── styles.css
    │   ├── theme-init.js
    │   ├── theme.js
    │   └── wrangler.toml
    ├── AGENT_CONTRIBUTOR_GUIDE.md
    ├── CHANGELOG.md
    ├── CODE_OF_CONDUCT.md
    ├── CONTRIBUTING.md
    ├── README.md
    ├── README_ar.md
    ├── README_ja.md
    ├── README_ko.md
    ├── README_zh.md
    ├── SECURITY.md
    ├── docker-compose.yml
    └── pyproject.toml
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/username/project.git

# Navigate to the project directory
cd project

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```
## 💻 Usage

### Quick Start

```bash
python Vibe-Trading-main/.devcontainer/devcontainer.json
```

### Example

```json
{
  "name": "Vibe-Trading",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "20"
    }
  },
  "forwardPorts": [
    8899,
```

## 📊 Statistics

| Metric | Value |
|--------|-------|
| Total Files | 1693 |
| Total Lines | 290 737 |
| Code Lines | 240 033 |
| Comment Lines | 50 704 |
| Functions | 9460 |
| Classes | 1270 |
| Languages Used | 12 |
| Frameworks | 17 |
| Code/Total Ratio | 82.6% |
| Has Tests | ✅ |
| Has Documentation | ✅ |

### Language Breakdown

```
Python          ██████████████ 67.5%
Markdown        █████ 23.1%
React TSX       █ 3.0%
YAML             2.2%
TypeScript       1.9%
JSON             0.8%
HTML             0.6%
JavaScript       0.5%
CSS              0.2%
TOML             0.1%
TXT              0.1%
Shell            0.1%
```

## 🧪 Testing

This project includes a comprehensive test suite. To run tests:

```bash
pytest
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ using <a href="https://github.com">Synopsi.ai</a>
</p>

<p align="center">
  ⭐️ If you find this project useful, please consider giving it a star!
</p>
