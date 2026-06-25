# FAQ Chatbot using NLP

A simple FAQ chatbot built with Python, spaCy, and Scikit-Learn. It utilizes natural language preprocessing and TF-IDF Cosine Similarity to map user queries to known internal FAQs.

## Project Structure
* `faqs.json`: Dataset containing standard questions and answers.
* `chatbot.py`: Contains the text preprocessing module and matching engine.
* `main.py`: Interactive CLI interface for the chat execution.

## Setup Instructions

1. Clone this repository.
2. Install the required dependencies:
   ```bash
   pip install spacy scikit-learn
   python -m spacy download en_core_web_sm