## Hi, I'm Rajdeep Nayak 👋

**AI Engineer at SRK Techtronics** · IIT (BHU) Varanasi '26

I build production AI systems: agentic LLM apps with evals and human approval, retrieval that is measured rather than guessed, and the real-time data platforms that feed them.

### 🔧 What I'm working on

- **At work:** a real-time data platform for an SMT production line.
  File Watcher → Kafka → PySpark Structured Streaming → Delta Lake (bronze / silver / gold) → ClickHouse → Grafana.
  ~1 GB/hour from 20+ machines at ~10 s end-to-end latency, with exactly-once, zero-file-loss processing.
- **On the side:** [Support Copilot](https://github.com/Rajdeep-Nayak/agentic-support-copilot), an agentic customer-support system with human approval for every money-moving action.

### 🚀 Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**Support Copilot**](https://github.com/Rajdeep-Nayak/agentic-support-copilot) | LangGraph agent + MCP tool server that answers policy questions with citations and acts on orders | Hybrid RAG (pgvector + Postgres full-text, RRF, cross-encoder rerank): **0.85 hit@1 / 0.91 MRR@5** on 96 questions · human-in-the-loop approvals · CI eval gate with LLM-as-judge · OpenTelemetry, Prometheus, Grafana |
| [**fraudguard**](https://github.com/Rajdeep-Nayak/CreditCard-Fraud-detection) | Credit-card fraud detection built like a product ([live demo](https://creditcard-fraud-detection-7jjggtjcmbbgr99ckpcbde.streamlit.app)) | LightGBM + Optuna, calibrated · **PR-AUC 0.79, 92 % precision** on an unseen time window · cost-based threshold · SHAP · drift monitoring · MLflow · FastAPI · Docker · CI |
| [**AI Research Agent**](https://github.com/Rajdeep-Nayak/AI-Research-agent) | Deep-research agent that writes cited reports | LangGraph `interrupt()` for clarifying questions and plan approval · parallel research per sub-question (`Send`) over local docs + web · reviewer loop for gaps · citations verified in code · FastAPI, Streamlit, CI |

### 🧰 Stack

- **LLMs & agents:** LangGraph, LangChain, MCP, RAG, pgvector, ChromaDB, LLM evals, vLLM, LoRA
- **Machine learning:** scikit-learn, XGBoost, LightGBM, TensorFlow/Keras, Optuna, SHAP, OpenCV, YOLOv7, LayoutLM
- **Data engineering:** PySpark, Apache Kafka, Delta Lake, ClickHouse, PostgreSQL, MinIO
- **Serving & ops:** FastAPI, Docker, MLflow, GitHub Actions, OpenTelemetry, Prometheus, Grafana, Streamlit
- **Languages:** Python, SQL, C++

### 🏆 Recognition

Top 15 of 20,900+ at FinArva AI Hackathon 2025 (GroMo × AWS) · Certificate of Excellence, Summer Analytics 2024 (IIT Guwahati)

### 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/rajdeep-nayak-iit/) · rajdeep25n@gmail.com
