# Saikat Das

**Technical Lead at TAO Digital Solutions** · Backend engineering & AI platforms · [LinkedIn](https://www.linkedin.com/in/saikat-das-74386398/)

I’ve spent 10+ years building backend systems for real-time trading, digital subscriptions, and enterprise software. My current focus is AI infrastructure. I build the services that decide who can use a model, how much a request can cost, and how teams can understand what happened afterward.

## AI infrastructure I’ve built

- Added streaming responses for OpenAI and Anthropic to a multi-provider gateway and extended Gemini and Amazon Bedrock integrations to handle media inputs and tool calls.
- Implemented budget controls for organizations, teams, workflows, and individual users. The gateway reserves the estimated cost before each model call and reconciles it with actual usage afterward.
- Optimized semantic cache lookups so similar requests can reuse an eligible answer and skip a model call.
- Built prompt classification, tool-call tracking, and a chat interface for usage analytics. Teams can ask *Which workflows used the most tokens this week?* and see results scoped to their permissions.

## Selected experience

| Role | Engineering work |
| --- | --- |
| **TAO Digital Solutions** · Technical Lead · 2024–present | For Condé Nast, I cut latency on critical database queries by **90%**, built subscription recovery and checkout flows, and integrated OpenAI for content summarization. |
| **Climate Connect Digital** · Team Lead · 2023–2024 | Led five engineers building services and real-time dashboards for trading, tracking, and retiring carbon credits. |
| **FYERS** · Technical Lead · 2021–2023 | Built live market data and trading features for a platform supporting **500,000+ concurrent users**, with WebSocket reconnection and data synchronization. |
| **In Time Tec** · Junior Software Engineer → Software Engineer · 2016–2021 | Worked on distributed services and search for enterprise asset management. Led a cross-functional team of **15+ engineers** on HP’s CARTOS platform. |

## Projects you can run locally

**[Ask questions about PDFs](https://github.com/saikat93/ML/tree/main/rag_system)**  
A retrieval-augmented generation pipeline that indexes documents in ChromaDB and uses Ollama to answer questions locally.

**[Sentiment analysis](https://github.com/saikat93/ML/tree/main/Sentiment%20AnalysisAI%20)**  
A Python classifier that finds similar examples using sentence embeddings and predicts sentiment by weighted vote. Try it from the command line or through FastAPI.

## Tools I work with

**Languages and frameworks** · Python, Django, FastAPI, TypeScript, Node.js, Go  
**Data and messaging** · PostgreSQL, Redis, MongoDB, OpenSearch, Kafka, RabbitMQ  
**Infrastructure** · AWS, Docker, Kubernetes, Terraform, GitHub Actions, Prometheus, Grafana
