<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="GET /kirat returns 200 OK. Kirat, Senior Software Engineer: backend, search and applied AI. Delhi, India." src="assets/hero-light.svg" width="100%">
</picture>

I build backend systems and put AI to work inside them: search, recommendations, document pipelines and LLM features. Right now I lead a development team at Antino Labs.

## Work I've done

| Project | What I worked on |
|---|---|
| **Ministry of Defence (India) application**<br>Antino Labs, 2026 to now | Leading the development team: setting technical direction and how features get built |
| **OTTPlay**<br>HTLabs | Backend for search and recommendations on a streaming platform |
| **HT Archive**<br>HTLabs | GPT-based digitisation and tagging of newspaper archives |
| **Django apps**<br>Kiwitech | A social media API with posts, stories and live chat, and an employee attendance portal |

## The trace so far

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/trace-dark.svg">
  <img alt="Career timeline: B.Tech Mechanical Engineering at MIET Meerut 2017 to 2021, Trainee at Kiwitech from November 2022, Software Engineer at HTLabs from July 2023, Senior Software Engineer at Antino Labs since May 2026." src="assets/trace-light.svg" width="100%">
</picture>

## Skills

| Area | Tools |
|---|---|
| **Languages** | Python, JavaScript |
| **Backend** | FastAPI, Django, Django REST Framework, Node.js, Express |
| **AI** | LangChain, RAG, agents, GPT-based pipelines |
| **Search and data** | Elasticsearch, MongoDB, Redis, Airflow |
| **Cloud** | AWS |

## Building now

**Engram**, a memory engine for AI agents, so they can remember things between conversations. It is still in development.

## Beat the backend

Five questions. Pick an answer before you open it.

<details>
<summary><b>1.</b> A popular cache key expires and 5,000 requests hit the database at once. What is this called?</summary>
<br>

**A cache stampede.** Let one request rebuild the value while the others wait or get the stale copy. Adding random jitter to expiry times also helps.
</details>

<details>
<summary><b>2.</b> A payment request times out, so the client retries. How do you avoid charging twice?</summary>
<br>

**Use an idempotency key.** The client sends the same key on every retry, and the server returns the first result instead of charging again.
</details>

<details>
<summary><b>3.</b> An endpoint lists 50 posts and runs 51 queries. What went wrong?</summary>
<br>

**The N+1 query problem.** One query loads the list, then one more runs for each post. In Django, reach for <code>select_related</code> or <code>prefetch_related</code>.
</details>

<details>
<summary><b>4.</b> Your RAG bot answers confidently and wrongly. Where do you look first?</summary>
<br>

**Retrieval.** Check whether the right passage reached the model at all before you touch the prompt.
</details>

<details>
<summary><b>5.</b> Page 10,000 of your results is painfully slow with <code>OFFSET</code>. What do you use instead?</summary>
<br>

**Keyset (cursor) pagination.** Continue from the last row you saw, so the database doesn't have to walk past everything before it.
</details>

**Score:** 5 is staff engineer energy. 3 or 4 means you're on call this weekend. 0 to 2, have you tried turning it off and on again?

<details>
<summary>🚫 Do not open: production logs</summary>

```text
02:47:11 WARN  coffee.level below threshold
02:47:12 INFO  retrying with exponential backoff
02:47:58 ERROR worked on my machine
02:48:03 INFO  added one print statement
02:48:04 INFO  bug no longer reproducible
02:48:05 INFO  removed print statement
02:48:06 ERROR bug is back
```

</details>
