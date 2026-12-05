# ExEmSeek: Extract, Embed, Seek

A small Python pipeline that pulls text out of **PDF and EPUB** files, turns it into vectors, stores them in **Qdrant**, and lets you search the collection with a plain-language query.

I built it to learn the moving parts of a document-search system end to end: extraction, chunking, embeddings, and a vector database. At work I run a production version of this idea (OCR → embeddings → Qdrant → FastAPI) over a repository of theses; this repo is my from-scratch playground for the same pipeline.

> **Status: learning project, work in progress.** The pipeline runs end to end, but the embedding model is a placeholder (see [Limitations](#limitations-and-roadmap)), so search results are not meaningful yet.

## How it works

```
PDF / EPUB files
      │  PyMuPDF / ebooklib
      ▼
  raw text ──► split into sentences
                    │  tokenizer + embedding model
                    ▼
               vectors (one per sentence)
                    │  qdrant-client (cosine distance)
                    ▼
               Qdrant collection ◄── query vector ◄── your search query
                    │
                    ▼
               top matching sentences + scores
```

## Project structure

```
app/
  services/
    pdf_extraction.py     # PDF → text (PyMuPDF)
    epub_extraction.py    # EPUB → text (ebooklib)
    utils.py              # sentence splitting
    vector_db.py          # create collection, upsert points, search (Qdrant)
  ml_models/
    embedding_model.py    # tokenizer + Keras embedding model
  models/
    document.py           # SQLModel schema for document metadata (title, author, type, ...)
main.py                   # runs the full pipeline and an interactive search prompt
```

## Tech stack

Python 3 · PyMuPDF · ebooklib · TensorFlow/Keras · Qdrant (qdrant-client) · SQLModel

## Run it locally

```bash
# 1. Start Qdrant
docker run -p 6333:6333 qdrant/qdrant

# 2. Install dependencies
python3 -m venv venv && source venv/bin/activate
pip install pymupdf ebooklib tensorflow qdrant-client sqlmodel

# 3. Put files in place: doc1.pdf and book1.epub in the project root,
#    and/or folders of PDFs/EPUBs inside ./books/
python main.py
```

You'll be asked for a search query once the vectors are stored.

## Limitations and roadmap

Honest list of what's next. Each item is a small, self-contained improvement:

- [ ] **Real embeddings.** The Keras embedding layer is never trained, so vectors are effectively random. Replace it with a pretrained model (e.g. `sentence-transformers/all-MiniLM-L6-v2`).
- [ ] **Better chunking.** Splitting on `.` breaks on abbreviations and decimals; move to overlapping chunks of ~200–500 tokens.
- [ ] **Clean EPUB text.** EPUB content is HTML; strip tags before embedding.
- [ ] **Keep metadata.** Store file name and page number with each vector so results can point back to the source.
- [ ] **Stop re-creating the collection** on every run; upsert instead.
- [ ] **`requirements.txt`** with pinned versions.
- [ ] **FastAPI endpoints:** `POST /documents` to ingest, `GET /search?q=` to query.
- [ ] **Tests** for extraction and chunking.

## Author

Saurabh Tidgam · [GitHub](https://github.com/SaurabhT91) · [LinkedIn](https://www.linkedin.com/in/saurabh-tidgam-916120291/)
