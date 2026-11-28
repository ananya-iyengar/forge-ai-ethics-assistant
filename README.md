# ETHI.DEV — AI Ethics Assessment Assistant

Developed as part of a research collaboration with Northwestern University's Feinberg School of Medicine, ETHI.DEV is an AI-powered research prototype designed to help researchers and ethics reviewers identify, investigate, and mitigate potential ethical risks in emerging AI systems.

The application analyzes research proposals, identifies potential ethical concerns, retrieves relevant governance and ethics guidance, and connects findings to verifiable source evidence while preserving human oversight.

## The problem

Research teams have to reason about affected communities, potential harms, and relevant guidance while an AI project is still taking shape. The evidence may be scattered across a proposal and its supporting documents. Reviewers need to see which conclusions depend on specific project details and where more information is needed.

## The solution

- Submit an abstract as text or a PDF.
- Review potential concerns, affected interests, and supporting proposal evidence.
- Open verified references when relevant guidance is available.
- Explore ethical perspectives, draft safeguards, and questions for follow-up.

## My contributions

I independently built the AI ethics assessment system, 
translating research and stakeholder requirements into 
a working end-to-end prototype.

- **AI architecture:** Designed and implemented the assessment 
  pipeline, from proposal ingestion to evidence-backed findings.
- **Retrieval system:** Built a RAG pipeline connecting ethical 
  concerns to governance frameworks and research literature.
- **AI reliability:** Implemented citation verification and 
  safeguards against unsupported findings.
- **System integration:** Integrated local language models, 
  document processing, vector search, and conversational 
  functionality.
- **Ethical assessment:** Developed logic for evaluating ethical 
  concerns, affected stakeholders, potential harms, and mitigations.
- **Testing and evaluation:** Built automated tests and synthetic 
  evaluation cases to assess system reliability.

The broader project was developed in collaboration with faculty 
advisers, research collaborators, and a frontend designer.

## Technology stack

Python and FastAPI · React and TypeScript · Ollama and Gemma · retrieval-augmented generation with vector embeddings · SQLite and ChromaDB.

## Key product and design decisions

- **Human oversight:** Designed the system to support researchers 
  and ethics reviewers rather than replace human decision-making.
- **Evidence traceability:** Separated proposal evidence from 
  external references so users can independently assess findings.
- **Uncertainty handling:** Preserved potential ethical concerns 
  without forcing the model to generate unsupported citations.
- **Cost and accessibility:** Prioritized open-source infrastructure 
  and locally hosted language models to minimize operating costs.
- **Ethical reasoning:** Incorporated multiple ethical perspectives 
  rather than relying on a single compliance checklist.
- **User experience:** Structured complex ethical assessments into 
  navigable findings, supporting evidence, potential safeguards, 
  and follow-up questions.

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

ETHI.DEV is a research prototype. The findings require human review and do not constitute legal advice, institutional ethics approval, or a validated assessment of real-world outcomes.

## Credits

ETHI.DEV is a collaborative project. Credit belongs to the FORGE team, the frontend designer, faculty advisers, and research collaborators who informed the review experience and research direction.
