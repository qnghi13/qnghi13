<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F5AF0,50:2CB1BC,100:2CB67D&height=210&section=header&text=Phan%20Ho%C3%A0ng%20Quang%20Ngh%E1%BB%8B&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20LLM%20Agents%20%C2%B7%20Fine-tuning%20%C2%B7%20RAG&descSize=18&descAlignY=58&animation=twinkling" width="100%" alt="header" />
</p>

<p align="center">
  <a href="https://github.com/qnghi13">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=7F5AF0&center=true&vCenter=true&width=620&lines=AI+Engineer+Intern+candidate;Building+Verified+Data+Agents;Fine-tuning+LLMs+for+Vietnamese;RAG+with+Cited+Answers;Data+Science+%40+VNUHCM+%E2%80%93+University+of+Science" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="mailto:phqnghi23@clc.fitus.edu.vn"><img src="https://img.shields.io/badge/Email-7F5AF0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/qnghi13"><img src="https://img.shields.io/badge/GitHub-2CB1BC?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://komarev.com/ghpvc/?username=qnghi13&style=for-the-badge&color=2CB67D&label=PROFILE+VIEWS" alt="Profile views" />
</p>

## 🧠 About Me

- 🎓 Final-year **Data Science** student at **VNUHCM – University of Science** (GPA 8.9/10)
- 🛠️ I build **end-to-end LLM applications**: data preparation, fine-tuning, evaluation and deployment
- 🤖 Built **DA-Agent**, a data analysis agent with 36% more correct answers than one-shot text-to-SQL, and **VietNorm**, a fine-tuned LLM that corrects 84% of errors in informal Vietnamese text
- 🎯 Looking for an **AI Engineer internship** to build reliable AI products

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,pytorch,sklearn,fastapi,postgres,docker,githubactions,git,linux&perline=10" alt="Tech stack icons" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/QLoRA-7F5AF0?style=for-the-badge" alt="QLoRA" />
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge" alt="vLLM" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Ragas-8B5CF6?style=for-the-badge" alt="Ragas" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
</p>

## 🚀 Featured Projects

### 🤖 [DA-Agent](https://github.com/qnghi13/DA-Agent): AI Agent for Data Analysis

> Turns messy CSV, Excel or SQLite files into clean datasets and answers questions in English or Vietnamese. All generated SQL runs in isolated sandboxes.

<p align="center">
  <img src="https://img.shields.io/badge/Correct%20answers-%2B36%25%20vs%20text--to--SQL-2CB67D?style=for-the-badge" alt="36% more correct answers than one-shot text-to-SQL" />
  <img src="https://img.shields.io/badge/Unanswered-%E2%88%9269%25-7F5AF0?style=for-the-badge" alt="69% fewer unanswered" />
  <img src="https://img.shields.io/badge/~%240.002%20%C2%B7%206%20s-per%20question-2CB1BC?style=for-the-badge" alt="About $0.002 and 6 s per question" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qnghi13/DA-Agent/main/docs/images/architecture-dark.svg" />
  <img src="https://raw.githubusercontent.com/qnghi13/DA-Agent/main/docs/images/architecture-light.svg" width="100%" alt="DA-Agent architecture drawn as one bench: browser, API, Postgres, worker, LLM client, runner and a sealed sandbox" />
</picture>

- **LangGraph workflow** that queries, verifies and repairs its answers: **102 vs 75 correct of 150** and **13 vs 42 unanswered** compared with one-shot text-to-SQL on dev.
- **Validated on 150 questions from 6 unseen shops** in a single run: **60% correct** at about **$0.002** and **6 s** (median) per question.
- **Self-hosted Gemma 4 12B** with vLLM on one RTX 5090, matching a hosted 20B model (**66% vs 65%**) with no API cost.
- **Crash-safe runs** with Postgres checkpoints, so a killed worker's run resumes without repeating finished steps; plus cost budgets, OpenTelemetry tracing and Prometheus alerts.

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
</p>

### 🇻🇳 [VietNorm](https://github.com/qnghi13/VietNorm): Fine-tuned LLMs for Vietnamese Text Normalization

