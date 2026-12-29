**English** · [Español](README.es.md)

# Orecchio: Google Maps review analysis for businesses

Orecchio is a consulting service for businesses (restaurants, hotels, bars and others) that turns **thousands of Google Maps reviews** into useful information. It automatically detects the topics people talk about and measures the **sentiment of each topic**, so owners know what to keep and what to improve without reading every review.

> A business like the steakhouse **Don Julio** (Palermo, Buenos Aires) has ~19,000 reviews: impossible to read them all. Orecchio processes them and summarizes them in a dashboard.

![Dashboard: filters, key figures and topic cloud](docs/capturas/tablero-resumen.png)

*The dashboard is in Spanish, the language of its users. From top to bottom: filters by period (*Período*) and stars (*Estrellas*), key figures, and the most mentioned topics (*Temas más mencionados*). Size shows how often a topic is mentioned; color goes from red (negative) to green (positive).*

## Highlights

- **From link to report:** paste a Google Maps link into the web app and get an interactive dashboard and a PDF.
- **Topics are discovered, not predefined:** an LLM reads a sample of reviews, proposes the 10 main topics and then classifies every review against them.
- **Multilingual:** detects the language of each review and translates it into Spanish. In the example, more than half of the reviews are in other languages.
- **Interactive dashboard in a single HTML file:** no external libraries; the browser recalculates everything when the filters change.
- **Built-in cost control:** password, maximum reviews per analysis, and usage limits per session and for the whole demo.

## How it works (3-step pipeline)

```mermaid
flowchart LR
    G[Google Maps] --> C[collect_reviews.py<br/>Outscraper]
    C --> A[analyze_reviews.py<br/>Claude]
    A --> B[build_dashboard.py<br/>HTML dashboard]
    A --> P[pdf_report.py<br/>PDF report]
```

1. **`collect_reviews.py`** downloads the reviews of a business through the [Outscraper](https://outscraper.com) API: date, user, stars, number of reviews written by the user, and text. It saves raw and normalized versions in `data/`.
2. **`analyze_reviews.py`** uses the **Claude** API (Haiku model) to:
   - discover the 10 main topics from a sample of up to 250 reviews;
   - classify each review, in batches of 20: which topics it mentions and with which sentiment (positive, negative, neutral or mixed);
   - translate the reviews written in other languages into Spanish;
   - write the overall summary, the summary of the 4-star reviews and the most frequent complaints.
3. **`build_dashboard.py`** builds a self-contained HTML dashboard with:
   - filters by period and stars that recalculate the figures, topics and comments;
   - a topic cloud, star distribution and sentiment by topic;
   - real comments: click on a topic to see up to 5, already classified;
   - points to improve: the most repeated complaints.

**How the score is calculated.** Each mention is worth 1 if positive, 0.5 if mixed or neutral, and 0 if negative. The score is the average, from 0 (worst) to 100 (best). The analysis also saves a weighted version, in which users who have written more reviews count more, on a logarithmic scale so that none of them dominates.

## Example: Don Julio

The generated dashboard is in **`dashboard_don-julio.html`** (download it and open it in a browser). It analyzes 721 reviews with text, from December 2025 to June 2026:

| Topic | Name in the dashboard | Mentions | Score (0–100) |
|---|---|---|---|
| Overall experience and special touches | Experiencia general y detalles especiales | 296 | 91 |
| Desserts and drinks | Postres y bebidas | 175 | 85 |
| Sides and starters | Acompañamientos y entrada | 203 | 83 |
| Meat quality | Calidad de la carne | 526 | 81 |
| Service | Atención y servicio | 487 | 76 |
| Atmosphere and comfort | Ambiente y comodidad | 202 | 64 |
| Reservations and access | Reservas y acceso | 119 | 41 |
| Hype and expectations vs reality | Hype y expectativas vs realidad | 141 | **27** |
| Prices and value for money | Precios y relación precio-calidad | 180 | **27** ← main pain point |

The food and the service are strengths. The weak point is the price, and whether the experience lives up to the restaurant's fame. The most repeated specific complaint is "very high prices" (*precios muy altos*).

A tenth topic, specific complaints, is not shown because the dashboard hides topics mentioned in fewer than 10% of the reviews.

![Sentiment by topic](docs/capturas/tablero-temas.png)

*Sentiment by topic (*Sentimiento por tema*): positive in green, mixed in yellow, neutral in gray and negative in red.*

## Web app (Streamlit)

Besides the command-line pipeline, there is a **web app** (`app.py`): paste the Google Maps link of a business, or its name, and it generates the report, which can be downloaded as PDF or HTML.

```bash
pip install -r requirements.txt
streamlit run app.py     # reads the keys from .env
```

**Deployment on Streamlit Community Cloud:** connect this repo at https://share.streamlit.io, set `app.py` as the main file, and add the variables below under *Secrets*.

## Running the pipeline from the command line

```bash
pip install -r requirements.txt
# create a .env file with the keys (see below)
python collect_reviews.py            # set the business inside the script
python analyze_reviews.py don-julio
python build_dashboard.py don-julio
```

### Environment variables (`.env`)

The `.env` file **is not versioned** (it is in `.gitignore`).

| Variable | Required | Purpose |
|---|---|---|
| `OUTSCRAPER_API_KEY` | Yes | Download the reviews |
| `ANTHROPIC_API_KEY` | Yes | Analyze them with Claude |
| `APP_PASSWORD` | Web app only, recommended | Access password. Without it, access is open |
| `REVIEW_CAP` | No (default: 100) | Maximum reviews per analysis in the web app |
| `MAX_TRIES` | No (default: 3) | Analyses per session in the demo |
| `GLOBAL_CAP` | No (default: 200) | Total analyses in the demo, until the app restarts |

## Repository guide

This README is available in English and Spanish. The code comments, the prompts, the app and the dashboard are in Spanish.

| Path | Contents |
|---|---|
| [`collect_reviews.py`](collect_reviews.py) | Step 1: downloads and normalizes the reviews |
| [`analyze_reviews.py`](analyze_reviews.py) | Step 2: topics, sentiment, translation and summaries |
| [`build_dashboard.py`](build_dashboard.py) | Step 3: generates the HTML dashboard |
| [`pdf_report.py`](pdf_report.py) | Generates the PDF report |
| [`pipeline.py`](pipeline.py) | The three steps as functions, used by the web app |
| [`app.py`](app.py) | Streamlit web app |
| [`data/don-julio_analysis.json`](data/don-julio_analysis.json) | Results of the example analysis |

**About the data:** the raw downloaded files (`data/don-julio_reviews.json`, `data/raw/`) are not included in the repo. The example analysis and dashboard do include the text and username of the public reviews that were analyzed.

## Status

Proof of concept working end to end. Next steps: scale to all the reviews and add multi-client login, so that each business can access its own dashboard.
