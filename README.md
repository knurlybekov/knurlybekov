# Karen (Carl) Nurlybekov

Computing Science graduate (TRU, April 2026) in Victoria, BC. I build Python and Django systems that other people run: a document pipeline a client adopted, a gait-analysis web app with Stripe subscriptions, and before that a 16-month government service desk. Looking for junior data/BI analyst, IT support / systems analyst, or junior developer roles, remote in Canada or on Vancouver Island.

## Current work

- **Software Developer (Contract)**, emergency and disaster management consultancy, May 2026 – present. The work is part consulting, part building. I help the client's team pick the repetitive work software should take over, shape the solution with them, then build and run it. So far that is a Django 6 email-evidence system that parses, de-duplicates and files forwarded mail under the client's own categories, and a multi-tenant emergency-plan generator with Postgres row-level security and pgvector hybrid search, deployed as a Coolify Docker Compose stack with pg_dump backups. Private repository.
- **Software Developer, Walking Reset AI**, Jul 2026 – present. [walkingreset.app](https://walkingreset.app): a phone video of someone walking becomes a written gait report. MediaPipe pose estimation, schema-validated Claude tool calls, Django/Celery/Postgres on Azure Container Apps, Stripe subscriptions, English/Russian/German. Private repository.

## Selected public repositories

| Repo | What it is | Stack |
|---|---|---|
| [knowledgebase](https://github.com/knurlybekov/knowledgebase) | Study assistant over the files a linked Google Drive account can open: hybrid retrieval with answers cited to the exact slide or paragraph, and an MCP server that gives an agent read-only tools for multi-document investigations | Django, PostgreSQL + pgvector, Celery, HTMX, MCP |
| [novamart-analytics](https://github.com/knurlybekov/novamart-analytics) | E-commerce operations analysis: 166K+ records through a Medallion pipeline in Snowflake, hypothesis-tested bottlenecks, 5-page Power BI dashboard | Snowflake, SQL, Power BI, DAX, Python |
| [llm_classifier_interface](https://github.com/knurlybekov/llm_classifier_interface) | News classifier: fine-tuned Mistral-7B (QLoRA) with a TF-IDF shortlist behind a REST API; 85% accuracy and 0.82 macro F1 on a 234-article noise-filtered validation set | PyTorch, Hugging Face, Django REST |
| [timeseries_forecasting](https://github.com/knurlybekov/timeseries_forecasting) | S&P 500 forecasting benchmarked against an efficient-market baseline, Monte Carlo risk, paper-trading bot | scikit-learn, Alpaca, AWS Lambda |
| [ToolApp](https://github.com/knurlybekov/ToolApp) | Tools, employees and work zones on a Folium/Leaflet map with Plotly usage reports; built for the Acres Enterprises Industry Innovation Competition (TRU, 2023) | Flask, Azure SQL, Folium, Plotly |
| [socialnetworkBackend](https://github.com/knurlybekov/socialnetworkBackend) | Subscription social-network API with social OAuth | Django REST Framework, PostgreSQL, Docker |
| [HelpDesk](https://github.com/knurlybekov/HelpDesk) | IT help-desk ticketing desktop app with email notifications and service-quality reporting (diploma project) | C#/.NET WinForms |

Capstone (private, client code): led a 4-person team building a multi-agent RAG pipeline for emergency-management regulatory documents, turning them into machine-readable rulesets for an emergency and disaster management consultancy; delivered on the semester deadline and adopted by the client, which led to the contract above.

## Skills

**Data and BI:** SQL (Snowflake, PostgreSQL, Azure SQL, SQL Server), Power BI and DAX, pandas, dimensional and Medallion modelling, hypothesis testing (Mann–Whitney U, chi-square)
**Backend:** Python, Django and Django REST Framework, Flask, Celery/Redis, PostgreSQL with pgvector, Docker Compose, Linux VPS deployment, Azure Container Apps
**ML and LLMs:** PyTorch, scikit-learn, Hugging Face, QLoRA fine-tuning, RAG with hybrid retrieval, Anthropic and OpenAI APIs with schema-validated tool calls, n8n automation
**IT support:** ITIL-aligned ticketing workflow (OTRS 5), user support on on-prem Active Directory and Exchange, Windows fleet support; 10 to 25 tickets a day across a 400-device government fleet, most solved on first contact
**Also:** C#, JavaScript, Folium/Leaflet web maps

## Education

Bachelor of Computing Science, Thompson Rivers University (2021–2026); UREAP undergraduate research award, Dean's List. Diploma in Computer Technology & Software, Turan College (with honours). English and Russian.

## Contact

[LinkedIn](https://www.linkedin.com/in/karennurlybekov/) · nurlybekov.karen@gmail.com · Victoria, BC
