# Text Summarization Model Selection using TOPSIS

This project applies the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)**
method to identify the **best pre-trained transformer model for text summarization**.

Multiple transformer-based summarization models are evaluated using both **quality metrics**
and **computational efficiency metrics**, and TOPSIS is used as a multi-criteria
decision-making technique to rank the models objectively.

---

## Dataset

- **CNN/DailyMail Dataset**
- Source: https://huggingface.co/datasets/abisee/cnn_dailymail
- Version: 3.0.0

A subset of the dataset was used for evaluation to ensure feasibility on a CPU-based system.

- File used: `data/cnn_dailymail_sample.csv`
- Number of test samples: **30**

Each article is paired with a human-written reference summary.

---

## Models Evaluated

The following pre-trained transformer models were evaluated:

1. **BART** – `facebook/bart-large-cnn`  
2. **T5** – `t5-large`  
3. **PEGASUS** – `google/pegasus-cnn_dailymail`  
4. **DistilBART** – `sshleifer/distilbart-cnn-12-6`  
5. **LED** – `allenai/led-base-16384`  

All models were used directly without fine-tuning.

---

## Evaluation Metrics

Each model was evaluated using the following criteria:

- **ROUGE-1** (benefit criterion)
- **ROUGE-L** (benefit criterion)
- **Inference Time (seconds)** (cost criterion)
- **Model Size (MB)** (cost criterion)

ROUGE scores measure the overlap between generated summaries and reference summaries.
Inference time and model size capture computational efficiency.

---

## Decision Matrix

The decision matrix generated from model evaluation is stored at:

results/decision_matrix.csv


Summary of the evaluated metrics:

| Model | ROUGE-1 | ROUGE-L | Inference Time (s) | Model Size (MB) |
|------|--------|--------|-------------------|---------------|
| BART | 0.441 | 0.300 | 6.92 | 1549.9 |
| T5 | 0.416 | 0.289 | 16.13 | 2814.0 |
| PEGASUS | 0.014 | 0.011 | 14.95 | 2928.2 |
| DistilBART | 0.436 | 0.306 | 3.83 | 1558.1 |
| LED | 0.333 | 0.217 | 8.09 | 1059.2 |

---

## TOPSIS Configuration

The following weights and impacts were used in the TOPSIS analysis:

| Criterion | Weight | Impact |
|---------|--------|--------|
| ROUGE-1 | 0.35 | + |
| ROUGE-L | 0.25 | + |
| Inference Time | 0.20 | - |
| Model Size | 0.20 | - |

Benefit criteria (+) are maximized, and cost criteria (-) are minimized.

---

## TOPSIS Results and Ranking

The final TOPSIS ranking is stored at:

results/topsis_ranking.csv


Final ranking based on TOPSIS scores:

| Rank | Model | TOPSIS Score |
|----|------|--------------|
| 1 | DistilBART | 0.922310 |
| 2 | BART | 0.881717 |
| 3 | LED | 0.734611 |
| 4 | T5 | 0.629742 |
| 5 | PEGASUS | 0.036074 |

---

## Visualizations

### TOPSIS Score Comparison
The bar chart below shows the overall TOPSIS scores for each model:

![TOPSIS Scores](results/topsis_scores_bar.png)

---

### Accuracy vs Efficiency Trade-off
The scatter plot below illustrates the trade-off between ROUGE-1 score and inference time:

![Metrics Comparison](results/metrics_comparison.png)

---

## Conclusion

Using the TOPSIS multi-criteria decision-making approach, **DistilBART** was identified as the
best pre-trained model for text summarization. While BART achieved marginally higher ROUGE
scores, DistilBART delivered comparable summarization quality with significantly lower inference
time. Models such as T5 and PEGASUS were penalized due to their large model size and higher
latency. Therefore, DistilBART provides the most balanced trade-off between performance and
computational efficiency.

---

## Project Structure

Text-Summarization-TOPSIS/
├── data/
│ └── cnn_dailymail_sample.csv
├── notebooks/
│ ├── 01_dataset_loading.ipynb
│ ├── 02_model_evaluation.ipynb
│ └── 03_topsis_analysis.ipynb
├── results/
│ ├── decision_matrix.csv
│ ├── topsis_ranking.csv
│ ├── topsis_scores_bar.png
│ └── metrics_comparison.png
├── src/
│ ├── init.py
│ └── topsis.py
└── README.md


---

## How to Run

1. Create and activate a virtual environment
2. Install required dependencies
3. Run notebooks in order:

01_dataset_loading.ipynb
02_model_evaluation.ipynb
03_topsis_analysis.ipynb


---

## References

- Hugging Face Transformers: https://huggingface.co/transformers/
- CNN/DailyMail Dataset: https://huggingface.co/datasets/abisee/cnn_dailymail
- TOPSIS Method: Hwang, C. L., & Yoon, K. (1981). *Multiple Attribute Decision Making*
