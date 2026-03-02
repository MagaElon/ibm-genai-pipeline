# 🏆 Enterprise Generative AI Pipeline (IBM Hackathon)

An automated inference pipeline architected during an IBM Watsonx Hackathon to accelerate bulk enterprise data processing. 

**Awards:** 🥇 Gold Medal (Overall Architecture) | 🥉 Bronze Medal (Innovation Category)

## 🏗️ Architecture & Impact
Enterprise data teams often struggle with unstructured text (tickets, contracts, audits). This project replaces manual review with an automated LLM pipeline.
* **Engineered custom prompt templates** to force deterministic JSON outputs from the LLM.
* **Achieved 90%+ extraction accuracy** by fine-tuning decoding methods and temperature settings.
* **Accelerated workflows** by batch-processing records rather than relying on one-off manual queries.

## 🛠️ Technology Stack
* **AI Engine:** IBM watsonx.ai (`ibm-watsonx-ai` SDK)
* **LLM:** Llama-3 70B (via IBM Cloud)
* **Data Processing:** Python, Pandas

## 🚦 Portfolio Demonstration
To run the pipeline architecture locally (defaults to offline/mock mode if IBM Cloud keys are not provided):
```bash
pip install -r requirements.txt
python enterprise_pipeline.py