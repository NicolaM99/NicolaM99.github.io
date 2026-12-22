![Engineering Portfolio — AI Engineer · Applied AI & Cloud Systems](docs/assets/cover.png)

# Engineering Portfolio — Nicola Mastromarino

**AI Engineer | Applied AI & Cloud Systems**

Source repository for [nicolam99.github.io](https://nicolam99.github.io/), hosted on GitHub Pages.

[Live Website](https://nicolam99.github.io/) · [GitHub Profile](https://github.com/NicolaM99) · [LinkedIn](https://www.linkedin.com/in/nicola-mastromarino-3a3b74189/) · [Machine-Readable Profile (`llms.txt`)](llms.txt)

---

## Professional Focus

AI Engineer at **Machine Learning Reply** (previously Cloud Consultant at **Nimbus Reply**), specializing in applied AI systems and cloud-native infrastructure:

| Domain | Technologies & Methods |
| :--- | :--- |
| **Applied AI & LLMOps** | Retrieval-Augmented Generation (RAG), GraphRAG, Agentic AI, Model Context Protocol (MCP), Agent Development Kit (ADK), QLoRA fine-tuning, LLM evaluation, PyTorch, Hugging Face, FAISS, BM25 |
| **Cloud-Native & AI Security** | Google Cloud, AWS, Terraform, Docker, Kubernetes, GitHub Actions, Morpheus CMP, Model Armor, least-privilege IAM/RBAC, DevSecOps |
| **Core Software Engineering** | Python, FastAPI, SQL, Bash, Java, REST APIs, Linux, modular services |

---

## Featured Projects Linked on the Site

1. [**Medical RAG Question Answering**](https://github.com/NicolaM99/medical-rag-qa) — Hybrid BM25 + PubMedBERT/FAISS retrieval, Reciprocal Rank Fusion, and 4-bit QLoRA fine-tuning of BioMistral-7B over ~100K MIMIC-III clinical notes (`Token F1` `0.090 -> 0.261`, `+190%` relative; `Hallucination Proxy` `26.5% -> 17.0%`, `−36%` relative; research prototype).
2. [**FactKG — GraphRAG**](https://github.com/NicolaM99/factkg-graphrag) — Knowledge-graph-grounded claim verification over DBpedia 2015 with 4-bit Llama-3 8B Instruct (`73.50%` accuracy across `9,041` test claims).
3. [**TF Guard MCP**](https://github.com/NicolaM99/tf-guard-mcp) — Read-only Python MCP server (`v0.1.0`, Beta) for Terraform drift inspection, static cloud security auditing, sensitive output redaction, and isolated patch validation.
4. [**Clinical Text Engine**](https://github.com/NicolaM99/clinical-text-de-identification-normalization-engine) — Rule-based FastAPI service for pattern redaction, clinical abbreviation normalization, and character-bounded chunking.
5. [**Facial Expression Recognition**](https://github.com/NicolaM99/Facial-Expression-Recognition-for-Social-Robot-Interaction) — Undergraduate computer vision thesis archive evaluating Residual Masking Networks on AffectNet for social robotics.

---

## Repository Structure

- [`index.html`](index.html) — Self-contained portfolio page (semantic HTML5, inline CSS design tokens, interactive RAG pipeline blueprint, and accessible mobile navigation).
- [`llms.txt`](llms.txt) — Structured plain-text profile summary for AI agents and search crawlers.
- [`docs/assets/`](docs/assets) — Repository cover banner and `1280×640` OpenGraph social preview image (`social-preview.png`).
- [`assets/documents/Nicola_Mastromarino_CV.pdf`](assets/documents/Nicola_Mastromarino_CV.pdf) & [`Nicola_Mastromarino_CV.tex`](Nicola_Mastromarino_CV.tex) — Curriculum Vitae PDF and LaTeX source.
- [`assets/images/`](assets/images) — SVG favicon and certification icons (`assets/css/` and `assets/js/` retain legacy stylesheet/script snapshots).
- [`robots.txt`](robots.txt) & [`sitemap.xml`](sitemap.xml) — Crawler directives and XML sitemap.

---

## Local Preview

No build toolchain is required:

```bash
git clone https://github.com/NicolaM99/NicolaM99.github.io.git
cd NicolaM99.github.io
python -m http.server 8000
```

Open `http://localhost:8000` in a browser.
