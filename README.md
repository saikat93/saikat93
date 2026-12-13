# Saikat Das

**Technical Lead at TAO Digital Solutions** · Backend engineering & AI platforms · [LinkedIn](https://www.linkedin.com/in/saikat-das-74386398/)

I’ve spent 10+ years building backend systems for real-time trading, digital subscriptions, and enterprise software. My current focus is AI infrastructure. I build the services that decide who can use a model, how much a request can cost, and how teams can understand what happened afterward.

## AI engineering at Fronis

Fronis helps organizations manage how their applications use large language models. My work spans the path from an incoming request to the usage report a team sees.

- **Model gateway.** I added streaming support for OpenAI and Anthropic and extended support for Gemini and Amazon Bedrock, including media inputs and tool calls.
- **Access and spending controls.** I built budget checks across organizations, teams, workflows, and users. The gateway reserves estimated costs before a model call and reconciles them with actual usage afterward.
- **Semantic caching.** I optimized how the gateway retrieves a previous answer when a similar request qualifies for reuse, avoiding another model call.
- **Usage analytics.** I added prompt classification, tool-call tracking, and conversational analytics so teams can investigate questions like *Which workflows used the most tokens this week?* Results respect each user’s access permissions.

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
