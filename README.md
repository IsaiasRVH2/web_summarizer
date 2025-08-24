# Web Summarizer

This project provides a workflow to extract and summarize the main content of any website using Selenium for dynamic extraction and OpenAI for generating concise summaries in Mexican Spanish.

## Features
- Extracts relevant text from web pages using Selenium and BeautifulSoup
- Generates automatic summaries using OpenAI's language models
- Presents results in markdown format

## Requirements
- Python 3.8+
- Google Chrome browser installed
- See `requirements.txt` for required Python packages
- An OpenAI API key (project key, starting with `sk-proj-`)
- Internet connection

## Setup
1. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Add your OpenAI API key to a `.env` file as `OPENAI_API_KEY`.
3. Run the notebook `day1-selenium-web-summary-es-mx.ipynb` and follow the instructions.

## Usage
- Change the target website URL in the notebook to analyze different sites.
- The summary will be displayed in markdown format below the code cell.

## Notes
- Some websites may block automated access. The notebook includes options to simulate a real user and avoid bot detection, but results may vary depending on the site's protections.

---
