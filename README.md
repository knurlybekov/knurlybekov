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
| [camouflage](https://github.com/knurlybekov/camouflage) | Research code for a UREAP paper: makes a camouflage pattern from one photograph of a site (k-means palette, luminance map, neural style transfer), with a test against two camouflaged object detectors and a field test on printed cloth | scikit-learn, TensorFlow/Keras, PyTorch, OpenCV |
| [ToolApp](https://github.com/knurlybekov/ToolApp) | Tools, employees and work zones on a Folium/Leaflet map with Plotly usage reports; built for the Acres Enterprises Industry Innovation Competition (TRU, 2023) | Flask, Azure SQL, Folium, Plotly |
| [socialnetworkBackend](https://github.com/knurlybekov/socialnetworkBackend) | Subscription social-network API with social OAuth | Django REST Framework, PostgreSQL, Docker |
| [HelpDesk](https://github.com/knurlybekov/HelpDesk) | IT help-desk ticketing desktop app with email notifications and service-quality reporting (diploma project) | C#/.NET WinForms |

Capstone (private, client code): led a 4-person team building a multi-agent RAG pipeline for emergency-management regulatory documents, turning them into machine-readable rulesets for an emergency and disaster management consultancy; delivered on the semester deadline and adopted by the client, which led to the contract above.

## Project videos

Seven of the eight repositories in the table have a video of 20 to 25 seconds. The videos are animations built from the repository's own templates, screenshots, photographs, notebook outputs and code, not screen recordings. Where a screen needs records that the repository does not hold, the records are placeholders. The HelpDesk video shows the forms in English. The app's own interface is in Russian. The previews below are silent. The mp4 link under each one downloads the video with sound.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/knowledgebase"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/knowledgebase.webp" width="100%" alt="knowledgebase video: a question is answered with sentences that cite numbered sources"></a><br><a href="https://github.com/knurlybekov/knowledgebase"><b>knowledgebase</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/knowledgebase.mp4">mp4 with sound, 5.2 MB</a></td>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/novamart-analytics"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/novamart-analytics.webp" width="100%" alt="novamart-analytics video: raw tables become marts, statistical tests confirm the bottlenecks, a Power BI dashboard reads the marts"></a><br><a href="https://github.com/knurlybekov/novamart-analytics"><b>novamart-analytics</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/novamart-analytics.mp4">mp4 with sound, 6.4 MB</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/llm_classifier_interface"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/llm_classifier_interface.webp" width="100%" alt="llm_classifier_interface video: TF-IDF shortlists the categories of an article and a fine-tuned Mistral-7B scores the shortlist"></a><br><a href="https://github.com/knurlybekov/llm_classifier_interface"><b>llm_classifier_interface</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/llm_classifier_interface.mp4">mp4 with sound, 4.0 MB</a></td>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/timeseries_forecasting"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/timeseries_forecasting.webp" width="100%" alt="timeseries_forecasting video: models that forecast next-day S&P 500 returns only match a zero baseline, and a binomial test finds the 54% direction accuracy not significant"></a><br><a href="https://github.com/knurlybekov/timeseries_forecasting"><b>timeseries_forecasting</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/timeseries_forecasting.mp4">mp4 with sound, 2.4 MB</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/camouflage"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/camouflage.webp" width="100%" alt="camouflage video: a photograph gives five colors and a luminance map, and style transfer combines them with an existing pattern into a new one"></a><br><a href="https://github.com/knurlybekov/camouflage"><b>camouflage</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/camouflage.mp4">mp4 with sound, 8.7 MB</a></td>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/ToolApp"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/ToolApp.webp" width="100%" alt="ToolApp video: tools, employees and work zones on a map, then usage reports"></a><br><a href="https://github.com/knurlybekov/ToolApp"><b>ToolApp</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/ToolApp.mp4">mp4 with sound, 7.6 MB</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/knurlybekov/HelpDesk"><img src="https://raw.githubusercontent.com/knurlybekov/knurlybekov/main/videos/HelpDesk.webp" width="100%" alt="HelpDesk video: a ticket is submitted, closed with an email notice and rated"></a><br><a href="https://github.com/knurlybekov/HelpDesk"><b>HelpDesk</b></a> · <a href="https://github.com/knurlybekov/knurlybekov/raw/main/videos/HelpDesk.mp4">mp4 with sound, 3.6 MB</a></td>
<td width="50%"></td>
</tr>
</table>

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
