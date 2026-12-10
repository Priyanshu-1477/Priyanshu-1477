# Priyanshu Raj

**Backend engineering · Distributed systems · Linux**

**CSE @ BIT Mesra · Class of 2028 · India**

**Learning through projects, from APIs to the systems behind them.**

[LinkedIn](https://www.linkedin.com/in/priyanshu-raj-a5538333b/) · [Email](mailto:prmahatha@gmail.com) · [Repositories](https://github.com/Priyanshu-1477?tab=repositories)

<a href="https://github.com/Priyanshu-1477/Distributed-Automations/blob/main/src/models/task.py">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/task-model-dark.svg" />
    <img src="assets/task-model-light.svg" width="720" alt="Task state and execution history. One task can have many execution attempts. Each attempt references its task by ID. Task ID and attempt number must be unique together." />
  </picture>
</a>

<sub>From Distributed Automation Platform · <a href="https://github.com/Priyanshu-1477/Distributed-Automations/blob/main/src/models/task.py">View the task models</a></sub>

## About

I'm **Priyanshu Raj**, a B.Tech CSE student at **Birla Institute of Technology, Mesra**, graduating in **2028**. I enjoy building backend applications and understanding how the systems behind them work.

My projects involve **APIs, background tasks, databases, and applied AI**. I use them to learn about service communication, task execution, data persistence, and debugging.

I'm particularly interested in **backend engineering, distributed systems, Linux, networking, cybersecurity, and AI/ML**. I prefer learning by implementing something, testing it, and working through the parts I don't understand yet.

<details>
<summary>Quick profile</summary>

```yaml
priyanshu:
  education: B.Tech CSE, BIT Mesra
  graduating: 2028
  operating_system: Zorin OS / Linux
  focus: backend engineering + distributed systems
  also_interested_in: networking, cybersecurity, AI/ML
  learning_style: build it → inspect it → understand it
  open_to: internships + project collaborations
```

</details>

## Current projects

### Backend Incident Investigator

**AI-assisted backend troubleshooting** · In progress

I'm building an agent to investigate backend failures by gathering evidence and deciding what to check next.

The intended workflow: inspect service health, read application logs, check configuration and connectivity, explain the likely cause with evidence, propose a fix, and verify recovery after an approved action. Tool calls and their outcomes should leave a visible execution trail.

**Planned demo:** identify an incorrect database hostname in an API configuration, distinguish it from a database outage, and verify the proposed correction.

`Python` `FastAPI` `Docker` `PostgreSQL` `LLM tool calling`

[**View repository →**](https://github.com/Priyanshu-1477/backend-incident-investigator)

### Distributed Automation Platform

**Distributed background task execution** · Ongoing build

An orchestrator–worker architecture with worker registration, heartbeat monitoring, and distributed task assignment. Celery and Redis handle asynchronous execution and retries; PostgreSQL keeps persistent state.

The project helps me understand worker coordination, task state, retries, and failure handling across multiple processes.

`FastAPI` `Celery` `Redis` `PostgreSQL` `Docker`

### Text-to-SQL

**Natural-language database queries** · Exploratory project

Exploring how natural-language questions can become SQL queries. I'm interested in the engineering around the model: schema context, query correctness, and how to evaluate whether the result actually answers the question.

**Current design question:** where to begin with a pretrained model, and when fine-tuning would be justified.

`NLP` `SQL` `LLMs` `Evaluation`

### KGGen News Pilot

**News extraction and knowledge-graph evaluation** · Research pilot

A news-to-knowledge-graph experiment investigating extraction, clustering, duplicate information, and their implications for question answering.

The pilot corpus contains **16 reviewed articles across three events**. Extraction and evaluation are ongoing.

`Python` `KGGen` `Knowledge graphs` `Deduplication` `QA evaluation`

[**More repositories ↗**](https://github.com/Priyanshu-1477?tab=repositories)

## Technologies

| Area | Technologies |
| :--- | :--- |
| Languages | Python · C · C++ · JavaScript · TypeScript |
| Backend & APIs | FastAPI · Django · Flask · Node.js · Express · REST |
| State & background work | PostgreSQL · MongoDB · Redis · Celery |
| Systems & workflow | Linux · Docker · Git · shell scripting |
| AI, retrieval & vision | BGE-M3 · FAISS · OpenCV · model training & evaluation |
| Interfaces | React · JavaScript · TypeScript |

## Currently learning

- **Distributed systems:** task ownership, retries, worker health, and failure recovery.
- **Linux & networking:** processes, sockets, service communication, and what the OS is doing underneath.
- **Backend infrastructure:** database behavior, caching, concurrency, and observability.
- **Agentic AI:** tool selection, evidence gathering, and checking whether an action actually helped.

## Get in touch

I'm open to **internships in backend engineering, infrastructure, and developer tools**, as well as collaborations on systems and applied AI projects.

Feel free to reach out about a project, an opportunity, or a shared technical interest.

[Email](mailto:prmahatha@gmail.com) · [LinkedIn](https://www.linkedin.com/in/priyanshu-raj-a5538333b/)
