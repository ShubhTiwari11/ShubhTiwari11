![Shubh Tiwari — Backend systems and applied AI](assets/workflow.svg)

I build backend services in Java and TypeScript. My projects explore how to recover interrupted work, handle competing requests and trace AI answers back to their sources.

**B.Tech CSE ’27 · PSIT Kanpur** · Open to software engineering and backend roles

[Portfolio](https://shubh-tiwari.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/shubhtiwari-ln/) · [LeetCode](https://leetcode.com/u/shubhtiwari_11/) · [Email](mailto:shubhtb2510@gmail.com)

## Selected projects

### [TaskFlow](https://github.com/ShubhTiwari11/TaskFlow) · Workflow orchestration

Java 21, Spring Boot and PostgreSQL. Workers claim independent tasks concurrently. If a worker stops renewing its lease, another worker can take over. In a [two-worker crash test](https://github.com/ShubhTiwari11/TaskFlow/blob/main/ENGINEERING_AUDIT.md), the survivor finished the interrupted task in **27.8 seconds** without repeating the other branch.

[Scheduler code](https://github.com/ShubhTiwari11/TaskFlow/blob/main/backend/src/main/java/io/taskflow/QueueStore.java) · [Latency benchmarks](https://github.com/ShubhTiwari11/TaskFlow/blob/main/BENCHMARKS.md) · [Workflow builder](https://github.com/ShubhTiwari11/TaskFlow/blob/main/docs/screenshots/builder.png)

### [StayBook](https://github.com/ShubhTiwari11/StayBook) · Hotel reservations

Node.js, Express, MongoDB and React. Each reservation claims one record per room per night. The [concurrency test](https://github.com/ShubhTiwari11/StayBook/blob/main/tests/api.test.js) sends **eight competing requests** for the same stay and expects one confirmation and seven conflicts.

[Booking logic](https://github.com/ShubhTiwari11/StayBook/blob/main/src/services/bookingService.js) · [API guide](https://github.com/ShubhTiwari11/StayBook/blob/main/docs/API.md) · [Live demo](https://staybook-a2jz.onrender.com/)

### [MeetEase](https://github.com/ShubhTiwari11/MeetEase) · Meeting transcription and search

TypeScript, Socket.IO, Whisper and LangChain.js. Ask a question about a meeting and follow the answer back to a timestamped quote. The retrieval code checks each citation against the retrieved transcript segments and rejects answers with no valid citations.

[Retrieval code](https://github.com/ShubhTiwari11/MeetEase/blob/main/backend/src/services/ai/rag.service.ts) · [Grounding tests](https://github.com/ShubhTiwari11/MeetEase/blob/main/backend/src/__tests__/rag.test.ts) · [Live demo](https://meetease-9mjh.onrender.com/)

## Open source

**[Project Reactor · PR #4570](https://github.com/reactor/reactor-core/pull/4570)** · Open pull request  
I traced a hang in `ParallelFlux.ordered()` to a failure on one parallel rail. My patch propagates the first error, cancels the remaining rails and adds regression tests for cancellation and backpressure.

**Hugging Face PEFT** · Two open bug reports with Python reproductions  
I reproduced [missing LoRA weights in saved checkpoints](https://github.com/huggingface/peft/issues/4401) when another adapter is named `weight` or `bias`, and [incorrect bias trainability](https://github.com/huggingface/peft/issues/4402) after switching adapters.

## Tools I use

- **Languages** · Java, TypeScript, JavaScript, Python, SQL
- **Services and data** · Spring Boot, Express, REST, PostgreSQL, MongoDB, Redis
- **Web and AI** · React, Socket.IO, LangChain.js, Gemini, Whisper
- **Testing and delivery** · JUnit 5, Testcontainers, Vitest, Playwright, Docker, GitHub Actions

**Odoo Hackathon** · I built [TransitOps](https://github.com/ShubhTiwari11/transitops-smart-transport-platform) to track vehicles, trips, maintenance and fuel expenses.

**Get in touch** · [shubhtb2510@gmail.com](mailto:shubhtb2510@gmail.com)
