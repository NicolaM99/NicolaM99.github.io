# Nicola Mastromarino

**AI Engineer | AI Platforms · Applied AI Architecture**

[Portfolio](https://nicolam99.github.io/) · [LinkedIn](https://www.linkedin.com/in/nicola-mastromarino-3a3b74189/) · [GitHub](https://github.com/NicolaM99) · [Email](mailto:nickmastromarino54@gmail.com)

## Professional profile

AI Engineer at **Machine Learning Reply**, with previous experience as a Cloud Consultant at **Nimbus Reply**. My work focuses on agentic AI systems, enterprise retrieval-augmented generation, LLM evaluation and secure cloud-native architectures.

My engineering approach combines applied machine learning with infrastructure automation, security, governance and operational reliability.

## Engineering focus

| Domain | Technologies and methods |
| --- | --- |
| AI Engineering & LLMOps | Agent Development Kit (ADK), multi-agent orchestration, RAG, GraphRAG, QLoRA, model evaluation, Model Armor, PyTorch, Hugging Face, FAISS, BM25 |
| Cloud & DevSecOps | Google Cloud, AWS, Kubernetes, Terraform, Docker, GitHub Actions, Morpheus CMP, CI/CD, IAM/RBAC |
| Languages & Core Systems | Python, SQL, Bash, Java, REST APIs, Linux, microservices, SOLID |

## Selected projects

### [Medical RAG Question Answering System](https://github.com/NicolaM99/medical-rag-qa)

Research project developed for the Short Master in Generative AI at the University of Bari Aldo Moro.

Clinical document question answering over approximately 100,000 de-identified MIMIC-III notes. The experimental architecture evaluates lexical and dense retrieval, reciprocal rank fusion, adaptive query routing, QLoRA fine-tuning of BioMistral-7B and explicit abstention.

| Evaluation metric | Prompt-only baseline | RAG + QLoRA |
| --- | ---: | ---: |
| Token F1 | 0.090 | 0.261 |
| Hallucination rate | 26.5% | 17.0% |
| No-answer accuracy | 24.3% | 51.4% |

Recorded experimental results on 306 test questions: **+190% relative Token F1 improvement** and approximately **36% relative reduction in hallucination rate**. These results concern a research prototype, not a clinically validated system.

The repository includes the architecture diagram, experimental notebook and technical report.

### [FactKG — GraphRAG](https://github.com/NicolaM99/factkg-graphrag)

Knowledge graph-grounded fact verification using FactKG, DBpedia 2015 and a 4-bit quantized Llama-3 8B Instruct model.

- Entity-linked subgraph retrieval and LLM-based claim verification.
- Recorded accuracy: **73.50% across 9,041 claims**.
- Evaluation by claim type, including numerical, negation and multi-hop reasoning.

The repository includes the original evaluation notebook and reproduction instructions.

### [Facial Expression Recognition for Social Robot Interaction](https://github.com/NicolaM99/Facial-Expression-Recognition-for-Social-Robot-Interaction)

Undergraduate research project exploring deep learning-based facial expression recognition for human–robot interaction.

### Enterprise CI/CD — Battleship

Modular Java application exploring automated CI/CD, software quality assurance and containerized deployment. Further details are available in the [portfolio](https://nicolam99.github.io/#projects).

## Education

- Master's studies in Computer Science — Artificial Intelligence curriculum, University of Bari Aldo Moro.
- Short Master in Generative AI — University of Bari Aldo Moro.

## Certifications

| Credential | Validity |
| --- | --- |
| Google Cloud Partner Specialist — Gemini Enterprise Agent Development | Oct 2026 – Apr 2027 |
| Google Cloud Partner Specialist — Gemini Enterprise Deployment | Oct 2026 – Apr 2027 |
| Google Cloud Certified — Cloud Digital Leader | Jun 2025 – Jun 2028 |

## Publication

[L'Arte di Rallentare nell'Era dell'Iper-Velocità](https://www.artedirallentare.it/) — July 2026.

## About this repository

Source code for my personal portfolio, built with HTML, CSS and JavaScript and hosted on GitHub Pages. It includes professional experience, interactive project case studies, technical skills and credentials.

Run locally without a build step:

```bash
git clone https://github.com/NicolaM99/NicolaM99.github.io.git
cd NicolaM99.github.io
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000).

Additional resources: [CV source](Nicola_Mastromarino_CV.tex) · [Machine-readable profile](llms.txt).

