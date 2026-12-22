---
role: "Full-Stack Engineer"
timeframe: "2022"
outcome: "A containerized full-stack app that ingests CSV data from an external API, processes it server-side, and presents it in a React interface — built end to end."
metaDescription: "A containerized full-stack app that downloads CSV files from an external API, cleans them on the server and shows them in a React interface."
---

## The challenge

Build a full-stack application that consumes CSV files from an external API, transforms the data, and makes it usable through a clean web interface — packaged so it runs the same way on any machine.

It's a deceptively complete brief: it touches data ingestion, a back-end processing layer, front-end state management, and a reproducible deployment story.

## My role

Sole engineer, responsible for the whole stack — API integration, processing logic, UI, and the Docker setup that ties it together.

## Approach

- **Back end (Node.js)** — downloaded each CSV from the external API, discarded malformed lines and failed downloads, and served the clean data as JSON, with an optional filter by file name. Tested with Mocha and Chai.
- **Front end (React + Redux)** — modeled the processed data in a predictable state store so the UI stayed in sync as data flowed in.
- **DevOps (Docker)** — the API and the front end each have their own Docker setup, so either one starts with a single command.

## What it demonstrates

- Comfort across the full stack — data layer, API, state management, and UI — rather than a single tier.
- A bias toward **reproducibility**: containerizing from the start instead of bolting it on later.

**Source:** [github.com/iasisalomon/challenge_toolbox](https://github.com/iasisalomon/challenge_toolbox)
