# FORGE — AI Ethics Assessment Assistant

FORGE is a research prototype that helps reviewers identify potential ethical concerns in proposed AI systems. It connects draft concerns to the submitted proposal and, where appropriate, to verified excerpts from ethics and governance references. The output supports human review.

## The problem

Research teams have to reason about affected communities, potential harms, and relevant guidance while an AI project is still taking shape. The evidence may be scattered across a proposal and its supporting documents. Reviewers need to see which conclusions depend on specific project details and where more information is needed.

## The solution

- Submit an abstract as text or a PDF.
- Review potential concerns, affected interests, and supporting proposal evidence.
- Open verified references when relevant guidance is available.
- Explore ethical perspectives, draft safeguards, and questions for follow-up.

## My contributions

I developed and implemented core parts of the ethical assessment workflow. My work included integrating local language-model inference and ethics-reference retrieval, connecting findings to proposal evidence, and verifying cited excerpts against the original source. I also contributed to PDF ingestion, project-scoped follow-up chat, and testing the integrated review workflow with fictional proposals.

## Technology stack

Python and FastAPI · React and TypeScript · Ollama and Gemma · retrieval-augmented generation with vector embeddings · SQLite and ChromaDB.

## How it works

**Research proposal → Draft ethical concerns → Ethics library retrieval → Source verification → Researcher review**

A reviewer can inspect the proposal evidence and framework citation separately. A concern may still merit review when the library does not contain sufficiently relevant guidance. See the [high-level walkthrough](docs/overview.md) and a [fictional example](docs/fictional-example.md).

## Screenshots and demo

The interface opens with an abstract submission screen, then shows a review organized around findings, evidence, and sources. Screenshots are pending clearance for public display.

This portfolio documents the prototype. A public live demo and the application source are not included here. DEMO VIDEO COMING SOON FOR V1.

<img width="881" height="662" alt="Screenshot 2026-11-26 200613" src="https://github.com/user-attachments/assets/baa3a865-675f-4ed6-a9dd-77fde98a334a" />

<img width="875" height="656" alt="Screenshot 2026-11-26 201005" src="https://github.com/user-attachments/assets/88b466a1-9058-4b98-9310-6b6706ced75f" />

<img width="875" height="660" alt="Screenshot 2026-11-26 201016" src="https://github.com/user-attachments/assets/3d544281-c074-48b7-aef2-e1da60ffc3ad" />


## Project status

FORGE is a research prototype. The findings require human review and do not constitute legal advice, institutional ethics approval, or a validated assessment of real-world outcomes.

## Credits

FORGE is a collaborative project. Credit belongs to the FORGE team, the frontend designer, faculty advisers, and research collaborators who informed the review experience and research direction.
