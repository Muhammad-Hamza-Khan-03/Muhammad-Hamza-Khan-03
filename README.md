# Muhammad Hamza Khan

I’m a Full-Stack AI Engineer in Lahore, Pakistan. I build Python and TypeScript applications, backend APIs and AI integrations that work with existing software. My day-to-day tools include FastAPI, React, Next.js, PostgreSQL and n8n.

[Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/)

## Work examples

- **Requests and account handoffs.** I contributed to a services marketplace that carries a request from a guest conversation into the customer’s account. [Case study](https://muhammadhamzakhan.vercel.app/projects/craftsman-services-platform/)
- **AI usage and billing.** I helped align the allowance shown in a chat with what the billing system recorded and tested streamed replies at the usage limit. [Case study](https://muhammadhamzakhan.vercel.app/projects/real-estate-platform/)
- **Travel recommendations.** I built an Umrah chatbot that used n8n, OpenAI and PostgreSQL to match questions to existing packages. This customer-used workflow is distinct from the separate `pilgrim-ai` codebase below.

## Public code

- [Pilgrim AI](https://github.com/Muhammad-Hamza-Khan-03/pilgrim-ai) is a TypeScript travel-assistant project. Its engine separates slot collection and deterministic hotel recommendations from retrieved evidence and answer composition.
- [NexusDrive](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive) serves scikit-learn and tree-based delivery models through FastAPI, validates inputs with Pydantic and caches repeated inference with Redis. The [Airflow pipeline](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive-ETL-pipeline-Airflow) is a separate project component for normalizing delivery and weather data and writing a combined dataset to MinIO.
- [YouTube to Discord](https://github.com/Muhammad-Hamza-Khan-03/youtube_to_discord) uses LangGraph to turn transcripts into structured drafts. It has a dry-run mode, SQLite persistence and Prometheus instrumentation in the repository.
- [Dashboard Dynamic](https://github.com/Muhammad-Hamza-Khan-03/dashboard_dynamic) is a Next.js and Flask prototype for dataset analysis, SQLite persistence and interactive dashboard composition. It uses the separate [InsightAI toolkit](https://github.com/LeoRigasaki/InSightAI), to which I contributed [repository configuration](https://github.com/LeoRigasaki/InSightAI/commit/394d79a599cc1cc3f6f9de8eeabf0b657d8bf901).
- [Elegance Shawls](https://github.com/Muhammad-Hamza-Khan-03/Elegance-Shawls) is a personal Next.js and FastAPI storefront with a PostgreSQL catalogue and a WhatsApp enquiry handoff.
- [E-commerce churn](https://github.com/Muhammad-Hamza-Khan-03/Ecommerce-Company-Customer-Churn-Prediction) is an academic team project comparing classifiers and explainability approaches such as XGBoost, Random Forest, SHAP and LIME.

I also explore voice-agent and Web3 prototypes. Those are separate from the production work above.

## Deployment and testing notes

For deployment and reproducible development I work with Linux, Git and Docker. I use GitHub Actions for CI and Dependabot for dependency updates where configured. The travel recommendations workflow was deployed to AWS EC2. The portfolio’s sitemap was submitted through Google Search Console; submission is not an indexing guarantee.

[Agent tool-call regression tests](https://gist.github.com/Muhammad-Hamza-Khan-03/d285542c363eca6dc1ac461a4caaa99b): a runnable JavaScript example checks that replies are matched by call ID when calls share a tool name and finish out of order. It uses local fixture data and does not call an API.

Tell me which system you want to connect, what happens now and where it breaks. If you’re hiring, the portfolio links to my résumé and case studies.
