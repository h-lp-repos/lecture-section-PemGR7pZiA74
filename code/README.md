# Hybrid Search Pipeline Scripts

This folder contains Python scripts to simulate a retrieval-augmented generation (RAG) pipeline with hybrid search using FAISS and metadata filtering.

## Prerequisites

- Python 3.7+
- FAISS (CPU)
- NumPy

Install dependencies:

```bash
pip install -r requirements.txt
```

## Scripts

1. **generate_data.py**: Generates synthetic embeddings and metadata.

   ```bash
   python generate_data.py
   ```

   Output: `sample_embeddings.jsonl`.

2. **ingestion_faiss.py**: Builds FAISS indexes (Exact and HNSW) and a metadata map.

   ```bash
   python ingestion_faiss.py
   ```

   Outputs: `flat_index.faiss`, `hnsw_index.faiss`, and `metadata_map.json`.

3. **hybrid_search.py**: Executes a hybrid search (vector search + metadata filtering).

   ```bash
   python hybrid_search.py --query "cloud migration" --filter doc_type=whitepaper --index hnsw --num_candidates 50 --top_k 5
   ```

## Notes

- `hybrid_search.py` uses a dummy query embedding function. Replace it with your actual embedding logic as needed.
