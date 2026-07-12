# client

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Lines-272 346-blue?style=for-the-badge" alt="Lines of Code">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Files-1427-orange?style=for-the-badge" alt="Files">
</p>
## 📖 Overview

A comprehensive Python project built with jQuery, Jest, Mocha containing 1427 files with 2844 functions and 429 classes. Features include authentication, testing, api.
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

- ✅ Authentication
- ✅ Testing
- ✅ API
- ✅ Email
- ✅ Security
- ✅ CI/CD
- ✅ Database
- ✅ Logging
- ✅ Error Handling
- ✅ CLI
- ✅ File Upload
- ✅ Search
- ✅ Internationalization
- ✅ Monitoring
- ✅ Async
- ✅ Validation
- ✅ Caching
- ✅ Containerization
- ✅ WebSocket
- ✅ Payment

## 🛠️ Tech Stack

**Primary Language:** Python

**Frameworks & Libraries:**
- jQuery
- Jest
- Mocha
- Vite
- FastAPI
- Next.js
- Bootstrap
- React
- Tailwind
- ESLint
- Kubernetes
- Webpack
- Babel
- GraphQL
- PyTorch
- PyTest
- Gin
- Prettier
- Docker
- Redux

**Dependencies:**
- `streamlit`
- `OpenAI`
- `Agent`
- `RunOutput`
- `OpenAIChat`
- `ChatOpenAI`
- `asyncio`
- `Browser`
- `chess`
- `ConversableAgent`
- `sys`
- `Path`
- `dedent`
- `Tuple`
- `Claude`
- *... and 716 more*

## 📁 Project Structure

