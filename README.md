# AI-Powered Offline Agriculture Advisory Assistant

## Project Overview
This project builds a small, offline AI assistant that understands farmer questions in Indian languages and provides reliable, source-grounded answers. It uses a fine-tuned Qwen2.5-0.5B model with LoRA and a local FAISS vector database.

## Features
- **Multilingual Understanding:** Processes queries in Bengali, Hindi, and English.
- **Structured JSON Extraction:** Extracts `crop`, `category`, and `entity` from queries.
- **Source-Grounded Answers:** Uses FAISS retrieval to answer only from trusted agricultural documents.
- **Abstention Mechanism:** Says "I don't know" if the answer is not in the context.

## Demo Video
[Click here to watch the demo video](https://go.screenpal.com/watch/cOlhb5naoIh)

## Project Structure
```
├── data/
│   ├── final_dataset/
│   │   ├── train.csv
│   │   ├── validation.csv
│   │   └── test_100.csv
├── notebooks/
│   ├── 01_Data_Collection.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   └── 03_Model_Training.ipynb
├── evaluation_results_final.csv
├── MODEL_CARD.md
└── README.md
```

## Setup & Installation
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the training notebook to fine-tune the model.
4. Run the inference notebook to test the assistant.

## Results
- **JSON Extraction Accuracy:** [Insert %]
- **Abstention Rate:** [Insert %]
- **Inference Speed:** [Insert seconds/query]

## Limitations
- The model is optimized for offline, low-resource environments.
- It relies heavily on the quality of the local knowledge base.
