# Swiggy Care Copilot

**A single Python repository for the six-part Swiggy Care Copilot assignment.** The data are synthetic and generated locally; they are not Swiggy production data and contain no real customer information.

## Project overview

The system prepares order and ticket data, explores refund patterns, segments customers, trains refund-risk models, classifies support tickets, retrieves policy sections, runs a tool-using agent with conversation memory, and exposes local FastAPI endpoints.

## Assignment coverage

| Part | Main implementation | Written report |
|---|---|---|
| A — Data preparation and exploration | `src/generate_data.py`, `src/data.py`, `src/features.py` | `docs/data_audit.md`, `docs/eda_findings.md` |
| B — Refund-risk modelling | `src/segments.py`, `src/train.py`, `src/predict.py` | `docs/modelling_report.md`, `models/model_registry.md` |
| C — Ticket classification | `src/text.py`, `src/evaluate_text.py` | `docs/text_report.md` |
| D — Policy RAG | `src/rag.py`, `src/evaluate_rag.py`, `src/llm.py` | `docs/rag_report.md` |
| E — Agent, tools and memory | `src/agent.py`, `src/tools.py`, `src/memory.py` | `docs/agent_report.md` |
| F — Local API | `app.py` | `docs/api_log.md` |

## Repository structure

```text
README.md
requirements.txt
app.py
data/
  raw/                 # generated source data; do not edit manually
  processed/           # cleaned data, features, evaluation results and policy vectors
src/                   # reusable pipeline, modelling, RAG and agent code
models/                # serialized models and model registry
prompts/               # static agent system prompt
docs/                  # Markdown reports for Parts A–F
```

## Setup

Python 3.10+ is recommended. Create a virtual environment and install pinned dependencies:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Rebuild the project

Run commands from the repository root:

```bash
python src/generate_data.py
python -m src.run_pipeline
python -m src.evaluate_text
python -m src.evaluate_rag
python -m src.extended_model_analysis
python -m src.finalize_model_report
```

`src/generate_data.py` is the supplied deterministic generator. The three files under `data/raw/` are generated source inputs; do not edit them by hand. All cleaning and derived data are written under `data/processed/`.

## Run the local API

```bash
uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

Open `http://127.0.0.1:8000/docs` for the local interactive API documentation. Endpoints include `/health`, `/predict-risk`, `/triage`, and `/ask`.

## Important reproducibility and compliance notes

- The refund-risk model uses a stratified 80/20 split (`random_state=42`), 5-fold stratified cross-validation, model tuning, a cost-based threshold comparison, model versioning, and a local prediction API.
- Ticket TF-IDF logistic regression is the selected routing classifier. The repository also trains a 100-epoch PyTorch MLP and saves `models/ticket_mlp_v1.pt`.
- **Embedding limitation:** the build runtime did not have `sentence-transformers` or the `all-MiniLM-L6-v2` weights available. The MLP and RAG evaluation therefore use a deterministic 384-dimensional hashing fallback. This fallback is explicitly identified in the reports and is not claimed to be MiniLM. To meet the assignment's exact named-model requirement, install/cache `all-MiniLM-L6-v2`, rerun the MLP and RAG evaluation, and replace the fallback artefacts.
- The retrieval report records the measured hit@1/hit@3 scores; it does not claim perfect retrieval. The mock LLM is deterministic and answers from supplied context only.
- The threshold cost comparison is performed on the test set because the assignment explicitly requests it; this is acknowledged as a limitation rather than presented as an unbiased validation estimate.
- Model results are from synthetic data and are educational demonstrations, not production recommendations. Human review is required for high-risk customer decisions.

## Key outputs

- `data/processed/model_results.json` — refund model and threshold results.
- `data/processed/text_mlp_results.json` — MLP loss and evaluation.
- `data/processed/rag_evaluation.json` — 12-question retrieval evaluation.
- `data/processed/model_extended_results.json` — regularization, feature importance and fairness metrics.
- `models/model_v1.pkl`, `models/model_v2.pkl` — refund-risk model versions.
- `models/ticket_tfidf_v1.pkl`, `models/ticket_mlp_v1.pt` — ticket classifiers.
- `data/processed/policy_store.json` — persisted policy chunks and vectors.

See the `docs/` directory for the complete written reports and limitations for each Part.
