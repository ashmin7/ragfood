# RAG-Food — Enhanced Version (Ashmin Aryal)

This fork enhances the original **RAG-Food** system by adding 15 diverse food items, extensive metadata, and a structured testing process. It also documents setup, models, and a professional Git workflow.

## What I Added
- **15 new food items** (5 Nepali/cultural, 5 healthy focus, 5 international) with:
  - 50+ word descriptions, ingredients, preparation, nutrition, cultural notes, dietary tags
- **Query test suite** (`queries.txt`) to validate retrieval quality
- **Documentation**: Setup steps, model pulls, tips for screenshots, and a personal learning reflection

## Quick Start

### 1) Prerequisites
- Python 3.10+
- [Ollama](https://ollama.com/)
- Git
- VS Code Insiders (recommended for agent features)

### 2) Clone Your Fork
```bash
git clone https://github.com/<your-username>/ragfood.git
cd ragfood
```

### 3) Models (Ollama)
```bash
ollama pull mxbai-embed-large
ollama pull llama3.2
```

### 4) Python Deps
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install chromadb requests
```

### 5) Run the App
```bash
python rag_run.py
```

> If the repository expects a different entry file, check its README. Keep a terminal screenshot of successful startup and some Q&A.

## Data
Replace or merge your repo’s `food_data.json` with the one in this folder. Ensure the schema matches your code. Fields used here:
```json
{
  "name": "...",
  "category": "...",
  "origin": "...",
  "description": "...",
  "ingredients": ["..."],
  "preparation": "...",
  "nutrition": "...",
  "cultural": "...",
  "dietary": ["vegan","gluten-free"]
}
```

## Testing
Use `queries.txt` for coverage:
- Specific dishes, nutrition, cultural, dietary restrictions, cooking methods
- Log answers and correctness (precision/recall feel), latency, and any failure cases

## Screenshots
Create a `screenshots/` folder with:
- App start in terminal
- At least 10 successful query/answer pairs
- Example of a dietary filter response
- Example of a cultural cuisine explanation

## GitHub Workflow (Summary)
- Fork → Clone → Create a branch → Modify → Commit with messages → Push → PR (optional)
- Keep your repo **public** for review

See **GIT_WORKFLOW.md** for exact commands.

## Sample Queries
See `queries.txt` in this folder.

## Reflection
See `reflection.md` (200+ words). Include what you learned about embeddings, vector search, chunking, and data quality.

---

© 2025 Ashmin Aryal
