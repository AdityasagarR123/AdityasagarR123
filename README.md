<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=Aditya%20Sagar&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=ML%20Engineer%20%C2%B7%20AI%20Safety%20%C2%B7%20Open-Source%20Contributor&descAlignY=58&descSize=18" alt="Aditya Sagar banner" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&color=3FA7D6&center=true&vCenter=true&width=620&lines=I+don't+just+want+to+use+intelligent+systems.;I+want+to+understand+them.;AI+Safety+%C2%B7+Applied+ML+%C2%B7+Open+Source" alt="Typing intro" /></a>

<p>
  <a href="https://aditya-sagar-portfolio-29.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/aditya-sagar-1b35b2323/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:adityaisready2@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://instagram.com/d4crush"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

</div>

---

## About Me

I'm a Computer Science undergraduate working across **AI safety research, applied machine learning and full-stack development**. I build ML systems end to end, from datasets and models to APIs and dashboards, and I contribute to open-source infrastructure.

I like opening systems up to see how they actually work: how they retrieve information, where they fail, how they can be attacked, and how to make them more reliable. These days that means adversarial ML, LLM evaluation and RAG, plus open-source work in codebases I didn't write.

- **Currently:** Growth Engineer Intern at **Stashbase.ai**
- **Exploring:** RAG · Embeddings · AI Security · Adversarial ML · LLM Evaluation · Reproducible ML
- **Off-screen:** trekking the Himalayas and working toward higher, harder routes

<!-- INTRO VIDEO: on github.com, edit this README and drag your .mp4 onto the line below.
     GitHub uploads it and pastes a https://github.com/user-attachments/assets/... link,
     which plays as a video. Then delete this comment. -->

---

## Education

**Maharaja Surajmal Institute of Technology**, New Delhi
B.Tech in Computer Science & Engineering · CGPA 7.66 / 10 · Graduating 2028

---

## Projects

### AI Bouncer
`FastAPI` `XGBoost` `DeBERTa-v3` `FAISS` `Next.js`

A model-agnostic firewall that screens every prompt before it reaches the LLM.
- 3-stage pipeline: Base64/regex checks, FAISS semantic matching against a live zero-day attack DB, and an XGBoost adversarial scorer
- **0.971 F1, 95% recall, 0.67% false-positive rate** on a held-out multilingual test set; 5-fold CV F1 **0.990 ± 0.005**
- SHAP/LIME explainability, GPT-2 perplexity anomaly checks, a grey-zone human review queue and a Red Team leaderboard

### PrepMap
`Next.js` `TypeScript` `FastAPI` `scikit-learn` `Hugging Face`

Interview preparation built on an original, published dataset.
- **1,770 interview questions** across 15 subjects with difficulty labels, plus hiring-process profiles for **19 companies** (14,780 company-question links)
- TF-IDF subject and difficulty classifiers: Logistic Regression reached **0.762 macro F1** over 15 classes, beating Random Forest (0.628) and XGBoost (0.603)
- FastAPI backend with 7 typed endpoints: seeded shareable practice sets, a question analyser and progress tracking

### [Brave Custom Tab: Dynamic Video Extension](https://github.com/AdityasagarR123/Brave-Extension)
`JavaScript` `GSAP` `Chrome Extension API`

A glassmorphism new-tab page with user-uploadable video wallpapers, GSAP-animated search with particle and ripple effects, hover parallax, and full `chrome.storage` persistence with no backend.

**More:** [InternScout](https://interscout-webscrapper-fqcu.vercel.app/) (web-intelligence platform) · TrustProof / TrustLens (AI review verification) · Farmer Support System

---

## Experience

**Growth Engineer Intern** · Stashbase.ai
*Current*

**Research Intern, Machine Learning** · DRDO, Ministry of Defence, Govt. of India · New Delhi
*June 2026 – August 2026*
- Designed and built **Sentra**, a full-stack AI cyber-threat detection framework combining a NIDS (NSL-KDD: DoS, Probing, R2L, U2R) and a static malware classifier
- Built reproducible preprocessing and trained a DNN (MLP 64-32, Adam, early stopping) benchmarked against a Random Forest baseline
- Deployed both models with FastAPI (`/predict/network`, `/predict/malware`) behind a React + TypeScript dashboard

**AI/ML Intern** · DomAiynLabs LLP · Remote
*April 2026 – July 2026*
- Contributed to **Bayora**, an automated adversarial red-teaming platform, through AI safety research, adversarial testing and documentation
- Co-developed a hybrid adversarial prompt detector (regex, FAISS, XGBoost, fine-tuned DeBERTa-v3-base) whose deterministic fast path blocks in about **1.5 ms**
- Led dataset collection, curating the adversarial and benign datasets behind blue-teaming and safety evaluations

---

## Open Source Contributions

| Project | Contribution | Status |
|---|---|---|
| **riscv / [riscv-isa-explorer](https://github.com/riscv/riscv-isa-explorer)** | [#468](https://github.com/riscv/riscv-isa-explorer/pull/468) · [#486](https://github.com/riscv/riscv-isa-explorer/pull/486) · [#531](https://github.com/riscv/riscv-isa-explorer/pull/531) · [#532](https://github.com/riscv/riscv-isa-explorer/pull/532): fixed 17 duplicate extension entries in the landscape YAML and UDB exports (RVA23) and the canonical ordering in the riscv-config `isa_string` export; backfilled ratification state and version for 8 extensions; replaced generic manual URLs with spec-level sources for 6 privileged extensions; added regression tests | 4 merged |
| **AOSSIE-Org / [OpenVerifiableLLM](https://github.com/AOSSIE-Org/OpenVerifiableLLM)** | [#207](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/207) · [#218](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/218): made the model verifier and verify CLI fail closed when no integrity hashes or checks exist, instead of reporting a false GREEN/PASS; added a five-case regression suite | 2 merged |
| **ruxailab / [eye-tracker-api](https://github.com/ruxailab/eye-tracker-api)** | [#105](https://github.com/ruxailab/eye-tracker-api/pull/105): a 10-model regression benchmark for gaze calibration with leave-one-point-out evaluation and a sanity-check suite; pipeline verified at 0 px error on noiseless data | In review |
| **Project-HAMi** (Kubernetes GPU infra, Go) | Issues #3120 and #3122: reported world-writable `0777` cache directories and ignored filesystem errors in the NVIDIA device plugin's `Allocate()` path, and proposed restricted permissions with explicit error handling | Security report |

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,js,ts,react,nextjs,nodejs,express,fastapi,tailwind,mongodb,firebase,tensorflow,sklearn,gcp,git,postman&perline=9" alt="Tech stack" />
</p>

<p align="center"><b>ML & Data:</b> Pandas · NumPy · scikit-learn · TensorFlow · Keras · XGBoost · Hugging Face · FAISS · Matplotlib</p>
<p align="center"><b>Core CS:</b> Data Structures & Algorithms · OOP · DBMS · Operating Systems</p>

---

## GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=AdityasagarR123&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://streak-stats.demolab.com?user=AdityasagarR123&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AdityasagarR123&theme=tokyo-night&hide_border=true&area=true" alt="Activity graph" />
</p>

---

<div align="center">

**Build quietly. Go farther.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="footer" />

</div>