```
└── awesome-llm-apps-main/
    ├── .github/
    │   └── workflows/
    │       ├── claude.yml
    │       └── skill-evals.yml
    ├── advanced_ai_agents/
    │   ├── autonomous_game_playing_agent_apps/
    │   │   ├── ai_3dpygame_r1/
    │   │   │   ├── README.md
    │   │   │   ├── ai_3dpygame_r1.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_chess_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_chess_agent.py
    │   │   │   └── requirements.txt
    │   │   └── ai_tic_tac_toe_agent/
    │   │       ├── README.md
    │   │       ├── agents.py
    │   │       ├── app.py
    │   │       ├── requirements.txt
    │   │       └── utils.py
    │   ├── multi_agent_apps/
    │   │   ├── agent_teams/
    │   │   │   ├── ag2_adaptive_research_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agents.py
    │   │   │   │   ├── app.py
    │   │   │   │   ├── requirements.txt
    │   │   │   │   ├── router.py
    │   │   │   │   └── tools.py
    │   │   │   ├── ai_competitor_intelligence_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── competitor_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_finance_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── finance_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_game_design_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── game_design_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_legal_agent_team/
    │   │   │   │   ├── local_ai_legal_agent_team/
    │   │   │   │   │   ├── README.md
    │   │   │   │   │   ├── local_legal_agent.py
    │   │   │   │   │   └── requirements.txt
    │   │   │   │   ├── README.md
    │   │   │   │   ├── legal_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_real_estate_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── ai_real_estate_agent_team.py
    │   │   │   │   ├── local_ai_real_estate_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_recruitment_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── ai_recruitment_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_sales_intelligence_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── requirements.txt
    │   │   │   │   └── tools.py
    │   │   │   ├── ai_seo_audit_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── agent.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_services_agency/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agency.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── ai_teaching_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── requirements.txt
    │   │   │   │   └── teaching_agent_team.py
    │   │   │   ├── ai_travel_planner_agent_team/
    │   │   │   │   ├── backend/
    │   │   │   │   │   ├── agents/
    │   │   │   │   │   │   ├── README.md
    │   │   │   │   │   │   ├── budget.py
    │   │   │   │   │   │   ├── destination.py
    │   │   │   │   │   │   ├── flight.py
    │   │   │   │   │   │   ├── food.py
    │   │   │   │   │   │   ├── hotel.py
    │   │   │   │   │   │   ├── itinerary.py
    │   │   │   │   │   │   ├── structured_output.py
    │   │   │   │   │   │   └── team.py
    │   │   │   │   │   ├── api/
    │   │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   │   └── app.py
    │   │   │   │   │   ├── config/
    │   │   │   │   │   │   ├── llm.py
    │   │   │   │   │   │   └── logger.py
    │   │   │   │   │   ├── models/
    │   │   │   │   │   │   ├── flight.py
    │   │   │   │   │   │   ├── hotel.py
    │   │   │   │   │   │   ├── plan_task.py
    │   │   │   │   │   │   ├── travel_plan.py
    │   │   │   │   │   │   └── trip_db.py
    │   │   │   │   │   ├── repository/
    │   │   │   │   │   │   ├── plan_task_repository.py
    │   │   │   │   │   │   └── trip_plan_repository.py
    │   │   │   │   │   ├── router/
    │   │   │   │   │   │   └── plan.py
    │   │   │   │   │   ├── services/
    │   │   │   │   │   │   ├── db_service.py
    │   │   │   │   │   │   └── plan_service.py
    │   │   │   │   │   ├── tools/
    │   │   │   │   │   │   ├── google_flight.py
    │   │   │   │   │   │   ├── kayak_flight.py
    │   │   │   │   │   │   ├── kayak_hotel.py
    │   │   │   │   │   │   └── scrape.py
    │   │   │   │   │   ├── broswer.py
    │   │   │   │   │   ├── docker.sh
    │   │   │   │   │   ├── main.py
    │   │   │   │   │   ├── pyproject.toml
    │   │   │   │   │   └── travel_planning_team.py
    │   │   │   │   ├── client/
    │   │   │   │   │   ├── app/
    │   │   │   │   │   │   ├── api/
    │   │   │   │   │   │   │   ├── auth/
    │   │   │   │   │   │   │   │   └── [...all]/
    │   │   │   │   │   │   │   │       └── route.ts
    │   │   │   │   │   │   │   ├── plan/
    │   │   │   │   │   │   │   │   └── submit/
    │   │   │   │   │   │   │   │       └── route.ts
    │   │   │   │   │   │   │   └── plans/
    │   │   │   │   │   │   │       ├── [id]/
    │   │   │   │   │   │   │       │   ├── retry/
    │   │   │   │   │   │   │       │   │   └── route.ts
    │   │   │   │   │   │   │       │   └── route.ts
    │   │   │   │   │   │   │       └── route.ts
    │   │   │   │   │   │   ├── auth/
    │   │   │   │   │   │   │   └── page.tsx
    │   │   │   │   │   │   ├── plan/
    │   │   │   │   │   │   │   ├── [id]/
    │   │   │   │   │   │   │   │   └── page.tsx
    │   │   │   │   │   │   │   ├── layout.tsx
    │   │   │   │   │   │   │   └── page.tsx
    │   │   │   │   │   │   ├── plans/
    │   │   │   │   │   │   │   └── page.tsx
    │   │   │   │   │   │   ├── globals.css
    │   │   │   │   │   │   ├── layout.tsx
    │   │   │   │   │   │   └── page.tsx
    │   │   │   │   │   ├── components/
    │   │   │   │   │   │   ├── ui/
    │   │   │   │   │   │   │   ├── accordion.tsx
    │   │   │   │   │   │   │   ├── badge.tsx
    │   │   │   │   │   │   │   ├── button.tsx
    │   │   │   │   │   │   │   ├── calendar.tsx
    │   │   │   │   │   │   │   ├── card.tsx
    │   │   │   │   │   │   │   ├── checkbox.tsx
    │   │   │   │   │   │   │   ├── form.tsx
    │   │   │   │   │   │   │   ├── input.tsx
    │   │   │   │   │   │   │   ├── label.tsx
    │   │   │   │   │   │   │   ├── popover.tsx
    │   │   │   │   │   │   │   ├── radio-group.tsx
    │   │   │   │   │   │   │   ├── select.tsx
    │   │   │   │   │   │   │   ├── separator.tsx
    │   │   │   │   │   │   │   ├── slider.tsx
    │   │   │   │   │   │   │   ├── sonner.tsx
    │   │   │   │   │   │   │   ├── tabs.tsx
    │   │   │   │   │   │   │   └── textarea.tsx
    │   │   │   │   │   │   ├── footer.tsx
    │   │   │   │   │   │   └── header.tsx
    │   │   │   │   │   ├── lib/
    │   │   │   │   │   │   ├── auth-client.ts
    │   │   │   │   │   │   ├── auth.ts
    │   │   │   │   │   │   ├── prisma.ts
    │   │   │   │   │   │   └── utils.ts
    │   │   │   │   │   ├── prisma/
    │   │   │   │   │   │   └── migrations/
    │   │   │   │   │   │       └── migration_lock.toml
    │   │   │   │   │   ├── README.md
    │   │   │   │   │   ├── components.json
    │   │   │   │   │   ├── middleware.ts
    │   │   │   │   │   ├── next.config.ts
    │   │   │   │   │   ├── package.json
    │   │   │   │   │   ├── pnpm-lock.yaml
    │   │   │   │   │   └── tsconfig.json
    │   │   │   │   └── README.md
    │   │   │   ├── ai_vc_due_diligence_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── requirements.txt
    │   │   │   │   └── tools.py
    │   │   │   ├── multimodal_coding_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── ai_coding_agent_o3.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── multimodal_design_agent_team/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── design_agent_team.py
    │   │   │   │   └── requirements.txt
    │   │   │   └── multimodal_uiux_feedback_agent_team/
    │   │   │       ├── README.md
    │   │   │       ├── __init__.py
    │   │   │       ├── agent.py
    │   │   │       ├── requirements.txt
    │   │   │       └── tools.py
    │   │   ├── ai_aqi_analysis_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_aqi_analysis_agent_gradio.py
    │   │   │   ├── ai_aqi_analysis_agent_streamlit.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_domain_deep_research_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_domain_deep_research_agent.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_email_gtm_outreach_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_email_gtm_outreach_agent.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_financial_coach_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_financial_coach_agent.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_home_renovation_agent/
    │   │   │   ├── README.md
    │   │   │   ├── __init__.py
    │   │   │   ├── agent.py
    │   │   │   ├── requirements.txt
    │   │   │   └── tools.py
    │   │   ├── ai_mental_wellbeing_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_mental_wellbeing_agent.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_negotiation_battle_simulator/
    │   │   │   ├── backend/
    │   │   │   │   ├── agents/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── buyer_agent.py
    │   │   │   │   │   ├── orchestrator.py
    │   │   │   │   │   └── seller_agent.py
    │   │   │   │   ├── config/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── personalities.py
    │   │   │   │   │   └── scenarios.py
    │   │   │   │   ├── agent.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── frontend/
    │   │   │   │   ├── src/
    │   │   │   │   │   └── app/
    │   │   │   │   │       ├── api/
    │   │   │   │   │       │   └── copilotkit/
    │   │   │   │   │       │       └── route.ts
    │   │   │   │   │       ├── globals.css
    │   │   │   │   │       ├── layout.tsx
    │   │   │   │   │       └── page.tsx
    │   │   │   │   ├── next-env.d.ts
    │   │   │   │   ├── next.config.js
    │   │   │   │   ├── package-lock.json
    │   │   │   │   ├── package.json
    │   │   │   │   ├── postcss.config.js
    │   │   │   │   ├── tailwind.config.js
    │   │   │   │   └── tsconfig.json
    │   │   │   └── README.md
    │   │   ├── ai_news_and_podcast_agents/
    │   │   │   ├── beifong/
    │   │   │   │   ├── agents/
    │   │   │   │   │   ├── audio_generate_agent.py
    │   │   │   │   │   ├── image_generate_agent.py
    │   │   │   │   │   ├── scrape_agent.py
    │   │   │   │   │   ├── script_agent.py
    │   │   │   │   │   └── search_agent.py
    │   │   │   │   ├── db/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── agent_config_v2.py
    │   │   │   │   │   ├── articles.py
    │   │   │   │   │   ├── config.py
    │   │   │   │   │   ├── connection.py
    │   │   │   │   │   ├── feeds.py
    │   │   │   │   │   ├── podcast_configs.py
    │   │   │   │   │   ├── podcasts.py
    │   │   │   │   │   └── tasks.py
    │   │   │   │   ├── integrations/
    │   │   │   │   │   └── slack/
    │   │   │   │   │       └── chat.py
    │   │   │   │   ├── models/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── article_schemas.py
    │   │   │   │   │   ├── podcast_config_schemas.py
    │   │   │   │   │   ├── podcast_schemas.py
    │   │   │   │   │   ├── schemas.py
    │   │   │   │   │   ├── social_media_schemas.py
    │   │   │   │   │   ├── source_schemas.py
    │   │   │   │   │   └── tasks_schemas.py
    │   │   │   │   ├── processors/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── ai_analysis_processor.py
    │   │   │   │   │   ├── embedding_processor.py
    │   │   │   │   │   ├── faiss_indexing_processor.py
    │   │   │   │   │   ├── fb_scraper_processor.py
    │   │   │   │   │   ├── feed_processor.py
    │   │   │   │   │   ├── podcast_generator_processor.py
    │   │   │   │   │   ├── url_processor.py
    │   │   │   │   │   └── x_scraper_processor.py
    │   │   │   │   ├── routers/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── article_router.py
    │   │   │   │   │   ├── async_podcast_agent_router.py
    │   │   │   │   │   ├── podcast_config_router.py
    │   │   │   │   │   ├── podcast_router.py
    │   │   │   │   │   ├── social_media_router.py
    │   │   │   │   │   ├── source_router.py
    │   │   │   │   │   └── task_router.py
    │   │   │   │   ├── services/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── article_service.py
    │   │   │   │   │   ├── async_podcast_agent_service.py
    │   │   │   │   │   ├── celery_app.py
    │   │   │   │   │   ├── celery_tasks.py
    │   │   │   │   │   ├── db_init.py
    │   │   │   │   │   ├── db_service.py
    │   │   │   │   │   ├── internal_session_service.py
    │   │   │   │   │   ├── podcast_config_service.py
    │   │   │   │   │   ├── podcast_service.py
    │   │   │   │   │   ├── social_media_service.py
    │   │   │   │   │   ├── source_service.py
    │   │   │   │   │   └── task_service.py
    │   │   │   │   ├── tests/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── agent_agno_test.py
    │   │   │   │   │   ├── embedding_search_test.py
    │   │   │   │   │   ├── index_faiss_test.py
    │   │   │   │   │   ├── tool_browseruse_test.py
    │   │   │   │   │   └── tts_kokoro_test.py
    │   │   │   │   ├── tools/
    │   │   │   │   │   ├── pipeline/
    │   │   │   │   │   │   ├── image_generate_agent.py
    │   │   │   │   │   │   ├── scrape_agent.py
    │   │   │   │   │   │   ├── script_agent.py
    │   │   │   │   │   │   └── search_agent.py
    │   │   │   │   │   ├── social/
    │   │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   │   ├── browser.py
    │   │   │   │   │   │   ├── config.py
    │   │   │   │   │   │   ├── db.py
    │   │   │   │   │   │   ├── fb_post_extractor.py
    │   │   │   │   │   │   ├── fb_scraper.py
    │   │   │   │   │   │   ├── session_setup.py
    │   │   │   │   │   │   ├── x_agent.py
    │   │   │   │   │   │   ├── x_post_extractor.py
    │   │   │   │   │   │   └── x_scraper.py
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── browser_crawler.py
    │   │   │   │   │   ├── embedding_search.py
    │   │   │   │   │   ├── google_news_discovery.py
    │   │   │   │   │   ├── jikan_search.py
    │   │   │   │   │   ├── search_articles.py
    │   │   │   │   │   ├── session_state_manager.py
    │   │   │   │   │   ├── social_media_search.py
    │   │   │   │   │   ├── ui_manager.py
    │   │   │   │   │   ├── user_source_selection.py
    │   │   │   │   │   ├── web_search.py
    │   │   │   │   │   └── wikipedia_search.py
    │   │   │   │   ├── utils/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── crawl_url.py
    │   │   │   │   │   ├── get_articles.py
    │   │   │   │   │   ├── load_api_keys.py
    │   │   │   │   │   ├── rss_feed_parser.py
    │   │   │   │   │   ├── text_to_audio_elevenslab.py
    │   │   │   │   │   ├── text_to_audio_kokoro.py
    │   │   │   │   │   ├── text_to_audio_openai.py
    │   │   │   │   │   ├── translate_podcast.py
    │   │   │   │   │   └── tts_engine_selector.py
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── bootstrap_demo.py
    │   │   │   │   ├── celery_worker.py
    │   │   │   │   ├── main.py
    │   │   │   │   ├── pack_demo.py
    │   │   │   │   ├── requirements.txt
    │   │   │   │   ├── ruff.toml
    │   │   │   │   └── scheduler.py
    │   │   │   ├── web/
    │   │   │   │   ├── public/
    │   │   │   │   │   ├── index.html
    │   │   │   │   │   ├── manifest.json
    │   │   │   │   │   └── robots.txt
    │   │   │   │   ├── src/
    │   │   │   │   │   ├── components/
    │   │   │   │   │   │   ├── social/
    │   │   │   │   │   │   │   ├── AnalyticsCards.js
    │   │   │   │   │   │   │   ├── DateRangeFilter.js
    │   │   │   │   │   │   │   ├── FeedTab.js
    │   │   │   │   │   │   │   ├── Filters.js
    │   │   │   │   │   │   │   ├── Pagination.js
    │   │   │   │   │   │   │   ├── PostDetailPanel.js
    │   │   │   │   │   │   │   ├── PostItem.js
    │   │   │   │   │   │   │   ├── SessionSetupTab.js
    │   │   │   │   │   │   │   └── StatsTab.js
    │   │   │   │   │   │   ├── ActivePodcastPreview.js
    │   │   │   │   │   │   ├── AssetPannelToggle.js
    │   │   │   │   │   │   ├── AudioConfirmation.js
    │   │   │   │   │   │   ├── BannerConfirmation.js
    │   │   │   │   │   │   ├── ChatMessage.js
    │   │   │   │   │   │   ├── FinalPresentation.js
    │   │   │   │   │   │   ├── Footer.js
    │   │   │   │   │   │   ├── LanguageSelector.js
    │   │   │   │   │   │   ├── Navbar.js
    │   │   │   │   │   │   ├── PodcastConfigForm.js
    │   │   │   │   │   │   ├── ProgressIndicator.js
    │   │   │   │   │   │   ├── ScriptConfirmation.js
    │   │   │   │   │   │   ├── Sidebar.js
    │   │   │   │   │   │   ├── SourceSelection.js
    │   │   │   │   │   │   ├── SourceSelector.js
    │   │   │   │   │   │   ├── TaskForm.js
    │   │   │   │   │   │   └── WebSearchRecordingPlayer.js
    │   │   │   │   │   ├── icons/
    │   │   │   │   │   │   └── Spoot.js
    │   │   │   │   │   ├── pages/
    │   │   │   │   │   │   ├── ArticleDetail.js
    │   │   │   │   │   │   ├── Articles.js
    │   │   │   │   │   │   ├── Home.js
    │   │   │   │   │   │   ├── PodcastDetail.js
    │   │   │   │   │   │   ├── Podcasts.js
    │   │   │   │   │   │   ├── SocialMedia.js
    │   │   │   │   │   │   ├── SocialMediaDetail.js
    │   │   │   │   │   │   ├── SourceDetail.js
    │   │   │   │   │   │   ├── SourceEdit.js
    │   │   │   │   │   │   ├── Sources.js
    │   │   │   │   │   │   ├── StudioChat.js
    │   │   │   │   │   │   ├── StudioLanding.js
    │   │   │   │   │   │   └── Voyager.js
    │   │   │   │   │   ├── services/
    │   │   │   │   │   │   └── api.js
    │   │   │   │   │   ├── App.css
    │   │   │   │   │   ├── App.js
    │   │   │   │   │   ├── App.test.js
    │   │   │   │   │   ├── index.css
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   ├── reportWebVitals.js
    │   │   │   │   │   └── setupTests.js
    │   │   │   │   ├── .prettierrc.json
    │   │   │   │   ├── package.json
    │   │   │   │   └── readme.md
    │   │   │   └── readme.md
    │   │   ├── ai_self_evolving_agent/
    │   │   │   ├── README.md
    │   │   │   ├── ai_Self-Evolving_agent.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_speech_trainer_agent/
    │   │   │   ├── backend/
    │   │   │   │   ├── agents/
    │   │   │   │   │   ├── tools/
    │   │   │   │   │   │   ├── facial_expression_tool.py
    │   │   │   │   │   │   └── voice_analysis_tool.py
    │   │   │   │   │   ├── content_analysis_agent.py
    │   │   │   │   │   ├── coordinator_agent.py
    │   │   │   │   │   ├── facial_expression_agent.py
    │   │   │   │   │   ├── feedback_agent.py
    │   │   │   │   │   └── voice_analysis_agent.py
    │   │   │   │   └── main.py
    │   │   │   ├── frontend/
    │   │   │   │   ├── .streamlit/
    │   │   │   │   │   └── config.toml
    │   │   │   │   ├── pages/
    │   │   │   │   │   └── 1 - Feedback.py
    │   │   │   │   ├── Home.py
    │   │   │   │   ├── page_congif.py
    │   │   │   │   ├── sidebar.py
    │   │   │   │   └── style.css
    │   │   │   ├── README.md
    │   │   │   └── requirements.txt
    │   │   ├── devpulse_ai/
    │   │   │   ├── adapters/
    │   │   │   │   ├── arxiv.py
    │   │   │   │   ├── github.py
    │   │   │   │   ├── hackernews.py
    │   │   │   │   ├── huggingface.py
    │   │   │   │   └── medium.py
    │   │   │   ├── agents/
    │   │   │   │   ├── __init__.py
    │   │   │   │   ├── relevance_agent.py
    │   │   │   │   ├── risk_agent.py
    │   │   │   │   ├── signal_collector.py
    │   │   │   │   └── synthesis_agent.py
    │   │   │   ├── workflows/
    │   │   │   │   └── signal-intelligence-pipeline.json
    │   │   │   ├── README.md
    │   │   │   ├── main.py
    │   │   │   ├── requirements.txt
    │   │   │   ├── streamlit_app.py
    │   │   │   └── verify.py
    │   │   ├── multi_agent_researcher/
    │   │   │   ├── README.md
    │   │   │   ├── requirements.txt
    │   │   │   ├── research_agent.py
    │   │   │   └── research_agent_llama3.py
    │   │   ├── multi_agent_trust_layer/
    │   │   │   ├── README.md
    │   │   │   ├── multi_agent_trust_layer.py
    │   │   │   └── requirements.txt
    │   │   ├── product_launch_intelligence_agent/
    │   │   │   ├── README.md
    │   │   │   ├── product_launch_intelligence_agent.py
    │   │   │   └── requirements.txt
    │   │   └── trust_gated_agent_team/
    │   │       ├── README.md
    │   │       ├── requirements.txt
    │   │       └── trust_gated_agents.py
    │   └── single_agent_apps/
    │       ├── ai_agent_governance/
    │       │   ├── README.md
    │       │   ├── ai_agent_governance.py
    │       │   └── requirements.txt
    │       ├── ai_consultant_agent/
    │       │   ├── README.md
    │       │   ├── __init__.py
    │       │   ├── agent.py
    │       │   ├── ai_consultant_agent.py
    │       │   └── requirements.txt
    │       ├── ai_customer_support_agent/
    │       │   ├── README.md
    │       │   ├── customer_support_agent.py
    │       │   └── requirements.txt
    │       ├── ai_deep_research_agent/
    │       │   ├── README.md
    │       │   ├── deep_research_openai.py
    │       │   └── requirements.txt
    │       ├── ai_email_gtm_reachout_agent/
    │       │   ├── README.md
    │       │   ├── ai_email_gtm_reachout.py
    │       │   └── requirements.txt
    │       ├── ai_fraud_investigation_agent/
    │       │   ├── README.md
    │       │   ├── fraud_investigation_agent.py
    │       │   └── requirements.txt
    │       ├── ai_health_fitness_agent/
    │       │   ├── README.md
    │       │   ├── health_agent.py
    │       │   └── requirements.txt
    │       ├── ai_investment_agent/
    │       │   ├── README.md
    │       │   ├── investment_agent.py
    │       │   └── requirements.txt
    │       ├── ai_journalist_agent/
    │       │   ├── README.md
    │       │   ├── journalist_agent.py
    │       │   └── requirements.txt
    │       ├── ai_meeting_agent/
    │       │   ├── README.md
    │       │   ├── meeting_agent.py
    │       │   └── requirements.txt
    │       ├── ai_movie_production_agent/
    │       │   ├── README.md
    │       │   ├── movie_production_agent.py
    │       │   └── requirements.txt
    │       ├── ai_personal_finance_agent/
    │       │   ├── README.md
    │       │   ├── finance_agent.py
    │       │   └── requirements.txt
    │       ├── ai_recipe_meal_planning_agent/
    │       │   ├── README.md
    │       │   ├── ai_recipe_meal_planning_agent.py
    │       │   └── requirements.txt
    │       ├── ai_startup_insight_fire1_agent/
    │       │   ├── README.md
    │       │   ├── ai_startup_insight_fire1_agent.py
    │       │   └── requirements.txt
    │       ├── ai_system_architect_r1/
    │       │   ├── README.md
    │       │   ├── ai_system_architect_r1.py
    │       │   └── requirements.txt
    │       ├── earnings_call_analyst_agent/
    │       │   ├── live_demo/
    │       │   │   ├── app.js
    │       │   │   ├── index.html
    │       │   │   ├── server.py
    │       │   │   └── styles.css
    │       │   ├── tests/
    │       │   │   └── test_core_contracts.py
    │       │   ├── README.md
    │       │   ├── __init__.py
    │       │   ├── adk_runtime.py
    │       │   ├── agent.py
    │       │   ├── pyproject.toml
    │       │   ├── requirements.txt
    │       │   ├── research.py
    │       │   ├── schemas.py
    │       │   └── youtube_ingest.py
    │       ├── research_agent_gemini_interaction_api/
    │       │   ├── README.md
    │       │   ├── requirements.txt
    │       │   └── research_planner_executor_agent.py
    │       └── windows_use_autonomous_agent/
    │           ├── windows_use/
    │           │   ├── agent/
    │           │   │   ├── prompt/
    │           │   │   │   ├── action.md
    │           │   │   │   ├── answer.md
    │           │   │   │   ├── observation.md
    │           │   │   │   ├── service.py
    │           │   │   │   └── system.md
    │           │   │   ├── registry/
    │           │   │   │   ├── service.py
    │           │   │   │   └── views.py
    │           │   │   ├── tools/
    │           │   │   │   ├── __init__.py
    │           │   │   │   ├── service.py
    │           │   │   │   └── views.py
    │           │   │   ├── __init__.py
    │           │   │   ├── service.py
    │           │   │   ├── utils.py
    │           │   │   └── views.py
    │           │   ├── desktop/
    │           │   │   ├── __init__.py
    │           │   │   ├── config.py
    │           │   │   └── views.py
    │           │   ├── tree/
    │           │   │   ├── __init__.py
    │           │   │   ├── config.py
    │           │   │   └── views.py
    │           │   └── __init__.py
    │           ├── README.md
    │           ├── main.py
    │           └── pyproject.toml
    ├── advanced_llm_apps/
    │   ├── chat_with_X_tutorials/
    │   │   ├── chat_with_github/
    │   │   │   ├── README.md
    │   │   │   ├── chat_github.py
    │   │   │   ├── chat_github_llama3.py
    │   │   │   └── requirements.txt
    │   │   ├── chat_with_gmail/
    │   │   │   ├── README.md
    │   │   │   ├── chat_gmail.py
    │   │   │   └── requirements.txt
    │   │   ├── chat_with_pdf/
    │   │   │   ├── README.md
    │   │   │   ├── chat_pdf.py
    │   │   │   ├── chat_pdf_llama3.2.py
    │   │   │   ├── chat_pdf_llama3.py
    │   │   │   └── requirements.txt
    │   │   ├── chat_with_research_papers/
    │   │   │   ├── README.md
    │   │   │   ├── chat_arxiv.py
    │   │   │   ├── chat_arxiv_llama3.py
    │   │   │   └── requirements.txt
    │   │   ├── chat_with_substack/
    │   │   │   ├── README.md
    │   │   │   ├── chat_substack.py
    │   │   │   └── requirements.txt
    │   │   ├── chat_with_youtube_videos/
    │   │   │   ├── FIX_SUMMARY.md
    │   │   │   ├── README.md
    │   │   │   ├── chat_youtube.py
    │   │   │   ├── requirements.txt
    │   │   │   └── test_session_state.py
    │   │   └── streaming_ai_chatbot/
    │   │       ├── steps/
    │   │       │   ├── ai-response.step.ts
    │   │       │   ├── chat-api.step.ts
    │   │       │   └── conversation.stream.ts
    │   │       ├── README.md
    │   │       ├── motia-workbench.json
    │   │       ├── package.json
    │   │       ├── tsconfig.json
    │   │       └── types.d.ts
    │   ├── chat-with-tarots/
    │   │   ├── helpers/
    │   │   │   └── help_func.py
    │   │   ├── README.md
    │   │   ├── app.py
    │   │   └── requirements.txt
    │   ├── cursor_ai_experiments/
    │   │   ├── llm_router_app/
    │   │   │   ├── README.md
    │   │   │   ├── llm_router.py
    │   │   │   └── requirements.txt
    │   │   ├── local_chatgpt_clone/
    │   │   │   ├── README.md
    │   │   │   ├── chatgpt_clone_llama3.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_web_scrapper.py
    │   │   ├── chatgpt_clone_llama3.py
    │   │   ├── multi_agent_researcher.py
    │   │   └── requirements.txt
    │   ├── gpt_oss_critique_improvement_loop/
    │   │   ├── README.md
    │   │   ├── requirements.txt
    │   │   └── streamlit_app.py
    │   ├── llm_apps_with_memory_tutorials/
    │   │   ├── ai_arxiv_agent_memory/
    │   │   │   ├── README.md
    │   │   │   ├── ai_arxiv_agent_memory.py
    │   │   │   └── requirements.txt
    │   │   ├── ai_travel_agent_memory/
    │   │   │   ├── README.md
    │   │   │   ├── requirements.txt
    │   │   │   └── travel_agent_memory.py
    │   │   ├── llama3_stateful_chat/
    │   │   │   ├── local_llama3_chat.py
    │   │   │   └── requirements.txt
    │   │   ├── llm_app_personalized_memory/
    │   │   │   ├── README.md
    │   │   │   ├── llm_app_memory.py
    │   │   │   └── requirements.txt
    │   │   ├── local_chatgpt_with_memory/
    │   │   │   ├── README.md
    │   │   │   ├── local_chatgpt_memory.py
    │   │   │   └── requirements.txt
    │   │   └── multi_llm_memory/
    │   │       ├── README.md
    │   │       ├── multi_llm_memory.py
    │   │       └── requirements.txt
    │   ├── llm_finetuning_tutorials/
    │   │   ├── gemma3_finetuning/
    │   │   │   ├── README.md
    │   │   │   ├── finetune_gemma3.py
    │   │   │   └── requirements.txt
    │   │   └── llama3.2_finetuning/
    │   │       ├── README.md
    │   │       ├── finetune_llama3.2.py
    │   │       └── requirements.txt
    │   ├── llm_optimization_tools/
    │   │   ├── headroom_context_optimization/
    │   │   │   ├── README.md
    │   │   │   ├── headroom_demo.py
    │   │   │   └── requirements.txt
    │   │   ├── toonify_token_optimization/
    │   │   │   ├── README.md
    │   │   │   ├── quick_test.py
    │   │   │   ├── requirements.txt
    │   │   │   ├── toonify_app.py
    │   │   │   └── toonify_demo.py
    │   │   └── README.md
    │   ├── multimodal_video_moment_finder/
    │   │   ├── backend/
    │   │   │   ├── requirements.txt
    │   │   │   ├── server.py
    │   │   │   └── video_store.py
    │   │   ├── frontend/
    │   │   │   ├── app/
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   ├── README.md
    │   │   │   ├── next.config.ts
    │   │   │   ├── package-lock.json
    │   │   │   ├── package.json
    │   │   │   └── tsconfig.json
    │   │   └── README.md
    │   ├── resume_job_matcher/
    │   │   ├── README.md
    │   │   ├── app.py
    │   │   └── requirements.txt
    │   └── thinkpath_chatbot_app/
    │       ├── README.md
    │       ├── index.html
    │       ├── main.js
    │       ├── package-lock.json
    │       └── package.json
    ├── agent_skills/
    │   ├── advisor-orchestrator-worker/
    │   │   ├── references/
    │   │   │   ├── advisor-consult.md
    │   │   │   ├── fallbacks.md
    │   │   │   └── worker-brief.md
    │   │   ├── README.md
    │   │   └── SKILL.md
    │   ├── evals/
    │   │   ├── advisor-orchestrator-worker/
    │   │   │   ├── evals.json
    │   │   │   └── trigger-cases.json
    │   │   ├── project-graveyard/
    │   │   │   ├── evals.json
    │   │   │   ├── test_graveyard.py
    │   │   │   └── trigger-cases.json
    │   │   ├── tools/
    │   │   │   ├── run_trigger_evals.py
    │   │   │   ├── skill_lint.py
    │   │   │   └── skill_scanner.py
    │   │   └── README.md
    │   ├── project-graveyard/
    │   │   ├── references/
    │   │   │   └── causes-of-death.md
    │   │   ├── scripts/
    │   │   │   └── graveyard.py
    │   │   ├── README.md
    │   │   └── SKILL.md
    │   ├── self-improving-agent-skills/
    │   │   ├── backend/
    │   │   │   ├── adk_optimizer.py
    │   │   │   ├── app.py
    │   │   │   └── requirements.txt
    │   │   ├── frontend/
    │   │   │   ├── src/
    │   │   │   │   ├── app/
    │   │   │   │   │   ├── globals.css
    │   │   │   │   │   ├── layout.tsx
    │   │   │   │   │   └── page.tsx
    │   │   │   │   └── components/
    │   │   │   │       ├── ConfigStep.tsx
    │   │   │   │       ├── ResultsStep.tsx
    │   │   │   │       ├── RunningStep.tsx
    │   │   │   │       ├── StepIndicator.tsx
    │   │   │   │       ├── ThemeToggle.tsx
    │   │   │   │       └── UploadStep.tsx
    │   │   │   ├── next-env.d.ts
    │   │   │   ├── next.config.ts
    │   │   │   ├── package-lock.json
    │   │   │   ├── package.json
    │   │   │   ├── tailwind.config.ts
    │   │   │   └── tsconfig.json
    │   │   └── README.md
    │   └── README.md
    ├── ai_agent_framework_crash_course/
    │   ├── google_adk_crash_course/
    │   │   ├── 1_starter_agent/
    │   │   │   ├── creative_writing_agent/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── agent.py
    │   │   │   ├── README.md
    │   │   │   └── requirements.txt
    │   │   ├── 2_model_agnostic_agent/
    │   │   │   ├── 2_1_openai_adk_agent/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── agent.py
    │   │   │   ├── 2_2_anthropic_adk_agent/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── agent.py
    │   │   │   ├── README.md
    │   │   │   └── requirements.txt
    │   │   ├── 3_structured_output_agent/
    │   │   │   ├── 3_1_customer_support_ticket_agent/
    │   │   │   │   ├── customer_support_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 3_2_email_agent/
    │   │   │   │   ├── email_generator_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   └── README.md
    │   │   ├── 4_tool_using_agent/
    │   │   │   ├── 4_1_builtin_tools/
    │   │   │   │   ├── code_exec_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── search_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 4_2_function_tools/
    │   │   │   │   ├── calculator_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── agent.py
    │   │   │   │   │   └── tools.py
    │   │   │   │   ├── utility_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── agent.py
    │   │   │   │   │   └── tools.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 4_3_thirdparty_tools/
    │   │   │   │   ├── crewai_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── langchain_agent/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 4_4_mcp_tools/
    │   │   │   │   ├── filesystem_agent/
    │   │   │   │   │   ├── README.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── firecrawl_agent/
    │   │   │   │   │   ├── README.md
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   └── agent.py
    │   │   │   │   ├── README.md
    │   │   │   │   └── requirements.txt
    │   │   │   └── README.md
    │   │   ├── 5_memory_agent/
    │   │   │   ├── 5_1_in_memory_conversation_agent/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 5_2_persistent_conversation_agent/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   └── README.md
    │   │   ├── 6_callbacks/
    │   │   │   ├── 6_1_agent_lifecycle_callbacks/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 6_2_llm_interaction_callbacks/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 6_3_tool_execution_callbacks/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   └── README.md
    │   │   ├── 7_plugins/
    │   │   │   ├── README.md
    │   │   │   ├── agent.py
    │   │   │   ├── app.py
    │   │   │   └── requirements.txt
    │   │   ├── 8_simple_multi_agent/
    │   │   │   ├── multi_agent_researcher/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── agent.py
    │   │   │   ├── README.md
    │   │   │   └── requirements.txt
    │   │   ├── 9_multi_agent_patterns/
    │   │   │   ├── 9_1_sequential_agent/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   ├── app.py
    │   │   │   │   └── requirements.txt
    │   │   │   ├── 9_2_loop_agent/
    │   │   │   │   ├── README.md
    │   │   │   │   ├── agent.py
    │   │   │   │   └── app.py
    │   │   │   └── 9_3_parallel_agent/
    │   │   │       ├── README.md
    │   │   │       ├── agent.py
    │   │   │       ├── app.py
    │   │   │       └── requirements.txt
    │   │   ├── adk_yaml_examples/
    │   │   │   └── multi_agent_web_research_team/
    │   │   │       ├── multi_agent_web_researcher/
    │   │   │       │   ├── __init__.py
    │   │   │       │   ├── research_agent.yaml
    │   │   │       │   ├── root_agent.yaml
    │   │   │       │   └── summary_agent.yaml
    │   │   │       ├── README.md
    │   │   │       └── requirements.txt
    │   │   └── README.md
    │   └── openai_sdk_crash_course/
    │       ├── 1_starter_agent/
    │       │   ├── 1_personal_assistant_agent/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── app.py
    │       │   └── requirements.txt
    │       ├── 10_tracing_observability/
    │       │   ├── 10_1_default_tracing/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 10_2_custom_tracing/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── custom_tracing.py
    │       │   ├── default_tracing.py
    │       │   └── requirements.txt
    │       ├── 11_voice/
    │       │   ├── realtime/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   ├── agent.py
    │       │   │   └── requirements.txt
    │       │   ├── static/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   ├── agent.py
    │       │   │   ├── requirements.txt
    │       │   │   └── util.py
    │       │   ├── streamed/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   ├── agent.py
    │       │   │   ├── requirements.txt
    │       │   │   └── util.py
    │       │   ├── README.md
    │       │   └── __init__.py
    │       ├── 2_structured_output_agent/
    │       │   ├── 2_1_support_ticket_agent/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 2_2_product_review_agent/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── product_review_agent.py
    │       │   ├── requirements.txt
    │       │   └── support_ticket_agent.py
    │       ├── 3_tool_using_agent/
    │       │   ├── 3_1_function_tools/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   ├── agent.py
    │       │   │   └── tools.py
    │       │   ├── 3_2_builtin_tools/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 3_3_agents_as_tools/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   ├── advanced_agent.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   └── calculator_agent.py
    │       ├── 4_running_agents/
    │       │   ├── 4_1_execution_methods/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 4_2_conversation_management/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 4_3_run_configuration/
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 4_4_streaming_events/
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── agent_runner.py
    │       │   └── requirements.txt
    │       ├── 5_context_management/
    │       │   ├── README.md
    │       │   └── agent.py
    │       ├── 6_guardrails_validation/
    │       │   ├── README.md
    │       │   └── agent.py
    │       ├── 7_sessions/
    │       │   ├── 7_1_basic_sessions/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 7_2_memory_operations/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 7_3_multi_sessions/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── requirements.txt
    │       │   └── streamlit_sessions_app.py
    │       ├── 8_handoffs_delegation/
    │       │   ├── 8_1_basic_handoffs/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 8_2_advanced_handoffs/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── advanced_handoffs.py
    │       │   ├── basic_handoffs.py
    │       │   └── requirements.txt
    │       ├── 9_multi_agent_orchestration/
    │       │   ├── 9_1_parallel_execution/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── 9_2_agents_as_tools/
    │       │   │   ├── README.md
    │       │   │   ├── __init__.py
    │       │   │   └── agent.py
    │       │   ├── README.md
    │       │   ├── agents_as_tools.py
    │       │   ├── parallel_execution.py
    │       │   └── requirements.txt
    │       └── README.md
    ├── always_on_agents/
    │   └── always_on_hn_briefing_agent/
    │       ├── tests/
    │       │   ├── eval/
    │       │   │   └── eval_config.yaml
    │       │   └── unit/
    │       │       ├── test_scheduler_api.py
    │       │       └── test_scout.py
    │       ├── README.md
    │       ├── __init__.py
    │       ├── agent.py
    │       ├── delivery.py
    │       ├── requirements.txt
    │       ├── scheduler_api.py
    │       └── scout.py
    ├── generative_ui_agents/
    │   ├── ai-dashboard-canvas-agent/
    │   │   ├── agent/
    │   │   │   ├── agent.py
    │   │   │   ├── instructions.py
    │   │   │   ├── modifiers.py
    │   │   │   ├── requirements.txt
    │   │   │   ├── server.py
    │   │   │   ├── state.py
    │   │   │   └── tools.py
    │   │   ├── scripts/
    │   │   │   ├── run-agent.sh
    │   │   │   └── setup-agent.sh
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   │   ├── api/
    │   │   │   │   │   └── copilotkit/
    │   │   │   │   │       └── route.ts
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   ├── components/
    │   │   │   │   ├── chat/
    │   │   │   │   │   ├── actions/
    │   │   │   │   │   │   ├── charts.tsx
    │   │   │   │   │   │   ├── index.tsx
    │   │   │   │   │   │   └── search.tsx
    │   │   │   │   │   ├── layout/
    │   │   │   │   │   │   ├── assistant-message.tsx
    │   │   │   │   │   │   ├── cursor.tsx
    │   │   │   │   │   │   ├── header.tsx
    │   │   │   │   │   │   ├── input.tsx
    │   │   │   │   │   │   ├── markdown.tsx
    │   │   │   │   │   │   ├── suggestion.tsx
    │   │   │   │   │   │   └── user-message.tsx
    │   │   │   │   │   ├── chat.tsx
    │   │   │   │   │   └── mobile-chat.tsx
    │   │   │   │   ├── dashboard/
    │   │   │   │   │   ├── charts/
    │   │   │   │   │   │   ├── chart-card.tsx
    │   │   │   │   │   │   ├── chart-grid.tsx
    │   │   │   │   │   │   ├── chart-renderer.tsx
    │   │   │   │   │   │   ├── chart-type-icon.tsx
    │   │   │   │   │   │   └── index.tsx
    │   │   │   │   │   ├── layout/
    │   │   │   │   │   │   ├── charts.tsx
    │   │   │   │   │   │   └── metrics.tsx
    │   │   │   │   │   ├── metrics/
    │   │   │   │   │   │   ├── index.tsx
    │   │   │   │   │   │   └── pinnedMetrics.tsx
    │   │   │   │   │   └── dashboard.tsx
    │   │   │   │   └── ui/
    │   │   │   │       ├── avatar.tsx
    │   │   │   │       ├── badge.tsx
    │   │   │   │       ├── button.tsx
    │   │   │   │       ├── card.tsx
    │   │   │   │       ├── chart.tsx
    │   │   │   │       ├── dialog.tsx
    │   │   │   │       ├── dropdown-menu.tsx
    │   │   │   │       ├── input.tsx
    │   │   │   │       ├── progress.tsx
    │   │   │   │       ├── separator.tsx
    │   │   │   │       ├── tabs.tsx
    │   │   │   │       ├── textarea.tsx
    │   │   │   │       └── tooltip.tsx
    │   │   │   └── lib/
    │   │   │       ├── isMobile.ts
    │   │   │       ├── types.ts
    │   │   │       └── utils.ts
    │   │   ├── AGENTS.md
    │   │   ├── README.md
    │   │   ├── components.json
    │   │   ├── next.config.ts
    │   │   ├── package.json
    │   │   ├── pnpm-lock.yaml
    │   │   └── tsconfig.json
    │   ├── ai-deep-research-agent/
    │   │   ├── agent/
    │   │   │   ├── agent.py
    │   │   │   ├── main.py
    │   │   │   ├── pyproject.toml
    │   │   │   ├── railway.toml
    │   │   │   └── tools.py
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   │   ├── api/
    │   │   │   │   │   └── copilotkit/
    │   │   │   │   │       └── route.ts
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   ├── components/
    │   │   │   │   ├── FileViewerModal.tsx
    │   │   │   │   ├── ToolCard.tsx
    │   │   │   │   └── Workspace.tsx
    │   │   │   └── types/
    │   │   │       └── research.ts
    │   │   ├── README.md
    │   │   ├── next.config.ts
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   ├── railway.json
    │   │   ├── railway.toml
    │   │   └── tsconfig.json
    │   ├── ai-financial-coach-agent/
    │   │   ├── agent/
    │   │   │   ├── main.py
    │   │   │   └── pyproject.toml
    │   │   ├── fixtures/
    │   │   │   └── default.json
    │   │   ├── scripts/
    │   │   │   ├── run-agent.sh
    │   │   │   └── setup-agent.sh
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   │   ├── api/
    │   │   │   │   │   └── copilotkit/
    │   │   │   │   │       └── route.ts
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   ├── components/
    │   │   │   │   ├── budget-analysis-card.tsx
    │   │   │   │   ├── debt-reduction-card.tsx
    │   │   │   │   ├── financial-form.tsx
    │   │   │   │   ├── savings-strategy-card.tsx
    │   │   │   │   └── tool-status-card.tsx
    │   │   │   └── lib/
    │   │   │       └── types.ts
    │   │   ├── README.md
    │   │   ├── docker-compose.test.yml
    │   │   ├── entrypoint.sh
    │   │   ├── next.config.ts
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   └── tsconfig.json
    │   ├── ai-mcp-app-builder/
    │   │   ├── apps/
    │   │   │   ├── mcp-use-server/
    │   │   │   │   ├── .agent/
    │   │   │   │   │   ├── skills/
    │   │   │   │   │   │   ├── chatgpt-app-builder/
    │   │   │   │   │   │   │   ├── evals/
    │   │   │   │   │   │   │   │   ├── README.md
    │   │   │   │   │   │   │   │   ├── architecture.json
    │   │   │   │   │   │   │   │   ├── discover.json
    │   │   │   │   │   │   │   │   ├── skill.json
    │   │   │   │   │   │   │   │   ├── state-and-context.json
    │   │   │   │   │   │   │   │   ├── ui-guidelines.json
    │   │   │   │   │   │   │   │   └── widgets.json
    │   │   │   │   │   │   │   ├── references/
    │   │   │   │   │   │   │   │   ├── architecture.md
    │   │   │   │   │   │   │   │   ├── components-api.md
    │   │   │   │   │   │   │   │   ├── csp-and-metadata.md
    │   │   │   │   │   │   │   │   ├── discover.md
    │   │   │   │   │   │   │   │   ├── server-and-widgets.md
    │   │   │   │   │   │   │   │   ├── setup.md
    │   │   │   │   │   │   │   │   ├── state-and-context.md
    │   │   │   │   │   │   │   │   ├── ui-guidelines.md
    │   │   │   │   │   │   │   │   └── widget-patterns.md
    │   │   │   │   │   │   │   ├── LICENSE.txt
    │   │   │   │   │   │   │   └── SKILL.md
    │   │   │   │   │   │   ├── mcp-apps-builder/
    │   │   │   │   │   │   │   ├── references/
    │   │   │   │   │   │   │   │   ├── authentication/
    │   │   │   │   │   │   │   │   │   ├── custom.md
    │   │   │   │   │   │   │   │   │   ├── overview.md
    │   │   │   │   │   │   │   │   │   ├── supabase.md
    │   │   │   │   │   │   │   │   │   └── workos.md
    │   │   │   │   │   │   │   │   ├── foundations/
    │   │   │   │   │   │   │   │   │   ├── architecture.md
    │   │   │   │   │   │   │   │   │   ├── concepts.md
    │   │   │   │   │   │   │   │   │   ├── deployment.md
    │   │   │   │   │   │   │   │   │   └── quickstart.md
    │   │   │   │   │   │   │   │   ├── patterns/
    │   │   │   │   │   │   │   │   │   └── common-patterns.md
    │   │   │   │   │   │   │   │   ├── server/
    │   │   │   │   │   │   │   │   │   ├── prompts.md
    │   │   │   │   │   │   │   │   │   ├── resources.md
    │   │   │   │   │   │   │   │   │   ├── response-helpers.md
    │   │   │   │   │   │   │   │   │   └── tools.md
    │   │   │   │   │   │   │   │   └── widgets/
    │   │   │   │   │   │   │   │       ├── advanced.md
    │   │   │   │   │   │   │   │       ├── basics.md
    │   │   │   │   │   │   │   │       ├── interactivity.md
    │   │   │   │   │   │   │   │       ├── state.md
    │   │   │   │   │   │   │   │       └── ui-guidelines.md
    │   │   │   │   │   │   │   ├── LICENSE.txt
    │   │   │   │   │   │   │   └── SKILL.md
    │   │   │   │   │   │   └── mcp-builder/
    │   │   │   │   │   │       ├── evals/
    │   │   │   │   │   │       │   ├── README.md
    │   │   │   │   │   │       │   ├── architecture.json
    │   │   │   │   │   │       │   ├── implementation.json
    │   │   │   │   │   │       │   ├── skill.json
    │   │   │   │   │   │       │   └── widgets.json
    │   │   │   │   │   │       ├── references/
    │   │   │   │   │   │       │   ├── design-and-architecture.md
    │   │   │   │   │   │       │   ├── resource-templates.md
    │   │   │   │   │   │       │   ├── response-helpers.md
    │   │   │   │   │   │       │   ├── tools-and-resources.md
    │   │   │   │   │   │       │   └── widgets.md
    │   │   │   │   │   │       ├── LICENSE.txt
    │   │   │   │   │   │       └── SKILL.md
    │   │   │   │   │   └── README.md
    │   │   │   │   ├── resources/
    │   │   │   │   │   ├── product-search-result/
    │   │   │   │   │   │   ├── components/
    │   │   │   │   │   │   │   ├── Accordion.tsx
    │   │   │   │   │   │   │   ├── AccordionItem.tsx
    │   │   │   │   │   │   │   ├── Carousel.tsx
    │   │   │   │   │   │   │   ├── CarouselItem.tsx
    │   │   │   │   │   │   │   └── CarouselSkeleton.tsx
    │   │   │   │   │   │   ├── hooks/
    │   │   │   │   │   │   │   └── useCarouselAnimation.ts
    │   │   │   │   │   │   ├── types.ts
    │   │   │   │   │   │   └── widget.tsx
    │   │   │   │   │   └── styles.css
    │   │   │   │   ├── tools/
    │   │   │   │   │   └── product-search.ts
    │   │   │   │   ├── .pnpmfile-approve.json
    │   │   │   │   ├── README.md
    │   │   │   │   ├── build.dev.ts
    │   │   │   │   ├── build.prod.ts
    │   │   │   │   ├── index.ts
    │   │   │   │   ├── package.json
    │   │   │   │   ├── template.ts
    │   │   │   │   └── tsconfig.json
    │   │   │   ├── threejs-server/
    │   │   │   │   ├── src/
    │   │   │   │   │   ├── global.css
    │   │   │   │   │   ├── mcp-app-wrapper.tsx
    │   │   │   │   │   └── threejs-app.tsx
    │   │   │   │   ├── README.md
    │   │   │   │   ├── mcp-app.html
    │   │   │   │   ├── package.json
    │   │   │   │   ├── server-utils.ts
    │   │   │   │   ├── server.ts
    │   │   │   │   ├── test-input.json
    │   │   │   │   ├── tsconfig.json
    │   │   │   │   └── vite.config.ts
    │   │   │   └── web/
    │   │   │       ├── app/
    │   │   │       │   ├── api/
    │   │   │       │   │   ├── call-tool/
    │   │   │       │   │   │   └── route.ts
    │   │   │       │   │   ├── copilotkit/
    │   │   │       │   │   │   └── route.ts
    │   │   │       │   │   ├── mastra-agent/
    │   │   │       │   │   │   └── route.ts
    │   │   │       │   │   ├── mcp-introspect/
    │   │   │       │   │   │   └── route.ts
    │   │   │       │   │   └── workspace/
    │   │   │       │   │       ├── download/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       ├── edit-file/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       ├── exec/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       ├── info/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       ├── provision/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       ├── read-file/
    │   │   │       │   │       │   └── route.ts
    │   │   │       │   │       └── write-file/
    │   │   │       │   │           └── route.ts
    │   │   │       │   ├── components/
    │   │   │       │   │   ├── BuilderAgentProvider.tsx
    │   │   │       │   │   ├── ChatSuggestions.tsx
    │   │   │       │   │   ├── CopilotKitProvider.tsx
    │   │   │       │   │   ├── McpAppPreview.tsx
    │   │   │       │   │   ├── McpServerManager.tsx
    │   │   │       │   │   ├── McpTestPromptsAction.tsx
    │   │   │       │   │   ├── ToolCallPreview.tsx
    │   │   │       │   │   ├── ToolCallRenderer.tsx
    │   │   │       │   │   ├── ToolDetail.tsx
    │   │   │       │   │   └── shared.tsx
    │   │   │       │   ├── constants/
    │   │   │       │   │   ├── branding.ts
    │   │   │       │   │   ├── chatStarters.ts
    │   │   │       │   │   └── mcpServers.ts
    │   │   │       │   ├── hooks/
    │   │   │       │   │   ├── useLocalStorage.ts
    │   │   │       │   │   ├── useMcpIntrospect.ts
    │   │   │       │   │   └── useToolConfigStore.ts
    │   │   │       │   ├── globals.css
    │   │   │       │   ├── layout.tsx
    │   │   │       │   └── page.tsx
    │   │   │       ├── lib/
    │   │   │       │   ├── workspace/
    │   │   │       │   │   ├── e2b.ts
    │   │   │       │   │   ├── index.ts
    │   │   │       │   │   ├── merge-download-kit.ts
    │   │   │       │   │   └── types.ts
    │   │   │       │   ├── mcp-defaults.ts
    │   │   │       │   └── open-download.ts
    │   │   │       ├── README.md
    │   │   │       ├── next.config.ts
    │   │   │       ├── package.json
    │   │   │       └── tsconfig.json
    │   │   ├── README.md
    │   │   ├── package.json
    │   │   ├── pnpm-lock.yaml
    │   │   ├── pnpm-workspace.yaml
    │   │   ├── render.yaml
    │   │   └── turbo.json
    │   ├── ai-shadcn-component-generator/
    │   │   ├── .claude/
    │   │   │   └── settings.json
    │   │   ├── apps/
    │   │   │   ├── agent/
    │   │   │   │   ├── src/
    │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   ├── bounded_memory_saver.py
    │   │   │   │   │   ├── middleware.py
    │   │   │   │   │   ├── patches.py
    │   │   │   │   │   └── search.py
    │   │   │   │   ├── main.py
    │   │   │   │   └── pyproject.toml
    │   │   │   ├── runtime/
    │   │   │   │   ├── package.json
    │   │   │   │   ├── resilience.ts
    │   │   │   │   ├── server.ts
    │   │   │   │   └── tsconfig.json
    │   │   │   └── ui/
    │   │   │       ├── src/
    │   │   │       │   ├── components/
    │   │   │       │   │   ├── chat/
    │   │   │       │   │   │   ├── chat-kit.tsx
    │   │   │       │   │   │   └── input.tsx
    │   │   │       │   │   ├── ui/
    │   │   │       │   │   │   ├── accordion.tsx
    │   │   │       │   │   │   ├── alert-dialog.tsx
    │   │   │       │   │   │   ├── alert.tsx
    │   │   │       │   │   │   ├── aspect-ratio.tsx
    │   │   │       │   │   │   ├── avatar.tsx
    │   │   │       │   │   │   ├── badge.tsx
    │   │   │       │   │   │   ├── breadcrumb.tsx
    │   │   │       │   │   │   ├── button-group.tsx
    │   │   │       │   │   │   ├── button.tsx
    │   │   │       │   │   │   ├── calendar.tsx
    │   │   │       │   │   │   ├── card.tsx
    │   │   │       │   │   │   ├── carousel.tsx
    │   │   │       │   │   │   ├── chart.tsx
    │   │   │       │   │   │   ├── checkbox.tsx
    │   │   │       │   │   │   ├── code-block.tsx
    │   │   │       │   │   │   ├── collapsible.tsx
    │   │   │       │   │   │   ├── combobox.tsx
    │   │   │       │   │   │   ├── command.tsx
    │   │   │       │   │   │   ├── context-menu.tsx
    │   │   │       │   │   │   ├── dialog.tsx
    │   │   │       │   │   │   ├── direction.tsx
    │   │   │       │   │   │   ├── drawer.tsx
    │   │   │       │   │   │   ├── dropdown-menu.tsx
    │   │   │       │   │   │   ├── empty.tsx
    │   │   │       │   │   │   ├── field.tsx
    │   │   │       │   │   │   ├── form.tsx
    │   │   │       │   │   │   ├── hover-card.tsx
    │   │   │       │   │   │   ├── input-group.tsx
    │   │   │       │   │   │   ├── input-otp.tsx
    │   │   │       │   │   │   ├── input.tsx
    │   │   │       │   │   │   ├── item.tsx
    │   │   │       │   │   │   ├── kbd.tsx
    │   │   │       │   │   │   ├── label.tsx
    │   │   │       │   │   │   ├── layout.tsx
    │   │   │       │   │   │   ├── menubar.tsx
    │   │   │       │   │   │   ├── native-select.tsx
    │   │   │       │   │   │   ├── navigation-menu.tsx
    │   │   │       │   │   │   ├── pagination.tsx
    │   │   │       │   │   │   ├── popover.tsx
    │   │   │       │   │   │   ├── progress.tsx
    │   │   │       │   │   │   ├── radio-group.tsx
    │   │   │       │   │   │   ├── resizable.tsx
    │   │   │       │   │   │   ├── scroll-area.tsx
    │   │   │       │   │   │   ├── select.tsx
    │   │   │       │   │   │   ├── separator.tsx
    │   │   │       │   │   │   ├── sheet.tsx
    │   │   │       │   │   │   ├── sidebar.tsx
    │   │   │       │   │   │   ├── simple-chart.tsx
    │   │   │       │   │   │   ├── simple-select.tsx
    │   │   │       │   │   │   ├── skeleton.tsx
    │   │   │       │   │   │   ├── slider.tsx
    │   │   │       │   │   │   ├── sonner.tsx
    │   │   │       │   │   │   ├── spinner.tsx
    │   │   │       │   │   │   ├── switch.tsx
    │   │   │       │   │   │   ├── table.tsx
    │   │   │       │   │   │   ├── tabs.tsx
    │   │   │       │   │   │   ├── textarea.tsx
    │   │   │       │   │   │   ├── toggle-group.tsx
    │   │   │       │   │   │   ├── toggle.tsx
    │   │   │       │   │   │   └── tooltip.tsx
    │   │   │       │   │   ├── app-header.tsx
    │   │   │       │   │   ├── custom-message-renderer.tsx
    │   │   │       │   │   ├── export-panel.tsx
    │   │   │       │   │   ├── squircle.tsx
    │   │   │       │   │   └── weather.tsx
    │   │   │       │   ├── hooks/
    │   │   │       │   │   └── use-mobile.ts
    │   │   │       │   ├── lib/
    │   │   │       │   │   ├── chat-theme.ts
    │   │   │       │   │   ├── suggestions.ts
    │   │   │       │   │   ├── tree-to-jsx.ts
    │   │   │       │   │   └── utils.ts
    │   │   │       │   ├── App.tsx
    │   │   │       │   ├── globals.css
    │   │   │       │   ├── main.tsx
    │   │   │       │   └── vite-env.d.ts
    │   │   │       ├── components.json
    │   │   │       ├── index.html
    │   │   │       ├── package.json
    │   │   │       ├── tsconfig.json
    │   │   │       └── vite.config.ts
    │   │   ├── .mcp.json
    │   │   ├── README.md
    │   │   ├── package.json
    │   │   ├── pnpm-workspace.yaml
    │   │   ├── render.yaml
    │   │   └── tsconfig.json
    │   ├── generative-ui-starter-project/
    │   │   ├── agent/
    │   │   │   ├── src/
    │   │   │   │   ├── a2ui/
    │   │   │   │   │   ├── schemas/
    │   │   │   │   │   │   ├── __init__.py
    │   │   │   │   │   │   └── flight_schema.json
    │   │   │   │   │   └── __init__.py
    │   │   │   │   ├── a2ui_dynamic_schema.py
    │   │   │   │   ├── a2ui_fixed_schema.py
    │   │   │   │   ├── query.py
    │   │   │   │   └── todos.py
    │   │   │   ├── langgraph.json
    │   │   │   ├── main.py
    │   │   │   └── pyproject.toml
    │   │   ├── fixtures/
    │   │   │   └── default.json
    │   │   ├── scripts/
    │   │   │   ├── run-agent.sh
    │   │   │   └── setup-agent.sh
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   │   ├── api/
    │   │   │   │   │   └── copilotkit/
    │   │   │   │   │       └── [[...slug]]/
    │   │   │   │   │           └── route.ts
    │   │   │   │   ├── declarative-generative-ui/
    │   │   │   │   │   ├── definitions.ts
    │   │   │   │   │   └── renderers.tsx
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   ├── components/
    │   │   │   │   ├── example-canvas/
    │   │   │   │   │   ├── index.tsx
    │   │   │   │   │   ├── todo-card.tsx
    │   │   │   │   │   ├── todo-column.tsx
    │   │   │   │   │   └── todo-list.tsx
    │   │   │   │   ├── example-layout/
    │   │   │   │   │   ├── index.tsx
    │   │   │   │   │   └── mode-toggle.tsx
    │   │   │   │   ├── generative-ui/
    │   │   │   │   │   ├── charts/
    │   │   │   │   │   │   ├── bar-chart.tsx
    │   │   │   │   │   │   ├── config.ts
    │   │   │   │   │   │   └── pie-chart.tsx
    │   │   │   │   │   └── meeting-time-picker.tsx
    │   │   │   │   ├── ui/
    │   │   │   │   │   ├── badge.tsx
    │   │   │   │   │   ├── button.tsx
    │   │   │   │   │   ├── card.tsx
    │   │   │   │   │   ├── checkbox.tsx
    │   │   │   │   │   ├── input.tsx
    │   │   │   │   │   ├── separator.tsx
    │   │   │   │   │   └── spinner.tsx
    │   │   │   │   ├── headless-chat.tsx
    │   │   │   │   └── tool-rendering.tsx
    │   │   │   ├── hooks/
    │   │   │   │   ├── index.ts
    │   │   │   │   ├── use-example-suggestions.tsx
    │   │   │   │   ├── use-generative-ui-examples.tsx
    │   │   │   │   └── use-theme.tsx
    │   │   │   └── lib/
    │   │   │       ├── a2ui-theme.css
    │   │   │       └── utils.ts
    │   │   ├── CLAUDE.md
    │   │   ├── README.md
    │   │   ├── docker-compose.test.yml
    │   │   ├── docker-route-override.ts
    │   │   ├── entrypoint.sh
    │   │   ├── next.config.ts
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   ├── serve.py
    │   │   ├── showcase.json
    │   │   └── tsconfig.json
    │   ├── mcp-apps-generative-ui-showcase/
    │   │   ├── mcp-server/
    │   │   │   ├── apps/
    │   │   │   │   ├── flights-app.html
    │   │   │   │   ├── hotels-app.html
    │   │   │   │   ├── kanban-app.html
    │   │   │   │   ├── lucide-icons.js
    │   │   │   │   ├── shared-styles.css
    │   │   │   │   ├── trading-app.html
    │   │   │   │   └── vite.config.ts
    │   │   │   ├── src/
    │   │   │   │   ├── flights.ts
    │   │   │   │   ├── hotels.ts
    │   │   │   │   ├── kanban.ts
    │   │   │   │   └── stocks.ts
    │   │   │   ├── package-lock.json
    │   │   │   ├── package.json
    │   │   │   ├── railway.toml
    │   │   │   ├── server.ts
    │   │   │   └── tsconfig.json
    │   │   ├── public/
    │   │   │   └── sandbox.html
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   │   ├── api/
    │   │   │   │   │   └── copilotkit/
    │   │   │   │   │       └── [[...slug]]/
    │   │   │   │   │           └── route.ts
    │   │   │   │   ├── globals.css
    │   │   │   │   ├── layout.tsx
    │   │   │   │   └── page.tsx
    │   │   │   └── hooks/
    │   │   │       └── use-media-query.ts
    │   │   ├── README.md
    │   │   ├── next.config.ts
    │   │   ├── package.json
    │   │   ├── pnpm-lock.yaml
    │   │   ├── railway.toml
    │   │   └── tsconfig.json
    │   └── README.md
    ├── mcp_ai_agents/
    │   ├── ai_travel_planner_mcp_agent_team/
    │   │   ├── README.md
    │   │   ├── app.py
    │   │   └── requirements.txt
    │   ├── browser_mcp_agent/
    │   │   ├── README.md
    │   │   ├── main.py
    │   │   ├── mcp_agent.config.yaml
    │   │   └── requirements.txt
    │   ├── github_mcp_agent/
    │   │   ├── README.md
    │   │   ├── github_agent.py
    │   │   └── requirements.txt
    │   ├── multi_mcp_agent/
    │   │   ├── README.md
    │   │   ├── multi_mcp_agent.py
    │   │   └── requirements.txt
    │   ├── multi_mcp_agent_router/
    │   │   ├── README.md
    │   │   ├── agent_forge.py
    │   │   └── requirements.txt
    │   └── notion_mcp_agent/
    │       ├── README.md
    │       ├── notion_mcp_agent.py
    │       └── requirements.txt
    ├── rag_tutorials/
    │   ├── agentic_rag_embedding_gemma/
    │   │   ├── README.md
    │   │   ├── agentic_rag_embeddinggemma.py
    │   │   └── requirements.txt
    │   ├── agentic_rag_gpt5/
    │   │   ├── README.md
    │   │   ├── agentic_rag_gpt5.py
    │   │   └── requirements.txt
    │   ├── agentic_rag_math_agent/
    │   │   ├── app/
    │   │   │   ├── benchmark.py
    │   │   │   └── streamlit.py
    │   │   ├── data/
    │   │   │   └── load_gsm8k_data.py
    │   │   ├── logs/
    │   │   │   └── feedback_log.json
    │   │   ├── rag/
    │   │   │   ├── guardrails.py
    │   │   │   ├── query_router.py
    │   │   │   └── vector.py
    │   │   ├── README.md
    │   │   └── requirements.txt
    │   ├── agentic_rag_with_reasoning/
    │   │   ├── README.md
    │   │   ├── rag_reasoning_agent.py
    │   │   └── requirements.txt
    │   ├── ai_blog_search/
    │   │   ├── README.md
    │   │   ├── app.py
    │   │   └── requirements.txt
    │   ├── autonomous_rag/
    │   │   ├── README.md
    │   │   ├── autorag.py
    │   │   └── requirements.txt
    │   ├── contextualai_rag_agent/
    │   │   ├── README.md
    │   │   ├── contextualai_rag_agent.py
    │   │   └── requirements.txt
    │   ├── corrective_rag/
    │   │   ├── README.md
    │   │   ├── corrective_rag.py
    │   │   └── requirements.txt
    │   ├── deepseek_local_rag_agent/
    │   │   ├── README.md
    │   │   ├── deepseek_rag_agent.py
    │   │   └── requirements.txt
    │   ├── gemini_agentic_rag/
    │   │   ├── README.md
    │   │   ├── agentic_rag_gemini.py
    │   │   └── requirements.txt
    │   ├── hybrid_search_rag/
    │   │   ├── README.md
    │   │   ├── main.py
    │   │   └── requirements.txt
    │   ├── knowledge_graph_rag_citations/
    │   │   ├── README.md
    │   │   ├── docker-compose.yml
    │   │   ├── knowledge_graph_rag.py
    │   │   └── requirements.txt
    │   ├── llama3.1_local_rag/
    │   │   ├── README.md
    │   │   ├── llama3.1_local_rag.py
    │   │   └── requirements.txt
    │   ├── local_hybrid_search_rag/
    │   │   ├── README.md
    │   │   ├── local_main.py
    │   │   └── requirements.txt
    │   ├── local_rag_agent/
    │   │   ├── README.md
    │   │   ├── local_rag_agent.py
    │   │   └── requirements.txt
    │   ├── multimodal_agentic_rag/
    │   │   ├── backend/
    │   │   │   ├── agentic_rag_agent/
    │   │   │   │   ├── __init__.py
    │   │   │   │   └── agent.py
    │   │   │   ├── app_state.py
    │   │   │   ├── rag_store.py
    │   │   │   ├── requirements.txt
    │   │   │   └── server.py
    │   │   ├── frontend/
    │   │   │   ├── src/
    │   │   │   │   ├── App.tsx
    │   │   │   │   ├── main.tsx
    │   │   │   │   ├── styles.css
    │   │   │   │   └── vite-env.d.ts
    │   │   │   ├── index.html
    │   │   │   ├── package-lock.json
    │   │   │   ├── package.json
    │   │   │   ├── tsconfig.json
    │   │   │   └── vite.config.ts
    │   │   └── README.md
    │   ├── qwen_local_rag/
    │   │   ├── README.md
    │   │   ├── qwen_local_rag_agent.py
    │   │   └── requirements.txt
    │   ├── rag_agent_cohere/
    │   │   ├── README.md
    │   │   ├── rag_agent_cohere.py
    │   │   └── requirements.txt
    │   ├── rag_chain/
    │   │   ├── README.md
    │   │   ├── app.py
    │   │   └── requirements.txt
    │   ├── rag_database_routing/
    │   │   ├── README.md
    │   │   ├── rag_database_routing.py
    │   │   └── requirements.txt
    │   ├── rag_failure_diagnostics_clinic/
    │   │   ├── README.md
    │   │   ├── rag_failure_diagnostics_clinic.py
    │   │   └── requirements.txt
    │   ├── rag-as-a-service/
    │   │   ├── README.md
    │   │   ├── rag_app.py
    │   │   └── requirements.txt
    │   └── vision_rag/
    │       ├── README.md
    │       ├── requirements.txt
    │       └── vision_rag.py
    ├── starter_ai_agents/
    │   ├── ai_blog_to_podcast_agent/
    │   │   ├── README.md
    │   │   ├── blog_to_podcast_agent.py
    │   │   └── requirements.txt
    │   ├── ai_breakup_recovery_agent/
    │   │   ├── README.md
    │   │   ├── ai_breakup_recovery_agent.py
    │   │   └── requirements.txt
    │   ├── ai_data_analysis_agent/
    │   │   ├── README.md
    │   │   ├── ai_data_analyst.py
    │   │   └── requirements.txt
    │   ├── ai_data_visualisation_agent/
    │   │   ├── README.md
    │   │   ├── ai_data_visualisation_agent.py
    │   │   └── requirements.txt
    │   ├── ai_life_insurance_advisor_agent/
    │   │   ├── README.md
    │   │   ├── life_insurance_advisor_agent.py
    │   │   └── requirements.txt
    │   ├── ai_medical_imaging_agent/
    │   │   ├── README.md
    │   │   ├── ai_medical_imaging.py
    │   │   └── requirements.txt
    │   ├── ai_meme_generator_agent_browseruse/
    │   │   ├── README.md
    │   │   ├── ai_meme_generator_agent.py
    │   │   └── requirements.txt
    │   ├── ai_music_generator_agent/
    │   │   ├── README.md
    │   │   ├── music_generator_agent.py
    │   │   └── requirements.txt
    │   ├── ai_reasoning_agent/
    │   │   ├── README.md
    │   │   ├── local_ai_reasoning_agent.py
    │   │   ├── reasoning_agent.py
    │   │   └── requirements.txt
    │   ├── ai_startup_trend_analysis_agent/
    │   │   ├── README.md
    │   │   ├── requirements.txt
    │   │   └── startup_trends_agent.py
    │   ├── ai_travel_agent/
    │   │   ├── README.MD
    │   │   ├── local_travel_agent.py
    │   │   ├── requirements.txt
    │   │   └── travel_agent.py
    │   ├── mixture_of_agents/
    │   │   ├── mixture-of-agents.py
    │   │   └── requirements.txt
    │   ├── multimodal_ai_agent/
    │   │   ├── README.md
    │   │   ├── multimodal_reasoning_agent.py
    │   │   ├── mutimodal_agent.py
    │   │   └── requirements.txt
    │   ├── openai_research_agent/
    │   │   ├── README.md
    │   │   ├── requirements.txt
    │   │   └── research_agent.py
    │   ├── web_scraping_ai_agent/
    │   │   ├── README.md
    │   │   ├── ai_scrapper.py
    │   │   ├── local_ai_scrapper.py
    │   │   └── requirements.txt
    │   └── xai_finance_agent/
    │       ├── README.md
    │       ├── requirements.txt
    │       └── xai_finance_agent.py
    ├── voice_ai_agents/
    │   ├── ai_audio_tour_agent/
    │   │   ├── README.md
    │   │   ├── agent.py
    │   │   ├── ai_audio_tour_agent.py
    │   │   ├── manager.py
    │   │   ├── printer.py
    │   │   └── requirements.txt
    │   ├── customer_support_voice_agent/
    │   │   ├── README.md
    │   │   ├── customer_support_voice_agent.py
    │   │   └── requirements.txt
    │   ├── insurance_claim_live_agent_team/
    │   │   ├── live_demo/
    │   │   │   ├── app.js
    │   │   │   ├── index.html
    │   │   │   ├── server.py
    │   │   │   └── styles.css
    │   │   ├── README.md
    │   │   ├── __init__.py
    │   │   ├── agent.py
    │   │   ├── examples.py
    │   │   ├── policies.py
    │   │   ├── requirements.txt
    │   │   └── schemas.py
    │   └── voice_rag_openaisdk/
    │       ├── README.md
    │       ├── rag_voice.py
    │       └── requirements.txt
    └── README.md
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
python awesome-llm-apps-main/.github/workflows/claude.yml
```

### Example

```yaml
name: Claude PR Assistant
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]
  pull_request_review:
    types: [submitted]
```

## 📊 Statistics

| Metric | Value |
|--------|-------|
| Total Files | 1427 |
| Total Lines | 307 540 |
| Code Lines | 272 346 |
| Comment Lines | 35 194 |
| Functions | 2844 |
| Classes | 429 |
| Languages Used | 12 |
| Frameworks | 20 |
| Code/Total Ratio | 88.6% |
| Has Tests | ✅ |
| Has Documentation | ✅ |

### Language Breakdown

```
Python          ███████ 35.6%
Markdown        ████ 17.9%
React TSX       ███ 14.3%
TXT             ██ 11.1%
TypeScript      █ 6.5%
JSON            █ 5.7%
JavaScript      █ 3.7%
CSS              1.5%
YAML             1.3%
TOML             1.0%
HTML             0.8%
Shell            0.6%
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
