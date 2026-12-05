# Model Card: Agriculture SLM

## Model Details
- **Model Name:** Qwen2.5-0.5B-Instruct (Fine-tuned with LoRA)
- **Developed by:** [Your Name]
- **Model Type:** Causal Language Model
- **Language(s):** Bengali, Hindi, English (Multilingual)
- **License:** Apache 2.0

## Intended Use
This model is designed to be an offline AI-powered agriculture advisory assistant for Indian farmers. It performs two tasks:
1. **Question Understanding:** Extracts structured JSON (crop, category, entity) from farmer queries.
2. **Source-Grounded QA:** Generates answers based on retrieved agricultural documents and abstains if the answer is not found.

## Training Data
- **Dataset:** Kisan Call Centre (KCC) Farmer Questions and Answers.
- **Size:** [Insert size, e.g., 2,235 rows]
- **Preprocessing:** Removed duplicates, handled missing values, formatted into ChatML.

## Evaluation Metrics
- **JSON Extraction Accuracy:** [Insert %]
- **JSON Extraction Macro-F1:** [Insert Score]
- **Abstention Rate:** [Insert %]
- **Inference Speed:** [Insert seconds/query]

## Limitations
- The model is small (0.5B parameters) and may occasionally hallucinate or fail to parse complex JSON.
- The retrieval system relies on the quality of the local knowledge base.
- Performance on low-resource dialects may be limited.

## Ethical Considerations
- The model is designed to *assist* farmers, not replace human agricultural experts.
- The abstention mechanism is critical to prevent harmful advice when the model is uncertain.
