# US Airbnb Travel Agent

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-257de0) ![Llama 3.3](https://img.shields.io/badge/Llama%203.3-6a4ce2) ![MIT License](https://img.shields.io/badge/MIT%20License-green)

Ask for a place to stay in plain English, and get answers from **real Airbnb listings**, with a source for each one. It covers 15,000 listings in 5 US cities.

### [▶ Open the live demo](https://deepak420-grandmaster-airbnb-agentic-rag-app-s4hmxa.streamlit.app/)

*You need a free key from [console.groq.com](https://console.groq.com). If the app is asleep, click the button to wake it. It takes a few minutes to start.*

<img width="1836" alt="The travel agent answering a question" src="https://github.com/user-attachments/assets/008b976c-9a98-4bea-9bdc-de156eaf26ce" />

**Jump to:** [How it works](#how-it-works) · [Results](#results) · [The data](#the-data) · [Run it](#run-it)

## Try asking

- *"cheap private room in New Orleans under $80"*
- *"entire home in Chicago for under $150"*
- *"quiet place in San Francisco"*

## How it works

```mermaid
flowchart LR
    A[Your question] --> B[AI finds the limits:<br/>price, city, room]
    B --> C[Search only<br/>matching listings]
    C --> D[Answer, with<br/>sources]
```

**Why not a normal search?** A search by meaning alone ignores hard limits. Ask for "under $80" and it can happily return a $200 room that *sounds* similar. Here, the AI first turns your question into filters, and only then searches.

## Results

**Faithfulness** checks that every detail in an answer comes from the listings.

![Faithfulness before and after](images/faithfulness.png)

The first version liked to add nice words that were not in the data, such as "great location" and "highly recommended". I told it to state only what the listing says, and the score went from **0.60 to 0.92**.

It is not perfect. At 0.92, a small part of an answer can still go beyond the listing, so check the source before you book.

<details>
<summary><b>How was it measured?</b></summary>

<br>

A second AI model read each answer next to the listings it used, and judged whether each detail was supported.

</details>

## The data

![Median price by city](images/prices-by-city.png)

<details>
<summary><b>From 232,000 listings to 15,000</b></summary>

<br>

1. Started with 232,000 US listings
2. Kept 5 cities: New York, Los Angeles, San Francisco, Chicago and New Orleans
3. Removed bad rows, such as rooms at $0 a night or with a 300-night minimum. That left 94,000
4. Took 3,000 from each city, so no city dominates

The listings are from early 2023, so prices and availability have changed.

</details>

## Run it

```bash
git clone https://github.com/Deepak420-GrandMaster/Airbnb-agentic-rag.git
cd Airbnb-agentic-rag
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

| Part | Tool |
|---|---|
| AI model | Llama 3.3 70B, through Groq |
| Search by meaning | `all-MiniLM-L6-v2` |
| Database | ChromaDB |
| App | Streamlit |

## Ideas for later

- Search inside guest reviews
- Remember earlier questions in the chat
- Re-rank the results for better matches

## License

MIT. See [LICENSE](LICENSE). The listing data belongs to its original source.

---

<p align="center">
  👨‍💻 <b>Created by Deepak Prajapati</b><br>
  <a href="https://deepak420-grandmaster.github.io/Deepak_Prajapati_portfolio.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/deepak-prajapati-695963204">LinkedIn</a> · <a href="https://github.com/Deepak420-GrandMaster">GitHub</a>
</p>
