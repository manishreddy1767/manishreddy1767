
<div align="center">

<img src="assets/header.svg" alt="Manish Reddy — Aspiring AI/ML Engineer" width="100%" />

<br/>

<a href="https://manishreddy1767.github.io/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=githubpages&logoColor=58A6FF&labelColor=0D1117" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/manishreddy1767/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=58A6FF&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:manishreddy1767@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=A371F7&labelColor=0D1117" alt="Email" /></a>

</div>

<br/>

<img src="assets/section-about.svg" alt="about" width="100%" />

I build and experiment with AI systems, mostly around LLMs, retrieval, and the question of when a model's answer can be trusted. My work so far spans a claim-level hallucination verifier, an ML-assisted vulnerability scanner, a local-first voice assistant, and a full-stack family-care platform.

<img src="assets/chips-focus.svg" alt="Areas of focus: RAG, LLM evaluation, hallucination detection, AI agents, local LLM deployment, computer vision, deep learning, ML for software security" width="100%" />

<br/><br/>

<img src="assets/section-projects.svg" alt="featured projects" width="100%" />

### 01 — CodeSentinel AI

<a href="https://github.com/manishreddy1767/codesentinel-ai"><img src="assets/card-codesentinel.svg" alt="CodeSentinel AI" width="100%" /></a>

A vulnerability-detection platform that sits between machine learning and software security: it parses source into code property graphs, runs rule and taint analysis across 13 programming languages, and scores C/C++ functions using a Hybrid R-GCN V2 model that combines source-code representations with relational graph learning.

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- FastAPI service parsing 13 languages with tree-sitter; AST, CFG and DFG code property graphs, static security rules and taint analysis
- Hybrid R-GCN V2 as the frozen production model, combining source-code representations with relational graph neural networks using PyTorch and PyTorch Geometric
- Independently trained GATv2 model retained for research and comparative evaluation
- PrimeVul benchmark with project-disjoint dataset splitting and leakage auditing
- Validation performance: 54.64% recall at 4.97% FPR, with 26.53% PR-AUC on 15,567 scored functions
- Held-out evaluation on 17,094 of 22,690 functions, with 89.51% ROC-AUC and 21.58% PR-AUC
- Interactive web dashboard, CLI with SARIF output, a GitHub Action, a pre-commit hook and Docker
- Account-isolated scan histories, bounded scan workers, automated regression testing and CI pipelines
- Graph extraction limitations, function-size bias and false positives documented openly; findings require human review

| PrimeVul held-out evaluation (scored subset) | Score |
|:--|:--:|
| ROC-AUC | 0.8951 |
| PR-AUC | 0.2158 |
| Recall | 33.50% |
| Precision | 24.91% |
| False Positive Rate | 2.40% |
| Scoring Coverage | 75.34% |
| Full-source Recall (including unscored functions) | 19.36% |

</details>

