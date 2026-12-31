![Shubh Tiwari — Backend systems and applied AI](assets/workflow.svg)

I build backend services in **Java, Python and TypeScript**. My work focuses on concurrency, fault recovery in distributed systems and evaluating AI applications.

**B.Tech CSE ’27 · PSIT Kanpur** · Open to software engineering and backend roles

[![Portfolio](assets/stack/portfolio.svg)](https://shubh-tiwari.vercel.app/) [![LinkedIn](assets/stack/linkedin.svg)](https://www.linkedin.com/in/shubhtiwari-ln/) [![LeetCode](assets/stack/leetcode.svg)](https://leetcode.com/u/shubhtiwari_11/) [![Email](assets/stack/gmail.svg)](mailto:shubhtb2510@gmail.com)

## 🛠️ Tech stack

**Languages**  
![Java](assets/stack/java.svg) ![Python](assets/stack/python.svg) ![TypeScript](assets/stack/typescript.svg) ![JavaScript](assets/stack/javascript.svg)

**Backend & web**  
![Spring Boot](assets/stack/springboot.svg) ![FastAPI](assets/stack/fastapi.svg) ![Node.js](assets/stack/nodejs.svg) ![Express](assets/stack/express.svg) ![Socket.IO](assets/stack/socketdotio.svg) ![React](assets/stack/react.svg) ![Tailwind](assets/stack/tailwindcss.svg) ![Vite](assets/stack/vitejs.svg)

**Databases & messaging**  
![PostgreSQL](assets/stack/postgresql.svg) ![MySQL](assets/stack/mysql.svg) ![MongoDB](assets/stack/mongodb.svg) ![Redis](assets/stack/redis.svg) ![pgvector](assets/stack/pgvector.svg) ![Kafka](assets/stack/apachekafka.svg) ![RabbitMQ](assets/stack/rabbitmq.svg)

**Machine learning & applied AI**  
![XGBoost](assets/stack/xgboost.svg) ![MLflow](assets/stack/mlflow.svg) ![LangChain.js](assets/stack/langchain.svg) ![Gemini](assets/stack/googlegemini.svg) ![Whisper](assets/stack/whisper.svg) ![RAG](assets/stack/rag.svg)

**Infrastructure & monitoring**  
![Docker](assets/stack/docker.svg) ![Kubernetes](assets/stack/kubernetes.svg) ![Prometheus](assets/stack/prometheus.svg) ![Grafana](assets/stack/grafana.svg)

**Testing & delivery**  
![JUnit 5](assets/stack/junit.svg) ![pytest](assets/stack/pytest.svg) ![Vitest](assets/stack/vitest.svg) ![Playwright](assets/stack/playwright.svg) ![GitHub Actions](assets/stack/githubactions.svg) ![Git](assets/stack/git.svg)

## 🚀 Selected projects

| [**SentinelAI**](https://github.com/ShubhTiwari11/SentinelAI) | [**TaskFlow**](https://github.com/ShubhTiwari11/TaskFlow) |
| :--- | :--- |
| [![SentinelAI incident dashboard showing a synthetic replay](https://raw.githubusercontent.com/ShubhTiwari11/SentinelAI/main/docs/screenshots/overview-1440.png)](https://github.com/ShubhTiwari11/SentinelAI) | [![TaskFlow workflow dashboard](https://raw.githubusercontent.com/ShubhTiwari11/TaskFlow/main/docs/screenshots/dashboard.png)](https://github.com/ShubhTiwari11/TaskFlow) |
| Ranks recent Kubernetes deployments to help engineers investigate incidents. | Java workflow engine with parallel execution and worker recovery. |
| [Architecture](https://github.com/ShubhTiwari11/SentinelAI#architecture-and-original-work) · [Evaluation](https://github.com/ShubhTiwari11/SentinelAI#evaluation) | [Scheduler](https://github.com/ShubhTiwari11/TaskFlow/blob/main/backend/src/main/java/io/taskflow/QueueStore.java) · [Benchmarks](https://github.com/ShubhTiwari11/TaskFlow/blob/main/BENCHMARKS.md) |

| [**MeetEase**](https://github.com/ShubhTiwari11/MeetEase) | [**StayBook**](https://github.com/ShubhTiwari11/StayBook) |
| :--- | :--- |
| [![MeetEase live transcript](https://raw.githubusercontent.com/ShubhTiwari11/MeetEase/main/docs/screenshots/live-recording-transcription.png)](https://github.com/ShubhTiwari11/MeetEase) | [![StayBook booking form](https://raw.githubusercontent.com/ShubhTiwari11/StayBook/main/docs/screenshots/home.jpg)](https://github.com/ShubhTiwari11/StayBook) |
| Live transcription and meeting Q&A with timestamped citations. | Hotel reservations with a unique claim for each room and night. |
| [Retrieval](https://github.com/ShubhTiwari11/MeetEase/blob/main/backend/src/services/ai/rag.service.ts) · [Demo](https://shubh-tiwari.vercel.app/meetease.html) | [Booking logic](https://github.com/ShubhTiwari11/StayBook/blob/main/src/services/bookingService.js) · [Demo](https://shubh-tiwari.vercel.app/staybook.html) |

### What I tested

- **SentinelAI** · In [12 controlled Kubernetes trials](https://github.com/ShubhTiwari11/SentinelAI#evaluation), XGBoost and a simple ownership rule both ranked the injected fault first. On 200 synthetic cases, XGBoost ranked the fault first in **68%** of cases.
- **TaskFlow** · In a [two-worker crash test](https://github.com/ShubhTiwari11/TaskFlow/blob/main/ENGINEERING_AUDIT.md), the surviving worker finished the interrupted task in **27.8 seconds** without repeating the other branch.
- **StayBook** · The [concurrency test](https://github.com/ShubhTiwari11/StayBook/blob/main/tests/api.test.js) sends **8 requests** for the same stay and expects **1 confirmation and 7 conflicts**. [API guide](https://github.com/ShubhTiwari11/StayBook/blob/main/docs/API.md)
- **MeetEase** · [Five retrieval tests](https://github.com/ShubhTiwari11/MeetEase/blob/main/backend/src/__tests__/rag.test.ts) cover index reuse, access control and how the service handles answers without valid citations.

<details>
<summary><strong>TaskFlow benchmark</strong> · How four executor slots cut mean latency by 73.72% in a local test</summary>

![Mean latency for four independent delays. One slot took 1,247.62 ms and four slots took 327.89 ms.](assets/latency.svg)

I ran four independent 240 ms delays on an Apple M1. Each configuration had five warm-ups and 30 measured runs. The four-slot executor could overlap the delays. Workflows with sequential dependencies have less room for parallelism.

[Method and results](https://github.com/ShubhTiwari11/TaskFlow/blob/main/BENCHMARKS.md) · [Raw samples](https://github.com/ShubhTiwari11/TaskFlow/blob/main/audit/samples.json) · [Workflow builder](https://github.com/ShubhTiwari11/TaskFlow/blob/main/docs/screenshots/builder.png)

</details>

## 🌐 Open source

| Project | My contribution | Status |
| :--- | :--- | :--- |
| **Project Reactor** | Proposed a fix for a hang in `ParallelFlux.ordered()` and added regression tests for error propagation and cancellation. | [Open PR #4570](https://github.com/reactor/reactor-core/pull/4570) |
| **Hugging Face PEFT** | Reproduced missing LoRA weights in checkpoints when another adapter is named `weight` or `bias`. | [Open issue #4401](https://github.com/huggingface/peft/issues/4401) |
| **Hugging Face PEFT** | Demonstrated that switching adapters can leave shared biases trainable under the wrong configuration. | [Open issue #4402](https://github.com/huggingface/peft/issues/4402) |

## 🏁 Odoo Hackathon

I built [TransitOps](https://github.com/ShubhTiwari11/transitops-smart-transport-platform) to track vehicles, trips, maintenance and fuel expenses.

---

**Get in touch** · [shubhtb2510@gmail.com](mailto:shubhtb2510@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shubhtiwari-ln/) · [Portfolio](https://shubh-tiwari.vercel.app/)
