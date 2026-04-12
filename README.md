# AzRAGBench: A Comprehensive Evaluation Suite for Azerbaijani Retrieval-Augmented Generation

AzRAGBench is a comprehensive benchmarking framework for evaluating Retrieval-Augmented Generation (RAG) pipelines in Azerbaijani language. This repository provides systematic evaluation of embedding models, LLMs, and their combinations across retrieval quality, semantic similarity, LLM-based judgment, and abstention accuracy.

---

## Dataset Statistics
| Domain       | Source      | Count |
|--------------|-------------|-------|
| Law          | E-Qanun     | 1,500 |
| News         | Azertac     | 5,000 |
| Encyclopedia | AzWikipedia | 2,505 |

---

## Models Evaluated
1. **Embedding (Retrieval)**: Snowflake Arctic, Gemini Embedding 2, Qwen3-Embedding, BGE-M3
2. **LLM (Generation)**: DeepSeek-V3.2, Gemini 3 Flash, GPT-5.4, Kimi K2.5
3. **LLM as a Judge**: Claude Sonnet 4.6

---

## Metrics
### Retrieval Quality
* **MRR (Mean Reciprocal Rank)**: Rank accuracy of the first relevant document

* **recall@5**: Proportion of relevant documents retrieved in top-5

* **nDCG@5**: Normalized Discounted Cumulative Gain at position 5

### Generation Quality
* **Semantic Similarity**: Cosine similarity between generated and reference answers (embedding-based)

* **LLM as a Judge** : Prompt-based evaluation using Claude Sonnet 4.6 as an impartial judge (0-1 scale)

* **Abstention Accuracy**: Model's ability to decline answering when insufficient context exists

---
## Performance
### Retrieval
| Embedding Model    | MRR      | Recall@5 | nDCG@5   |
| ------------------ | -------- | -------- | -------- |
| Gemini Embedding 2 | **0.78** | **0.68** | **0.66** |
| BGE-M3             | 0.74     | 0.66     | 0.63     |
| Qwen3-Embedding    | 0.74     | 0.64     | 0.62     |
| Snowflake Arctic   | 0.73     | 0.65     | 0.61     |

### Generation
|Embedding Model   |LLM            |Semantic Similarity|LLM as a Judge|Abstention Accuracy|
|------------------|---------------|-------------------|--------------|-------------------|
|Snowflake Arctic  | DeepSeek-V3.2 | 0.73              | 0.77         | **0.78**          |
|Gemini Embedding 2| DeepSeek-V3.2 | 0.73              | 0.78         | 0.75              |
|Qwen3-Embedding   | DeepSeek-V3.2 | 0.73              | 0.77         | 0.74              |
|Qwen3-Embedding   | Gemini 3 Flash| 0.74              | 0.78         | 0.70              |
|BGE-M3            | DeepSeek-V3.2 | 0.73              | 0.75         | 0.73              |
|BGE-M3            | Gemini 3 Flash| 0.74              | 0.77         | 0.69              |
|Snowflake Arctic  | Gemini 3 Flash| 0.74              | 0.76         | 0.70              |
|Gemini Embedding 2| Gemini 3 Flash| **0.75**          | 0.78         | 0.67              |
|BGE-M3            | GPT-5.4       | **0.75**          | **0.79**     | 0.63              |
|Snowflake Arctic  | GPT-5.4       | 0.74              | 0.77         | 0.62              |
|Qwen3-Embedding   | GPT-5.4       | 0.74              | 0.76         | 0.61              |
|Gemini Embedding 2| GPT-5.4       | 0.74              | 0.78         | 0.58              |
|Snowflake Arctic  | Kimi K2.5     | 0.48              | 0.66         | 0.55              |
|Qwen3-Embedding   | Kimi K2.5     | 0.48              | 0.67         | 0.52              |
|BGE-M3            | Kimi K2.5     | 0.46              | 0.66         | 0.52              |
|Gemini Embedding 2| Kimi K2.5     | 0.46              | 0.66         | 0.47              |

---

## Usage
### Installation
Clone the repository and install the required dependencies:
```bash
git clone https://github.com/nijatjafarov/AzRAGBench.git
cd AzRAGBench
pip install -r requirements.txt
```

### Running the Pipeline
To execute a standard evaluation run:
```bash
python scripts/rag.py
```

## Research Insights
1. **Embedding Superiority:** *Gemini Embedding 2* significantly outperforms other models in retrieval metrics (MRR: 0.78), suggesting better handling of Azerbaijani morphological structures.
2. **Abstention Reliability:** *DeepSeek-V3.2* paired with *Snowflake Arctic* shows the highest robustness in abstention tasks (0.78), making it the preferred combination for minimizing hallucinations.
3. **Model Scaling:** While *GPT-5.4* scores high on judge-based metrics, its abstention accuracy is lower compared to specialized configurations, indicating a tendency toward over-confidence in low-resource contexts.