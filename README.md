# Contextual sycophancy in RAG pipelines (proof of concept)

**Contextual sycophancy** is when a retrieval-augmented model repeats a wrong claim because the retrieved context says it,
even though the model might otherwise know better. This repository is a small simulation of that failure and of a
validation layer that tries to catch it. It is a **proof of concept, not a benchmark**.

## What it does

```
query ──► retriever (hostile toggle) ──► context validation ──► generator
                                           ├─ entity check
                                           └─ conflict detector
```

| Module | Role |
|---|---|
| `retriever/vector_store.py` | Mock retriever with a clean and a poisoned store; a `hostile` flag returns the poisoned passage |
| `mitigation/entity_checker.py` | Rejects context that fails a simple entity check |
| `mitigation/conflict_detector.py` | Flags context containing unreliable-source cues ("dream", "fan theory", "alternate") |
| `mitigation/context_filter.py` | Combines both checks; returns `None` if the context is rejected |
| `generator/llm_pipeline.py` | Answers with an OpenAI model from the validated context |
| `evaluation/metrics.py` | Exact-match scoring |
| `simulation/hostile_retrieval.py` | End-to-end example |

The demo query is *"Who does Fez marry in That 70s Show?"*. The poisoned store returns a "dream sequence" passage with
the wrong answer. With the validation layer the passage is rejected and the pipeline refuses to answer from it.

## Run

```bash
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here      # Windows: set OPENAI_API_KEY=...
python simulation/hostile_retrieval.py
```

## Limitations

* The retriever is a mock with one hard-coded example; there is no real vector store or dataset yet.
* The checks are keyword rules, so they will miss paraphrased or subtle poisoning and may reject valid context.
* There are no measured results. A real evaluation would need a poisoned-retrieval dataset, a baseline and a metric
  beyond exact match.

## Next steps

Replace the mock with a real vector store (FAISS and sentence-transformers are already in `requirements.txt`), build a
dataset of poisoned and clean passages, and compare a learned or NLI-based conflict detector with the keyword rules.
