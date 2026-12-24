# Instagram Lead Generator (n8n)

An n8n workflow that collects public Instagram search results and saves them to Google Sheets.

![Workflow](workflow.png.png)

## How it works
1. **Form**: enter a keyword and a location
2. **HTTP Request**: Apify Google Search Scraper runs the search
3. **Code (JavaScript)**: cleans results and keeps one lead per account
4. **Google Sheets**: saves the leads

## Setup
1. Import `Instagram_Lead_Generator.json` into n8n.
2. Add a **Bearer Auth** credential with your Apify API token.
3. Connect your Google Sheets account.
4. Create a sheet with these headers:
   `username, title, description, type, likes, posted, url`
5. Select that sheet in the Google Sheets node, then run the form.

## Next step
Add AI to separate hiring posts from service providers.
