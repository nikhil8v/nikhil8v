# Nikhil

I build Python applications around data, APIs and language models. I am looking for an **entry-level Python developer
role** in backend, data or applied AI, in India.

My projects follow one idea: when data or a model might be wrong, the software should catch it in code, show the
evidence, or ask a person.

## Featured projects

### [Invoice checker](https://github.com/nikhil8v/invoice-checker)

Reads a supplier's GST invoice, compares it with what a small shop ordered, and sends anything doubtful to a person.

- Gemini only copies the printed values. Eleven checks in plain Python do every comparison, using exact decimals.
- PostgreSQL stores the data, runs the job queue and keeps an audit log that refuses edits.
- 203 automated tests. All sample invoices are synthetic.

`Python` `FastAPI` `PostgreSQL` `Streamlit` `Gemini API` `Docker`

### [Policy document assistant](https://github.com/nikhil8v/policy_document_assistant)

Answers questions about Indian government insurance and pension schemes, with the exact page and quote behind each answer.

- Merges vector search and word search in PostgreSQL, without LangChain or LlamaIndex.
- Checks every quote against the source text, and refuses when the documents do not cover the question.

`Python` `FastAPI` `pgvector` `Streamlit` `Gemini API` `Docker`

### [GitHub tech trends](https://github.com/nikhil8v/TechTrends)

A data pipeline and dashboard showing which languages and developer tools are gaining GitHub stars fastest.

- Loaded 771,683 rows of star history from 1,923 repositories in one local run.
- Checks the data before publishing, so a bad run leaves the previous results in place.

`Python` `SQL` `DuckDB` `Streamlit` `Terraform` `GitHub Actions`

None of these is deployed yet. Each one has a demo that runs on your own computer without an API key.

## Technical skills

| Area | Used in the projects above |
|---|---|
| Languages | Python, SQL |
| Backend | FastAPI, Pydantic, REST APIs, background jobs |
| Data | PostgreSQL, pgvector, DuckDB, pandas |
| Applied AI | Gemini API, retrieval with citations, structured output, evaluation sets |
| Web pages | Streamlit, Altair |
| Testing and tooling | pytest, Ruff, uv, Git, GitHub Actions, Docker |
| Cloud | Terraform and BigQuery code, validated but not yet deployed |

## Next

- Score the two AI projects on their unused test sets and publish the results.
- Deploy one project with a public link.

## Links

- Portfolio: [nikhil8v.github.io](https://nikhil8v.github.io)
- LinkedIn: [linkedin.com/in/nikhilv8](https://www.linkedin.com/in/nikhilv8/)
