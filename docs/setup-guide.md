# Setup Guide

## Prerequisites

- A running n8n instance (cloud or self-hosted)
- A web browser

## Step 1: Create a Groq Account

Groq provides free access to the Llama 3.3 70B model via an OpenAI-compatible API.

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with Google or GitHub
3. In the dashboard: **API Keys > Create API Key**
4. Copy the key (format: `gsk_...`)

### Groq Free Tier Limits

| Metric | Limit |
|--------|-------|
| Tokens per minute | 12,000 |
| Requests per minute | ~30 |
| Requests per day | ~14,400 |

FastApply uses 2 Groq calls per search (CV parsing + matching). The workflow has built-in retry with 15s delay for rate limits.

## Step 2: Create an Adzuna Account

Adzuna is a job search aggregator that covers Indeed, LinkedIn, France Travail, Glassdoor, and 1000+ other sources.

1. Go to [developer.adzuna.com](https://developer.adzuna.com)
2. Create an account
3. An **Application ID** and **Application Key** are generated automatically
4. Copy both from the dashboard

### Adzuna Free Tier Limits

| Metric | Limit |
|--------|-------|
| Requests per month | 250 |
| Results per request | 50 max |

FastApply uses 1 Adzuna call per search (25 results).

## Step 3: Import the Workflow into n8n

1. Open n8n
2. Create a new empty workflow
3. In the editor, open the menu (`...` icon top-right or `Ctrl+O`)
4. Click **Import from File**
5. Select `workflows/fastapply-main.json`
6. The workflow with its 10 nodes will appear

## Step 4: Configure API Keys

API keys are embedded directly in the HTTP Request nodes.
To modify them (new key, new account):

### Groq Key

Edit the `Authorization` header in these 2 nodes:
- **Groq - Parser CV**
- **Groq - Matching**

Value: `Bearer YOUR_GROQ_KEY`

### Adzuna Credentials

Edit the URL in the **Adzuna - Recherche** node:
- Replace `app_id=YOUR_APP_ID`
- Replace `app_key=YOUR_APP_KEY`

## Step 5: Activate and Test

1. Toggle the workflow active (top-right switch)
2. Click on the **"Formulaire FastApply"** node
3. Copy the **Production URL**
4. Open that URL in a browser
5. Test with a PDF CV

### Dev Mode Testing

To test without activating the workflow:
1. Click **"Test workflow"** in the header
2. Open the **Test URL** (different from Production URL)
3. Submit the form
4. Watch the execution node-by-node in the editor

## Troubleshooting

| Symptom | Probable Cause | Solution |
|---------|---------------|----------|
| Error "no binary field" | Wrong binary field name | Verify that ExtractFromFile node has `binaryPropertyName` = `Votre_CV__PDF_` |
| Groq returns 429 | Rate limit reached | Built-in retry handles this (15s delay, 3 attempts). If persistent, wait 1 minute |
| Adzuna returns 401 | Invalid credentials | Check app_id and app_key in the URL |
| 0 results from Adzuna | Job title too specific or city not covered | Use a more general title or "Toute la France" |
| Empty PDF extraction | PDF is a scan (image, not text) | Re-export the CV from Word/Google Docs as a text-based PDF |
| JSON parse error in "Fusionner Rankings" | LLM returned malformed JSON | Retry the search (random, rare) |
| "Workflow has issues" error | Node version mismatch | Ensure Form nodes are typeVersion 2.3, not 1 |
