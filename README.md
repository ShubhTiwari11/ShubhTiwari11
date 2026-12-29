![Shubh Tiwari — Backend systems and applied AI](assets/workflow.svg)

I build backend services in **Java and TypeScript**. My projects explore how to recover interrupted work, handle competing requests and trace AI answers back to their sources.

**B.Tech CSE ’27 · PSIT Kanpur** · Open to software engineering and backend roles

[![Portfolio](assets/stack/portfolio.svg)](https://shubh-tiwari.vercel.app/) [![LinkedIn](assets/stack/linkedin.svg)](https://www.linkedin.com/in/shubhtiwari-ln/) [![LeetCode](assets/stack/leetcode.svg)](https://leetcode.com/u/shubhtiwari_11/) [![Email](assets/stack/gmail.svg)](mailto:shubhtb2510@gmail.com)

## 🛠️ Tech stack

**Languages & data**  
![Java](assets/stack/java.svg) ![TypeScript](assets/stack/typescript.svg) ![JavaScript](assets/stack/javascript.svg) ![Python](assets/stack/python.svg) ![PostgreSQL](assets/stack/postgresql.svg) ![MongoDB](assets/stack/mongodb.svg) ![Redis](assets/stack/redis.svg)

**Backend & web**  
![Spring Boot](assets/stack/springboot.svg) ![Node.js](assets/stack/nodejs.svg) ![Express](assets/stack/express.svg) ![Socket.IO](assets/stack/socketdotio.svg) ![React](assets/stack/react.svg) ![Tailwind](assets/stack/tailwindcss.svg) ![Vite](assets/stack/vitejs.svg)

**Applied AI**  
![LangChain.js](assets/stack/langchain.svg) ![Gemini](assets/stack/googlegemini.svg) ![Whisper](assets/stack/whisper.svg) ![RAG](assets/stack/rag.svg)

**Testing & delivery**  
![JUnit 5](assets/stack/junit.svg) ![Vitest](assets/stack/vitest.svg) ![Playwright](assets/stack/playwright.svg) ![Docker](assets/stack/docker.svg) ![GitHub Actions](assets/stack/githubactions.svg) ![Git](assets/stack/git.svg)

## 🚀 Selected projects

| [**TaskFlow**](https://github.com/ShubhTiwari11/TaskFlow) | [**StayBook**](https://github.com/ShubhTiwari11/StayBook) | [**MeetEase**](https://github.com/ShubhTiwari11/MeetEase) |
| :--- | :--- | :--- |
| [![TaskFlow workflow dashboard](https://raw.githubusercontent.com/ShubhTiwari11/TaskFlow/main/docs/screenshots/dashboard.png)](https://github.com/ShubhTiwari11/TaskFlow) | [![StayBook booking form](https://raw.githubusercontent.com/ShubhTiwari11/StayBook/main/docs/screenshots/home.jpg)](https://github.com/ShubhTiwari11/StayBook) | [![MeetEase live transcript](https://raw.githubusercontent.com/ShubhTiwari11/MeetEase/main/docs/screenshots/live-recording-transcription.png)](https://github.com/ShubhTiwari11/MeetEase) |
| Java workflow engine with parallel execution and worker recovery. | Hotel reservations with a unique claim for each room and night. | Live transcription and meeting Q&A with timestamped citations. |
| [Scheduler](https://github.com/ShubhTiwari11/TaskFlow/blob/main/backend/src/main/java/io/taskflow/QueueStore.java) · [Benchmarks](https://github.com/ShubhTiwari11/TaskFlow/blob/main/BENCHMARKS.md) | [Booking logic](https://github.com/ShubhTiwari11/StayBook/blob/main/src/services/bookingService.js) · [Demo](https://staybook-a2jz.onrender.com/) | [Retrieval](https://github.com/ShubhTiwari11/MeetEase/blob/main/backend/src/services/ai/rag.service.ts) · [Demo](https://meetease-9mjh.onrender.com/) |

### What I tested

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
