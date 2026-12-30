# Wikipedia Search Engine Based on Query Expansion Using SLM

- [Related work and search-engine design](review-of-related-work-and-search-engine-design.pdf)
- [Presentation](wikipedia-search-engine-based-on-query-expansion-using-slm-project-presentation.pdf)
- [Implementation](code/)

## Overview

The aim of this group project was to develop a Wikipedia search engine using BM25 for document ranking and Qwen2.5-3B-Instruct for query expansion.

The search engine makes use of an inverted index to retrieve and rank relevant articles. The full experiment used a corpus of up to 640,000 Wikipedia documents.

- **bm25_prepare_data.py:** Preprocesses the dataset and generates the data required to calculate BM25.
- **augment.py:** Loads Qwen2.5-3B-Instruct and generates alternative queries based on the user query.
- **app3_sep.py:** Loads the precomputed data, builds the inverted index, performs the search and serves the Flask application.
- **templates/:** Contains the web interface used to pass a query to the search engine and display results.

See [Run the demo](#run-the-demo) to try the bundled Wikipedia sample or [Run the full experiment](#run-the-full-experiment) for the full index and preparation steps.

## Run the demo

The repository includes a ten-article Wikipedia sample in `code/precomputed_data/`. The sample uses the average document length and inverse document frequencies from the full experiment. Keep the three index files together. The app can search the sample as soon as its dependencies and model are available.

From the repository root, run these commands.

~~~bash
cd code
python -m pip install -r requirements.txt
python app3_sep.py
~~~

Open `http://localhost:5000` and try searching for **Hull**. The first run downloads Qwen2.5-3B-Instruct (about 6.2 GB of model weights) and the NLTK resources if they are missing from the local cache. The index files supplied here let you skip the Wikipedia corpus download and preprocessing.

## Run the full experiment

The demo searches ten articles using the supplied BM25 statistics. The project experiment used up to 640,000 articles. If you already have the full precomputed index from the group project, replace all three demo index files in a separate local copy.

To rebuild the full index instead, move the demo's `precomputed_data/` folder out of `code/` first. The preparation script reuses the existing data when it finds `precomputed_data/docs.pkl`. Run these commands from `code/`.

~~~bash
python -m nltk.downloader punkt_tab
python bm25_prepare_data.py
~~~

The preparation script loads the full English November 2023 Wikipedia split, shuffles it with seed 42 and selects up to 640,000 articles.

## Wikipedia sample attribution

The demo includes processed English Wikipedia article text and derived search statistics. The dataset prepares the article text from Wikipedia dumps, and the project packages it with tokens and term counts for BM25. The article text comes from Wikipedia contributors. The [Wikipedia dataset card](https://huggingface.co/datasets/wikimedia/wikipedia) lists [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) and the GNU Free Documentation License.

<details>
<summary>Source articles</summary>

- [Cacama longirostris](https://en.wikipedia.org/wiki/Cacama%20longirostris)
- [Cacia fruhstorferi](https://en.wikipedia.org/wiki/Cacia%20fruhstorferi)
- [Charles Letts](https://en.wikipedia.org/wiki/Charles%20Letts)
- [Franklin metro station](https://en.wikipedia.org/wiki/Franklin%20metro%20station)
- [Grov, Troms](https://en.wikipedia.org/wiki/Grov%2C%20Troms)
- [HM Prison Hull](https://en.wikipedia.org/wiki/HM%20Prison%20Hull)
- [Lord Algernon Gordon-Lennox](https://en.wikipedia.org/wiki/Lord%20Algernon%20Gordon-Lennox)
- [Nur Mohammad Kandi](https://en.wikipedia.org/wiki/Nur%20Mohammad%20Kandi)
- [Ridgetop, Tennessee](https://en.wikipedia.org/wiki/Ridgetop%2C%20Tennessee)
- [Tori Freestone](https://en.wikipedia.org/wiki/Tori%20Freestone)

</details>

## Folder structure

~~~text
Information-Retrieval-Wikipedia-Search-Engine/
├── README.md
├── .gitignore
├── review-of-related-work-and-search-engine-design.pdf
├── wikipedia-search-engine-based-on-query-expansion-using-slm-project-presentation.pdf
└── code/
    ├── .gitignore
    ├── app3_sep.py
    ├── augment.py
    ├── bm25_prepare_data.py
    ├── precomputed_data/
    │   ├── avgdl.pkl
    │   ├── docs.pkl
    │   └── idf_values.pkl
    ├── requirements.txt
    └── templates/
        ├── index.html
        └── results.html
~~~
