# FastApply

Smart job search application. Upload your CV as a PDF, and FastApply analyzes your profile, searches for matching job offers, and ranks them by relevance with detailed compatibility analysis.

## Features

- **CV Analysis**: automatic extraction of skills, experience, education from a PDF
- **Job Search**: queries the Adzuna API which aggregates 1000+ sources (Indeed, LinkedIn, France Travail, Glassdoor...)
- **Intelligent Matching**: 0-100 scoring for each offer, identifying strengths and gaps
- **Contract Filtering**: filter by CDI, CDD, Stage, Alternance, Freelance (with smart exclusion of irrelevant offers)
- **Flexible Location**: search by city or "All of France" for mobile candidates
- **Web Interface**: form accessible from any browser, results displayed as styled HTML

## Tech Stack

| Component | Role | Cost |
|-----------|------|------|
| **n8n** | Workflow orchestration (form, logic, API calls) | Free (self-hosted) or cloud |
| **Groq API** | LLM (Llama 3.3 70B) for CV parsing and matching | Free (free tier) |
| **Adzuna API** | Job search across France | Free (free tier, 250 req/month) |

**Total cost: EUR 0**

## Architecture

```
[Web Form]
       |
[PDF Extraction] --> [Groq: Structure CV into JSON]
       |
[Adzuna API: Search job offers]
       |
[Filter & Normalize offers]
       |
[Groq: Scoring & Matching CV/Offers]
       |
[HTML results page with ranked offers]
```

The workflow is made of **10 n8n nodes** connected linearly:

1. **Formulaire FastApply** - Form Trigger: collects CV + preferences
2. **Extraire texte du PDF** - ExtractFromFile: PDF to text conversion
3. **Groq - Parser CV** - HTTP Request to Groq: JSON structuring of the profile
4. **Adzuna - Recherche** - HTTP Request to Adzuna: job search
5. **Normaliser offres** - Code: filtering by contract type + formatting
6. **Des resultats ?** - IF: checks if there are results
7. **Groq - Matching** - HTTP Request to Groq: scoring and ranking
8. **Fusionner Rankings** - Code: enriching offers with scores, sorting by relevance
9. **Construire HTML Resultats** - Code: builds the results page
10. **Afficher Resultats** - Form: displays the final page to the browser

## Quick Start

See the full [setup guide](docs/setup-guide.md).

1. Get a Groq API key at [console.groq.com](https://console.groq.com)
2. Get Adzuna credentials at [developer.adzuna.com](https://developer.adzuna.com)
3. Import `workflows/fastapply-main.json` into n8n
4. Configure the API keys in the HTTP Request nodes
5. Activate the workflow and open the form URL

## Usage

1. Open the form URL (Production URL from the "Formulaire FastApply" node)
2. Upload your CV as PDF
3. Select job title, location, and contract type
4. Submit and wait 15-30 seconds
5. View results: top 5 ranked offers with strengths/gaps analysis

## Project Structure

```
FastApply/
├── workflows/
│   └── fastapply-main.json   # Exportable n8n workflow
├── docs/
│   └── setup-guide.md        # Detailed installation guide
├── README.md
└── .gitignore
```

## Known Limitations

- Adzuna free tier: 250 requests/month (1 search = 1 request)
- Groq free tier: 12,000 tokens/minute (2 calls per search). Retry with 15s delay is built-in
- PDF extraction doesn't work on scanned CVs (images). Use a text-based PDF
- Results depend on the availability of offers on Adzuna for France

## License

Personal project - Oussama Cherif
