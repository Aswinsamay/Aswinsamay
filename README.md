# Hi, I'm Aswin

<img width="400" height="200" alt="Tom Hanks Hello GIF" src="https://github.com/user-attachments/assets/dec0e500-ca44-4ff9-a7cc-58da9c4d1d2a" />


I'm a Senior Data Scientist at ManpowerGroup in Bengaluru. I build LLM and machine learning systems for production: agentic RAG assistants, multilingual document parsing, and ranking models. I put as much work into evaluating and securing them as into building them.

[LinkedIn](https://www.linkedin.com/in/aswins-031441191/) | [Paper on arXiv](https://arxiv.org/abs/2612.13226) | [aswin9866@gmail.com](mailto:aswin9866@gmail.com)

## Research

**[Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats](https://arxiv.org/abs/2612.13226)** (co-author, arXiv, December 2026)

SecureResume is a multi-layer defense against prompt injection, hidden text and PII leaks in resumes read by LLMs. On a test set of 120 injected and 67 clean resumes, it caught 85.8% of injections and flagged no clean ones.

## Projects

**[Product Similarity Search](https://github.com/Aswinsamay/sap-similarity-search)** | Python, FastAPI, FAISS, Docker, Kubernetes

Finds the most similar items among 30,000 Amazon fashion products. I compared five search methods on an answer key built with an LLM as a judge, and simple title words plus product attributes matched or beat MiniLM and CLIP embeddings. An HNSW index cuts search at one million vectors from 1.1 s to about 6 ms. Built for an SAP technical exercise.

**[Local RAG Playground](https://github.com/Aswinsamay/rag_resume_project_1)** | Python, LangChain, Ollama, ChromaDB, Streamlit

Ask questions about your PDFs and get answers with page-level citations, without sending data to an external API. You can switch between four chunking strategies and preview the chunks each one produces.

**[Vehicle Loan Default Prediction](https://github.com/Aswinsamay/grab_case_study)** | XGBoost, SHAP, scikit-learn

A take-home case study on 233,154 loans, from exploration to business impact. It covers leakage-safe features, threshold tuning, and the cost of missed defaults against wrongly declined loans. Test AUPRC is 33%, against a 22% default rate.

**[Kaimanam](https://github.com/Aswinsamay/kaimanam)** | JavaScript, HTML, CSS, Firebase

An online store for South Indian podis, mixes and pickles, with sign-in, cart, checkout, order history and an admin dashboard.

**[BlockWeb](https://github.com/Aswinsamay/Corn_block)** | PowerShell

A Windows website blocker for staying focused. Blocking a site takes seconds; unblocking takes a 4-hour wait and a passphrase.

## At work

- **Knowledge Expert:** an agentic RAG assistant over curated documents and SharePoint, rolled out to 1,000 users with a 3× productivity gain
- **Resume parsing:** structured extraction in 17+ EU languages behind four layers of guardrails, with 91% accuracy in English and 85% in other languages
- **Job title recommendations:** a vector search API over 1,000+ O*NET pages, with 95% accuracy against ground truth
- **Opportunity prioritization:** an XGBoost ranking model inside Snowflake, using 15+ data sources, with runtime cut by 40%

Before this, I spent nearly two years at ZS Associates on transfer learning over medical claims data, and on A/B testing for sales recommendations.

## Tools I use

- **Languages and ML:** Python, SQL, PySpark, Pandas, Scikit-learn, XGBoost, PyTorch, MLflow
- **LLMs:** RAG, vector databases, LangChain, multi-agent workflows, LoRA and QLoRA fine-tuning, Azure AI Foundry, Ejento AI
- **Platforms:** Snowflake, Snowpark, Dataiku, FastAPI, Streamlit, Power BI
- **Cloud and deployment:** Azure, AWS, Cosmos DB, Docker, Kubernetes, CI/CD

B.Tech in Instrumentation and Control Engineering, NIT Trichy, 2023.
