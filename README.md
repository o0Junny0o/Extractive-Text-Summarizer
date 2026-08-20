# Extractive-Text-Summarizer
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/o0Junny0o/Frequencia-Sumarizacao/blob/main/Ipn_frequenciaSumariza%C3%A7%C3%A3o.ipynb)

This repository contains a Jupyter Notebook that demonstrates an extractive text summarization technique based on word frequency. The notebook processes Portuguese text, identifies the most important sentences, and generates a summary. It also includes examples of web scraping for content summarization and basic NLP tasks using spaCy.

## How It Works

The summarization process follows these main steps:

1.  **Text Preprocessing**: The original text is cleaned by converting it to lowercase, tokenizing it into individual words, and removing common Portuguese stopwords and punctuation.

2.  **Word Frequency Analysis**: The frequency of each word in the cleaned text is calculated using `nltk.FreqDist`. These frequencies are then normalized by dividing each word's frequency by the frequency of the most common word.

3.  **Sentence Scoring**: The original text is split into sentences. Each sentence is assigned a score based on the sum of the normalized frequencies of the words it contains.

4.  **Summarization**: The sentences with the highest scores are selected using `heapq.nlargest`. These top sentences are then combined to form the final summary.

5.  **Visualization**: The summary is presented by highlighting the selected sentences within the context of the original article, using HTML for rendering in the notebook.

## Features

-   **Frequency-Based Summarization**: Implements a classic algorithm for extractive summarization.
-   **Web Content Extraction**: Uses the `goose3` library to scrape the main text content from a given URL and then summarizes it.
-   **NLP Demonstrations with spaCy**: Includes a section showcasing fundamental Natural Language Processing tasks with `spacy`, such as:
    -   Part-of-Speech (POS) tagging
    -   Lemmatization
    -   Dependency parsing and entity relationship extraction.

## Key Libraries
*   **NLTK**: Used for text tokenization, stopword removal, and frequency distribution.
*   **Goose3**: Used for extracting article content from web pages.
*   **spaCy**: Used for advanced NLP demonstrations like POS tagging and dependency analysis.
*   **IPython.core.display**: Used for rendering HTML to visualize the summary.

## 🇧🇷 Portuguese Language Focus

This project was developed focusing on Portuguese text processing. This means that:
* **Stopwords:** NLTK is configured to filter out Portuguese stopwords (such as "a", "o", "de", "para").
* **spaCy Models:** The NLP demonstrations use models pre-trained in Portuguese (like `pt_core_news_sm` or `pt_core_news_lg`) to ensure accuracy in Part-of-Speech (POS) tagging and dependency parsing.
* **Tests and Examples:** All texts extracted via web scraping and hardcoded examples in the notebook were selected to test the algorithm's effectiveness specifically on Portuguese content.
