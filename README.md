<img src="https://raw.githubusercontent.com/Shivam5560/Shivam5560/latest/assets/masthead.svg" width="100%" alt="Shivam Sourav — Associate Software Engineer, Nomura Research Institute"/>

I build retrieval systems that hold up in production: hybrid search over real corpora, codebases modelled as
queryable knowledge graphs, and the distributed services that carry them. Based in Kolkata, India.

**B.Tech, Artificial Intelligence and Data Science** — Sikkim Manipal Institute of Technology, CGPA 9.7

## Currently

**Associate Software Engineer** at Nomura Research Institute and Financial Technology, since August 2024.

- Built a Python AI service that ingests six sources — Jira, Confluence, GitLab, chat, email and uploads — through a
  zero-inbound pull pipeline, powering multi-tenant RAG on hybrid BM25 and HNSW-dense retrieval.
- Tuned reranked streaming retrieval to **400 ms** query latency and **4–5 s** time-to-first-token, traced with
  Langfuse and scored with RAGAS across config-driven model selection.
- Modelled the GitLab codebase as a queryable knowledge graph — call graphs, module dependencies and
  docstring-linked functions fused with dense embeddings — for cross-file code retrieval.
- Shipped a Confluence agent that upserts approved edits into pgvector and publishes live page updates, cutting
  documentation effort **80–90%** with DOCX export and role-based access.
- Architected a report microservice as a pluggable JAR framework, cutting integration boilerplate **90%**.
- Engineered a workflow microservice on Java 21 and Spring Boot using Camunda external tasks and saga
  orchestration, reducing implementation-layer code **95%** for fault-tolerant authorization flows.
- Implemented three-tier rate limiting at the Spring Cloud Gateway and an SSO bridge unifying four internal
  applications under bridged-token authentication.

## Selected work

<table>
<tr>
<td width="30%" valign="top">
<a href="https://github.com/Shivam5560/AuraSQL"><b>AuraSQL</b></a><br/>
<sub>Next.js · Pinecone · Cohere · Groq · Supabase</sub>
</td>
<td valign="top">
Text-to-SQL platform spanning PostgreSQL, MySQL and Oracle with multi-table selection. A Cohere and Pinecone
schema-retrieval pipeline feeds Groq inference to generate executable SQL from plain language, cutting manual
query writing 80%.
</td>
</tr>
<tr>
<td width="30%" valign="top">
<a href="https://huggingface.co/shivam9980/NEPALI-LLM"><b>Nepali LLM</b></a><br/>
<sub>Gemma-2B · QLoRA · Unsloth · SentencePiece</sub>
</td>
<td valign="top">
Continually pretrained Gemma-2B on a web-scraped Nepali corpus. A purpose-built SentencePiece tokenizer cut token
count 80%; 36 hours of 4-bit QLoRA training lifted Nepali NLU accuracy 25% over base. Checkpoints and dataset
published to Hugging Face.
</td>
</tr>
<tr>
<td width="30%" valign="top">
<a href="https://github.com/Shivam5560/ECOM"><b>ECOM</b></a><br/>
<sub>FastAPI · Temporal · RabbitMQ · Traefik · Consul</sub>
</td>
<td valign="top">
Eight microservices exposing 40+ REST endpoints with database-per-service isolation and event routing. Durable
order-payment sagas run on Temporal behind Traefik and Consul discovery — a 12-service stack that fits in 2.2 GB
of RAM.
</td>
</tr>
<tr>
<td width="30%" valign="top">
<a href="https://github.com/Shivam5560/Professional_Grade_RAG"><b>Professional Grade RAG</b></a><br/>
<sub>Retrieval · Evaluation</sub>
</td>
<td valign="top">
A reference implementation of the retrieval patterns above, built to be read rather than deployed.
</td>
</tr>
</table>

<sub>Also: <a href="https://github.com/Shivam5560/RAG-CHATBOT">RAG-CHATBOT</a> ·
<a href="https://github.com/Shivam5560/ResumeGen">ResumeGen</a> ·
<a href="https://github.com/Shivam5560/CSV2SQL">CSV2SQL</a> ·
<a href="https://github.com/Shivam5560/HealthyBaba">HealthyBaba</a></sub>

## Stack

<img src="https://raw.githubusercontent.com/Shivam5560/Shivam5560/latest/assets/stack-languages.svg" width="100%" alt="Languages and query: Python, Java, TypeScript, SQL, R, C, GraphQL, REST"/>

<img src="https://raw.githubusercontent.com/Shivam5560/Shivam5560/latest/assets/stack-ai.svg" width="100%" alt="Machine learning and retrieval: PyTorch, TensorFlow, scikit-learn, XGBoost, Hugging Face, NLTK, LlamaIndex, Langfuse, RAGAS, Ollama, Pinecone, pgvector, FastMCP"/>

<img src="https://raw.githubusercontent.com/Shivam5560/Shivam5560/latest/assets/stack-platform.svg" width="100%" alt="Services and platform: Spring Boot, Camunda, FastAPI, Flask, Streamlit, Gradio, Kafka, Pub/Sub, Docker, Redis, Maven, Jenkins, Git, GitHub"/>

<img src="https://raw.githubusercontent.com/Shivam5560/Shivam5560/latest/assets/stack-data.svg" width="100%" alt="Data and visualization: PostgreSQL, Pandas, NumPy, PySpark, Power BI, Tableau, Looker, Plotly, Matplotlib, Seaborn"/>

**Foundations** — `RAG Pipelines` `Agentic AI` `Machine Learning` `Deep Learning` `NLP` `Computer Vision`
`Time Series` `Microservices` `Statistics` `Big Data`

## Measured

<img src="https://github-stats-extended.vercel.app/api?username=Shivam5560&show_icons=true&hide_rank=true&bg_color=121A20&title_color=5A9C8B&text_color=E6E1D7&icon_color=8A979E&border_color=2A363E&border_radius=8" height="170" alt="GitHub statistics"/>
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Shivam5560&layout=compact&langs_count=8&bg_color=121A20&title_color=5A9C8B&text_color=E6E1D7&border_color=2A363E&border_radius=8" height="170" alt="Most used languages"/>

## Elsewhere

[![LinkedIn](https://img.shields.io/badge/LinkedIn-1B262D?style=flat-square&labelColor=121A20&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0U2RTFENyIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B)](https://www.linkedin.com/in/shivam-sourav-b889aa204/)
[![Portfolio](https://img.shields.io/badge/Portfolio-1B262D?style=flat-square&logo=firefoxbrowser&logoColor=E6E1D7&labelColor=121A20)](https://shivam5560.github.io/portfolio/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-1B262D?style=flat-square&logo=huggingface&logoColor=E6E1D7&labelColor=121A20)](https://huggingface.co/shivam9980)
[![Email](https://img.shields.io/badge/shivamsourav2003%40gmail.com-1B262D?style=flat-square&logo=maildotru&logoColor=E6E1D7&labelColor=121A20)](mailto:shivamsourav2003@gmail.com)
