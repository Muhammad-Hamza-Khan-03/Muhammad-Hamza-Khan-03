# Muhammad Hamza Khan: Full-Stack AI Engineer (Python, FastAPI, Next.js, LLM Integrations)

I'm a Full-Stack AI Engineer in Lahore, Pakistan, with a BS in Data Science from FAST-NUCES. I build Python and TypeScript web applications, backend APIs, AI assistants and workflow automations that plug into existing software. Day to day I work with FastAPI, React, Next.js, PostgreSQL and n8n.

[Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · Open to full-time roles and freelance projects

## Skills

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, Flask, Node.js, Express, REST APIs, Socket.IO, Pydantic, SQLAlchemy, Alembic |
| Frontend | TypeScript, JavaScript, React, Next.js, Tailwind CSS, Zustand, Redux Toolkit |
| AI and LLM | OpenAI, Groq, Gemini, LangChain, LangGraph, RAG, embeddings, pgvector, prompt engineering, tool calling, Hugging Face Transformers |
| Machine learning | scikit-learn, XGBoost, LightGBM, pandas, NumPy, SHAP, LIME, MLflow, TensorFlow/Keras |
| Data and databases | PostgreSQL, MongoDB, SQLite, Redis, Apache Airflow, MinIO, Amazon S3, ETL pipelines |
| Automation | n8n, GitHub Actions cron jobs, Discord and WhatsApp integrations |
| DevOps and testing | Docker, Docker Compose, Linux, Git, GitHub Actions CI, AWS EC2, Cloudflare, Vercel, pytest, Vitest, Playwright |

## Work examples

- **Requests and account handoffs.** I contributed to a services marketplace that carries a request from a guest conversation into the customer's account. [Case study](https://muhammadhamzakhan.vercel.app/projects/craftsman-services-platform/)
- **AI usage and billing.** I helped align the allowance shown in a chat with what the billing system recorded and tested streamed replies at the usage limit. [Case study](https://muhammadhamzakhan.vercel.app/projects/real-estate-platform/)
- **Travel recommendations.** I built an Umrah chatbot that used n8n, OpenAI and PostgreSQL to match questions to existing packages, deployed on AWS EC2. This customer-used workflow is separate from the `pilgrim-ai` codebase below.

## Public projects

Each repository README explains the problem, architecture (with a diagram), stack, how to run it and its known limits.

### AI applications and agents

| Project | What it is | Stack |
|---|---|---|
| [Pilgrim AI](https://github.com/Muhammad-Hamza-Khan-03/pilgrim-ai) | Travel-assistant platform: slot collection, deterministic hotel recommendations, evidence retrieval and answer composition kept separate; 646 tests | TypeScript, pnpm monorepo, Vitest |
| [YouTube to Discord](https://github.com/Muhammad-Hamza-Khan-03/youtube_to_discord) | LangGraph agent that scores YouTube transcripts and writes Discord posts, run on a GitHub Actions schedule | Python, LangGraph, Groq, Gemini, SQLite |
| [AI Research Assistant](https://github.com/Muhammad-Hamza-Khan-03/ai_research_assistant-micro-orchestrator) | Web research and RAG-style text analysis API with a LangChain chain and a LangGraph workflow | FastAPI, LangChain, LangGraph, Tavily, PostgreSQL, MongoDB, Redis, S3 |
| [Dashboard Dynamic](https://github.com/Muhammad-Hamza-Khan-03/dashboard_dynamic) | Upload data, clean it, build drag-and-drop dashboards and ask an AI about it | Next.js, Flask, SQLite, React Flow |
| [StoryForge](https://github.com/Muhammad-Hamza-Khan-03/telling_creative_stories) | Branching story editor where an LLM suggests plot directions | Next.js, React Flow, Tiptap, FastAPI, Groq |
| [Medical QA chatbot](https://github.com/Muhammad-Hamza-Khan-03/chatbot-for-medical-chekup-assisstance) | Extractive question answering on MedQuAD with fine-tuned transformers (academic) | Python, Hugging Face Transformers |

### Machine learning and data engineering

| Project | What it is | Stack |
|---|---|---|
| [NexusDrive](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive) | Delivery-time (ETA) prediction served through an API with Redis caching | scikit-learn, LightGBM, FastAPI, Redis, MLflow |
| [NexusDrive ETL](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive-etl-pipeline-airflow) | Airflow DAG that cleans delivery and weather data and writes it to MinIO | Apache Airflow, pandas, MinIO, Docker |
| [E-commerce churn](https://github.com/Muhammad-Hamza-Khan-03/ecommerce-company-customer-churn-prediction) | Customer churn classifiers with SHAP and LIME explanations (academic team project) | scikit-learn, XGBoost, SHAP, LIME |
| [Spotify Sentimeter](https://github.com/Muhammad-Hamza-Khan-03/spotifysentimeter) | Sentiment of song lyrics from Spotify playlists, labelled with VADER, classified with TF-IDF models | Python, Spotify API, Keras, scikit-learn |
| [Airbnb sentiment](https://github.com/Muhammad-Hamza-Khan-03/airbnb-sentiment-driven-revenue-optimization) | Airbnb review sentiment classification: base models vs ensembles (academic) | Python, NLTK, scikit-learn |

### Web applications

| Project | What it is | Stack |
|---|---|---|
| [Elegance Shawls](https://github.com/Muhammad-Hamza-Khan-03/elegance-shawls) | E-commerce storefront with WhatsApp ordering, admin RBAC and audit log, multilingual search | Next.js 16, FastAPI, PostgreSQL, pgvector, Redis, Docker |
| [Quill](https://github.com/Muhammad-Hamza-Khan-03/quill-web) ([panel](https://github.com/Muhammad-Hamza-Khan-03/quill-panel), [API](https://github.com/Muhammad-Hamza-Khan-03/quill-store)) | Storefront, admin panel and API with an LLM product scraper | Next.js, FastAPI, MongoDB, Redis, Crawl4AI |
| [LearnBridge](https://github.com/Muhammad-Hamza-Khan-03/learn-bridge) | Tutoring platform with booking, real-time chat and video sessions (team project) | MERN, Socket.IO, Redux Toolkit, 100ms |
| [MERN tutor app](https://github.com/Muhammad-Hamza-Khan-03/mern_tutor_student_app) | Tutoring platform with real-time chat and role-based dashboards | MERN, Socket.IO, Redux Toolkit |
| [NexusDrive web](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive-web-frontend) | Dashboard for the NexusDrive ETA model with live weather | React 19, TypeScript, Vite, Tailwind |
| [Speed check](https://github.com/Muhammad-Hamza-Khan-03/speed-check-streamlit) | Internet speed test app | Python, Streamlit, Plotly |

I also explore voice-agent and Web3 prototypes. Those are separate from the work above.

## Study material

[FAST-NUCES coursework](https://github.com/Muhammad-Hamza-Khan-03/academics): labs, assignments and past papers from my BS in Data Science, for other students.

## Work with me

Lets connect and build!
