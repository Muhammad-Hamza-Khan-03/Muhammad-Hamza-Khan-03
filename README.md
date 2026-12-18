# Muhammad Hamza Khan, Full Stack AI Engineer in Lahore, Pakistan

<img src="assets/banner.jpg" width="100%" alt="A tired shop owner looks at a big knot of coloured threads while two hands offer a small light that turns the threads into a string of glowing lamps">

Maybe your AI chatbot tells customers the wrong price. Maybe people lose their request the moment they sign up. Maybe you have an idea and want someone to build it with care. If any of these sounds like your day, you are in the right place. Below are five answers you can use right now, and 17 public projects you can open and learn from.

I am Hamza. I build web applications, AI chatbots and automations that connect to the software people already use. If I have been through your problem, I will gladly share what fixed it. If I have not, I will tell you so, because your time matters more than my guess.

**[See my portfolio](https://muhammadhamzakhan.vercel.app/)** · **[Message me on LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/)** · Open to full time roles and freelance projects, remote from Pakistan (UTC+5)

## Answers to five common problems

<img src="assets/price-tag.png" align="right" width="150" alt="A clay teapot on a shop shelf with a price tag tied to it by a coloured thread">

### How do I stop an AI chatbot from giving wrong prices?

Do not let the AI do the calculation. In [Pilgrim AI](https://github.com/Muhammad-Hamza-Khan-03/pilgrim-ai), ordinary code works out every hotel price from a rate table, so the AI never makes up a number. When it cannot find enough proof for an answer, it says it does not know. An honest "I do not know" is kinder to a customer than a wrong price.

<br clear="right">

<img src="assets/pilgrim-ai-demo.gif" width="100%" alt="Pilgrim AI lists three hotels with prices and sources, then is asked if it flies to Mars and says it will not guess">

*The real demo, running with invented hotels. Watch what it does when someone asks about Mars.*

<img src="assets/open-door.png" align="right" width="150" alt="The shop owner walks through an open door holding a parcel tied with the same thread">

### Why do I lose customers at sign up?

Check whether their request survives the sign up. On a services marketplace my team worked on, guests could describe a job in the chat and then lose it when they created an account. We carried the job into the new account and showed a clear confirmation in the conversation. [Read the case study](https://muhammadhamzakhan.vercel.app/projects/craftsman-services-platform/)

<br clear="right">

<img src="assets/two-copies.png" align="right" width="150" alt="A magnifying glass over two balls of thread that look exactly the same">

### Can I trust an AI model that claims 98% accuracy?

Ask how it was tested. My university team scored 97.8% at [predicting which customers would leave an online store](https://github.com/Muhammad-Hamza-Khan-03/ecommerce-company-customer-churn-prediction). The score was too good, because near copies of the training data had slipped into the test. Split your data first, then balance only the training part. The number will drop, and you will finally be able to believe it.

<br clear="right">

<img src="assets/ready-parcels.png" align="right" width="150" alt="Wrapped parcels waiting ready on a shelf">

### How do I make a slow app faster?

Save the answers people ask for again and again. In [NexusDrive](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive), which predicts delivery times, a repeated request came back in 2.5 milliseconds instead of 19 when I measured it on my own computer.

<br clear="right">

<img src="assets/second-lamp.png" align="right" width="150" alt="Two lamps joined by a thread, one dark and one glowing">

### What happens when my AI service goes down?

Keep a second one ready. My [YouTube to Discord](https://github.com/Muhammad-Hamza-Khan-03/youtube_to_discord) tool asks Groq first and moves to Gemini if Groq fails. It is scheduled every six hours, and only drafts that pass every check reach a person for review.

<br clear="right">

## Where these lessons come from

* **Metaviz AI**, Lead Developer and Full Stack AI Engineer, January 2026 to today. People using a real estate platform needed to trust how much AI use they had left. I helped make the number in the chat match the billing record, even while a reply was still arriving. [Read the case study](https://muhammadhamzakhan.vercel.app/projects/real-estate-platform/)
* **Haramain Travels**, AI Workflow Engineer, August to October 2025. People planning Umrah had questions, and the chatbot I built matched them to existing travel packages. It ran on n8n, OpenAI and PostgreSQL on AWS EC2.
* **Hazen.ai**, Machine Learning and AI Engineer Intern, June to August 2025. I worked on a traffic analysis workflow where several AI agents share the job, and connected it to OpenAI, Groq and Gemini.
* **FAST NUCES**, BS in Data Science. The study material I collected there is shared at the end of this page.

## Projects you can open and learn from

Each project page explains the problem, how it works, how to run it and what it cannot do yet.

<a href="https://github.com/Muhammad-Hamza-Khan-03/nexusdrive"><img src="https://raw.githubusercontent.com/Muhammad-Hamza-Khan-03/nexusdrive/HEAD/docs/media/nexusdrive-demo-preview.gif" width="100%" alt="NexusDrive estimates the delivery time between two areas of Lahore and shows whether the delivery may be late"></a>

*NexusDrive at work. Pick two places and it estimates the delivery. The Lahore routes are examples.*

| Project | What it does for people | Built with |
|---|---|---|
| [Pilgrim AI](https://github.com/Muhammad-Hamza-Khan-03/pilgrim-ai) | Helps travel websites answer visitors, suggest hotel stays and pass the chosen one to a person on WhatsApp. You can run the demo and all 646 tests on your own computer. Live AI models and the online release come next. | TypeScript, Hono, Vitest |
| [Elegance Shawls](https://github.com/Muhammad-Hamza-Khan-03/elegance-shawls) | A shawl store with search in more than one language and order requests sent through WhatsApp | Next.js, FastAPI, PostgreSQL, pgvector, Redis, Docker |
| [Dashboard Dynamic](https://github.com/Muhammad-Hamza-Khan-03/dashboard_dynamic) | Upload any of 13 file types, clean the data, drag charts into a dashboard and ask questions in plain English | Next.js, Flask, SQLite, React Flow |
| [AI Research Assistant](https://github.com/Muhammad-Hamza-Khan-03/ai_research_assistant-micro-orchestrator) | Searches the web on a topic, writes a short summary and compares new text with past research | FastAPI, LangChain, LangGraph, PostgreSQL, MongoDB, Redis |
| [NexusDrive](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive) | Estimates how long a delivery will take and whether it may be late | LightGBM, scikit-learn, FastAPI, Redis, MLflow |
| [YouTube to Discord](https://github.com/Muhammad-Hamza-Khan-03/youtube_to_discord) | Finds the useful ideas in new videos and writes post drafts for review | Python, LangGraph, Groq, Gemini, SQLite |

<details>
<summary><b>See the other 11 projects</b></summary>

| Project | What it does | Built with |
|---|---|---|
| [StoryForge](https://github.com/Muhammad-Hamza-Khan-03/telling_creative_stories) | Write stories with many possible paths while AI suggests where the plot could go | Next.js, React Flow, Tiptap, FastAPI, Groq |
| [Quill](https://github.com/Muhammad-Hamza-Khan-03/quill-web) with its [admin panel](https://github.com/Muhammad-Hamza-Khan-03/quill-panel) and [API](https://github.com/Muhammad-Hamza-Khan-03/quill-store) | An online store that uses AI to collect product details from web pages | Next.js, FastAPI, MongoDB, Redis, Crawl4AI |
| [LearnBridge](https://github.com/Muhammad-Hamza-Khan-03/learn-bridge) | Book a tutor, chat and join video lessons (team project) | MongoDB, Express, React, Node.js, Socket.IO, 100ms |
| [Tutor and student app](https://github.com/Muhammad-Hamza-Khan-03/mern_tutor_student_app) | Live chat and separate dashboards for tutors and students | MongoDB, Express, React, Node.js, Socket.IO |
| [NexusDrive web](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive-web-frontend) | The screen for NexusDrive, with live weather | React, TypeScript, Vite, Tailwind CSS |
| [NexusDrive data pipeline](https://github.com/Muhammad-Hamza-Khan-03/nexusdrive-etl-pipeline-airflow) | Cleans delivery and weather data and stores it | Apache Airflow, pandas, MinIO, Docker |
| [Customer churn prediction](https://github.com/Muhammad-Hamza-Khan-03/ecommerce-company-customer-churn-prediction) | Shows which customers may leave and why (university team project) | scikit-learn, XGBoost, SHAP, LIME |
| [Medical question answering](https://github.com/Muhammad-Hamza-Khan-03/chatbot-for-medical-chekup-assisstance) | Compares three language models on medical questions (university project, not medical advice) | Python, Hugging Face Transformers |
| [Spotify Sentimeter](https://github.com/Muhammad-Hamza-Khan-03/spotifysentimeter) | Reads the mood of songs in a playlist from their lyrics | Python, Spotify API, Keras, scikit-learn |
| [Airbnb review sentiment](https://github.com/Muhammad-Hamza-Khan-03/airbnb-sentiment-driven-revenue-optimization) | Tells happy guest reviews from unhappy ones (university project) | Python, NLTK, scikit-learn |
| [Internet speed check](https://github.com/Muhammad-Hamza-Khan-03/speed-check-streamlit) | Tests your internet speed | Python, Streamlit, Plotly |

</details>

I am also exploring voice agents and Web3. Those are early prototypes, so I keep them separate from the work above.

## Tools I use

| When you need | I work with |
|---|---|
| A website or web app | TypeScript, JavaScript, React, Next.js, Tailwind CSS, Zustand, Redux Toolkit |
| The system behind it | Python, FastAPI, Flask, Node.js, Express, REST APIs, Socket.IO, Pydantic, SQLAlchemy, Alembic |
| An AI chatbot or AI agent | OpenAI, Gemini, Groq, LangChain, LangGraph, tool calling, prompt engineering, Hugging Face Transformers, and retrieval augmented generation (RAG), which lets AI answer from your own documents |
| Repeated work done for you | n8n, GitHub Actions, Discord and WhatsApp integrations |
| Predictions from your data | scikit-learn, XGBoost, LightGBM, TensorFlow, Keras, pandas, NumPy, SHAP, LIME, MLflow |
| A safe home for your data | PostgreSQL, pgvector, MongoDB, SQLite, Redis, Apache Airflow, MinIO, Amazon S3 |
| Testing and going live | Docker, Docker Compose, Linux, Git, AWS EC2, Cloudflare, Vercel, pytest, Vitest, Playwright |

## Let us connect and build

* **You have a project in mind.** Tell me what you have today, what keeps going wrong and what a good result looks like. I will tell you honestly whether I can help. [Write to me through my portfolio](https://muhammadhamzakhan.vercel.app/)
* **You are hiring.** My resume is on [my portfolio](https://muhammadhamzakhan.vercel.app/), and every project above is open for you to check for yourself.
* **You are a developer.** Take any idea here that helps you. If you are stuck on something I have already been through, [write to me](https://www.linkedin.com/in/muhammadhamzakhan/) and I will share what worked.
* **You are a student.** My [FAST NUCES study material](https://github.com/Muhammad-Hamza-Khan-03/academics) has notes, labs, assignments and past papers from semesters 4 to 8. I hope it makes your exam week lighter.