> Converts Vietnamese teencode and unaccented text into standard Vietnamese, trained on ViLexNorm (10,467 Facebook and TikTok comments). **[Try the demo →](https://huggingface.co/spaces/qnghi13/VietNorm)**

```
z anh mua dthoai mới cho em nha   →   vậy anh mua điện thoại mới cho em nha
```

<p align="center">
  <img src="https://img.shields.io/badge/Test%20ERR-84%25-2CB67D?style=for-the-badge" alt="Test ERR 84%" />
  <img src="https://img.shields.io/badge/BARTpho%20baseline-64%25-7F5AF0?style=for-the-badge" alt="BARTpho baseline 64%" />
  <img src="https://img.shields.io/badge/CPU%20latency-5.6%20s%20%E2%86%92%202.8%20s-2CB1BC?style=for-the-badge" alt="CPU latency 5.6 s to 2.8 s" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/qnghi13/VietNorm/main/results/test_err_en.png" width="80%" alt="VietNorm test error reduction rate by model" />
</p>

- **Fine-tuned 5 LLMs with QLoRA** on free Kaggle GPUs, raising Qwen2.5-7B's error reduction rate (ERR) **from 19% with 5-shot prompting to 78%** on dev.
- **Best accuracy with Gemma-4-E4B**, outperforming a fully fine-tuned BARTpho baseline (**84% vs 64% ERR** on test).
- **Quantized Gemma-4-E2B** (81% ERR) to 4-bit with negligible accuracy loss, then added prompt caching to **halve median CPU latency** (5.6 s to 2.8 s).

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/QLoRA-7F5AF0?style=flat-square" alt="QLoRA" />
  <img src="https://img.shields.io/badge/llama.cpp-000000?style=flat-square" alt="llama.cpp" />
  <img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio" />
</p>

### 🩺 Medical RAG: Cited Answers from PubMed Research

> Team of 4. A RAG chatbot on BioASQ 12B (49,513 PubMed abstracts), with a five-stage ablation (retrieval, reranking, context, generator, prompt) to measure what each component contributed.

<p align="center">
  <img src="https://img.shields.io/badge/Recall%4050-0.927-2CB67D?style=for-the-badge" alt="Recall@50 0.927" />
  <img src="https://img.shields.io/badge/Recall%4010-0.704%20%E2%86%92%200.755-7F5AF0?style=for-the-badge" alt="Recall@10 0.704 to 0.755" />
  <img src="https://img.shields.io/badge/Faithfulness-0.949%20%E2%86%92%200.977-2CB1BC?style=for-the-badge" alt="Faithfulness 0.949 to 0.977" />
</p>

<p align="center">
  <img src="assets/medical-rag-architecture.png" width="100%" alt="Medical RAG architecture: offline phase builds BM25 and BGE-M3 dense indexes from 49,513 PubMed abstracts; online phase fuses BM25 and dense retrieval with RRF, reranks the top 50 with BGE Reranker v2-M3, and sends the top 10 to Qwen3.6-35B-A3B with a zero-shot prompt to produce an answer with PMID citations" />
</p>

- **Hybrid retrieval:** BM25 + BGE-M3 fused with Reciprocal Rank Fusion reaches **0.927 Recall@50** on 2,000 questions, beating sparse (0.912) and dense (0.832) search alone.
- **Cross-encoder reranker** lifted Recall@10 from **0.704 to 0.755**.
- **Full system** raised faithfulness from **0.949 to 0.977** over a BM25 RAG baseline on 100 held-out questions.

<p align="center">
  <img src="https://img.shields.io/badge/BM25-3B82F6?style=flat-square" alt="BM25" />
  <img src="https://img.shields.io/badge/BGE--M3-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="BGE-M3" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" alt="FAISS" />
  <img src="https://img.shields.io/badge/Cross--Encoder%20Reranking-2CB1BC?style=flat-square" alt="Cross-Encoder Reranking" />
  <img src="https://img.shields.io/badge/Ragas-8B5CF6?style=flat-square" alt="Ragas" />
</p>

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=qnghi13&theme=tokyonight" width="95%" alt="Profile details" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=qnghi13&theme=tokyonight" height="170" alt="Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=qnghi13&theme=tokyonight" height="170" alt="Repos per language" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=qnghi13&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qnghi13/qnghi13/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/qnghi13/qnghi13/output/github-snake.svg" alt="Snake eating contributions" width="100%" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2CB67D,50:2CB1BC,100:7F5AF0&height=120&section=footer" width="100%" alt="footer" />
</p>
