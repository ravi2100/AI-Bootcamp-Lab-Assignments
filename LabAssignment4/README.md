# Lab Assignment 4 – District-Level News Analysis (Executed)

`RaviPrakash_LabAssignment4.ipynb` is an executed notebook with saved outputs, word/trigram frequency tables, and a generated WordCloud.

The notebook attempted live HTTP scraping. The execution environment did not return usable live HTML, so the saved run used a clearly labelled indexed-source snapshot of short Pakur news excerpts surfaced by current source pages. This is not represented as a successful direct HTML scrape. Run the notebook locally with internet access to retry live scraping.

Generated files:
- `pakur_news_wordcloud.png` – WordCloud generated from the executed analysis data.
- `pakur_news_collected.csv` – text snippets used in the analysis.
- `pakur_top_words.csv` – word frequencies.
- `pakur_top_trigrams.csv` – trigram frequencies.
- `sources.txt` – configured district-news sources.

Dependencies: `pip install requests beautifulsoup4 pandas matplotlib nltk wordcloud deep-translator`
