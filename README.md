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

<br/>
<br/>

<img src="assets/section-projects.svg" alt="featured projects" width="100%" />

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
| **Fine-tuned verifier** | **0.44** |
| MiniCheck | 0.36 |
| HHEM | 0.31 |

</details>

**[Repository →](https://github.com/manishreddy1767/claim-aware-adaptive-rag)**

<br/>

<a href="https://github.com/manishreddy1767/codesentinel-ai"><img src="assets/card-codesentinel.svg" alt="CodeSentinel AI" width="100%" /></a>

A vulnerability-detection platform that sits between machine learning and software security: it parses source into code property graphs, runs rule and taint analysis, and scores C/C++ functions with a CodeBERT classifier.

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- FastAPI service parsing 13 languages with tree-sitter; AST, CFG and DFG code property graphs
- CodeBERT classifier trained on PrimeVul: test F1 0.233 and PR-AUC 0.163, measured once on the held-out split, with the length-bias limitation reported openly
- CLI with SARIF output, a GitHub Action, a pre-commit hook and Docker
- 899 passing tests
- Next: GraphCodeBERT and graph neural network models (not implemented yet)

</details>

**[Repository →](https://github.com/manishreddy1767/codesentinel-ai)**

<br/>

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

<br/>
<br/>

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

<div align="center">

<img src="profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats" width="49%" />
<img src="profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Top languages by commits" width="49%" />

<img src="https://streak-stats.demolab.com/?user=manishreddy1767&background=0D1117&border=30363D&stroke=30363D&ring=A371F7&fire=58A6FF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=58A6FF&sideLabels=8B949E&dates=6E7681&border_radius=12" alt="GitHub streak" />

<img src="profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile overview" />

<img src="https://raw.githubusercontent.com/manishreddy1767/manishreddy1767/output/github-snake-dark.svg" alt="Contribution snake" width="100%" />

</div>

<div align="center">

<a href="https://github.com/manishreddy1767"><img height="165" src="https://github-readme-stats.vercel.app/api?username=manishreddy1767&show_icons=true&hide_border=false&border_color=30363d&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&icon_color=A371F7&border_radius=12" alt="GitHub stats" /></a>
<a href="https://github.com/manishreddy1767?tab=repositories"><img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=manishreddy1767&layout=compact&langs_count=6&hide_border=false&border_color=30363d&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&border_radius=12" alt="Most used languages" /></a>

<img src="https://streak-stats.demolab.com/?user=manishreddy1767&background=0D1117&border=30363D&stroke=30363D&ring=A371F7&fire=58A6FF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=58A6FF&sideLabels=8B949E&dates=6E7681&border_radius=12" alt="GitHub streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=manishreddy1767&bg_color=0D1117&color=8B949E&line=58A6FF&point=A371F7&area=true&area_color=58A6FF&title_color=58A6FF&hide_border=true&radius=12" alt="Contribution activity graph" width="100%" />

<img src="https://raw.githubusercontent.com/manishreddy1767/manishreddy1767/output/github-snake-dark.svg" alt="Contribution snake" width="100%" />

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