**[Repository →](https://github.com/manishreddy1767/codesentinel-ai)**

<br/>

### 02 — Claim-Aware Adaptive RAG

<a href="https://github.com/manishreddy1767/claim-aware-adaptive-rag"><img src="assets/card-rag.svg" alt="Claim-Aware Adaptive RAG" width="100%" /></a>

A research-oriented RAG system that answers only from your sources, retrieves evidence adaptively, abstains when the evidence isn't there, and verifies every claim before it reaches the answer.

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- Adaptive hybrid retrieval (MiniLM embeddings + BM25) that expands or trims the evidence set per question
- Answerability gating: an extractive QA model abstains when the sources contain no answer
- Claim-level verification with an NLI model, then revision so only source-supported statements remain
- Budget-aware verification: about 69% fewer NLI checks on RAGTruth at the same sentence F1
- Optional local LLM drafting, with every draft verified and revised before display

| RAGTruth detector (sentence-level) | F1 |
|:--|:--:|
| Fine-tuned verifier | 0.44 |
| MiniCheck | 0.36 |
| HHEM | 0.31 |

</details>

**[Repository →](https://github.com/manishreddy1767/claim-aware-adaptive-rag)**

<br/>

### 03 — DigiMe

<a href="https://github.com/manishreddy1767/DigiMe"><img src="assets/card-digime.svg" alt="DigiMe — Digital Me" width="100%" /></a>

A private, local-first digital human. Chat, memory, speech recognition and speech synthesis all run on your own machine, with no cloud APIs.

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- Local chat through Ollama: Llama 3.2 3B by default, Qwen3 4B for an optional deep-reasoning mode
- Long-term memory is saved only after you approve it; retrieval combines MiniLM embeddings with SQLite FTS5
- Voice: faster-whisper for speech input, Kokoro for speech output
- React and Three.js avatar with expressions; the mouth follows audio amplitude
- Personality settings, plus optional local avatar and voice personalisation from your own photo and recordings

</details>

**[Repository →](https://github.com/manishreddy1767/DigiMe)**

<br/>

### 04 — CareNest

<a href="https://github.com/manishreddy1767/CareNest"><img src="assets/card-carenest.svg" alt="CareNest" width="100%" /></a>

A shared place for families to coordinate care for aging parents: medicines, appointments, caregiver visits, tasks, costs and emergency contacts, with a large-text view designed for the parent.

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- Care circles with role-based visibility; the parent decides what is shared
- Doses are confirmed, never assumed: an unanswered reminder shows as unconfirmed and alerts the family
- Appointments, tasks, shared expenses with settle-up, a timeline, and printable reports for the doctor
- English, Hindi, Telugu and Tamil, with a Simple view for the parent
- Optional Ask CareNest assistant that answers from records the asker can see, with source links and no medical advice
- Unit, integration, black-box and Playwright tests, including WCAG 2.1 AA scans
- Status: core tiers complete; launch-readiness work still ahead

</details>

**[Repository →](https://github.com/manishreddy1767/CareNest)**

<br/><br/>

<img src="assets/section-stack.svg" alt="tech stack" width="100%" />

<table>
<tr>
<td width="150"><b>Languages</b></td>
<td>
<img src="https://skillicons.dev/icons?i=python,java,c,cpp,js,ts&theme=dark" alt="Python, Java, C, C++, JavaScript, TypeScript" /><br/>
<sub>Python · Java · C · C++ · SQL · JavaScript · TypeScript</sub>
</td>
</tr>
<tr>
<td><b>AI / ML</b></td>
<td>
<img src="https://skillicons.dev/icons?i=sklearn,numpy,pandas&theme=dark" alt="Scikit-learn, NumPy, Pandas" /><br/>
<img src="assets/chips-ml.svg" alt="Machine learning, deep learning fundamentals, data science, model evaluation, data preprocessing, computer vision, OCR" width="100%" />
</td>
</tr>
<tr>
<td><b>Generative AI</b></td>
<td>
<img src="assets/chips-genai.svg" alt="LLMs, RAG, embeddings, semantic search, vector retrieval, hallucination detection, LLM evaluation, prompt engineering, Ollama, local LLM inference" width="100%" />
</td>
</tr>
<tr>
<td><b>Build &amp; tools</b></td>
<td>
<img src="https://skillicons.dev/icons?i=react,nextjs,fastapi,sqlite,mysql,git,github,vscode&theme=dark" alt="React, Next.js, FastAPI, SQLite, MySQL, Git, GitHub, VS Code" /><br/>
<img src="assets/chips-tools.svg" alt="Jupyter Notebook, Google Colab, Streamlit, VS Code" width="100%" />
</td>
</tr>
</table>

<br/>

<img src="assets/section-activity.svg" alt="github activity" width="100%" />

<div align="center">

<img src="https://streak-stats.demolab.com/?user=manishreddy1767&background=0D1117&border=30363D&stroke=30363D&ring=A371F7&fire=58A6FF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=58A6FF&sideLabels=8B949E&dates=6E7681&border_radius=12" alt="GitHub streak" />

<br/>

<img src="profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile overview" width="100%" />

<br/>

<img src="https://raw.githubusercontent.com/manishreddy1767/manishreddy1767/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" width="100%" />

</div>

<br/>

<img src="assets/section-connect.svg" alt="connect" width="100%" />

<div align="center">

<a href="https://github.com/manishreddy1767"><img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/manishreddy1767/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=58A6FF&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="https://manishreddy1767.github.io/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=githubpages&logoColor=58A6FF&labelColor=0D1117" alt="Portfolio" /></a>
<a href="mailto:manishreddy1767@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=A371F7&labelColor=0D1117" alt="Email" /></a>

<img src="assets/footer.svg" alt="Thanks for stopping by" width="100%" />

</div>
