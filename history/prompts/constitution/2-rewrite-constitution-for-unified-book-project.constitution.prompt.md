---
id: 2
title: Rewrite Constitution for Unified Book Project
stage: constitution
date: 2025-11-27
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: user
command: /sp.constitution
labels: [constitution, rewrite, update]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- .specify/memory/constitution.md
tests:

---

## Prompt

The user requested to rewrite the project constitution with the following details:

"You are required to complete a unified book project using Claude Code and Spec-Kit Plus. The core deliverables are:

1. AI/Spec-Driven Book Creation: Write a book using Docusaurus and deploy it to GitHub Pages. You will use Spec-Kit Plus ( https://github.com/panaversity/spec-kit-plus/ ) and Claude Code ( https://www.claude.com/product/claude-code ) to write the book.

2. Integrated RAG Chatbot Development: Build and embed a Retrieval-Augmented Generation (RAG) chatbot within the published book. This chatbot, utilizing the OpenAI Agents/ChatKit SDKs, FastAPI, Neon Serverless Postgres database, and Qdrant Cloud Free Tier, must be able to answer user questions about the book's content, including answering questions based only on text selected by the user.

3. Participants will receive points out of 100, for base functionality defined above.

4. Participants can earn up to 50 extra bonus points by creating and using reusable intelligence via Claude Code Subagents and Agent Skills in the book project.

5. Participants can receive up to 50 extra bonus points if they also implement Signup and Signin using https://www.better-auth.com/ At signup you will ask questions from the user about their software and hardware background. Knowing the background of the user we will be able to personalize the content.

6. Participants can receive up to 50 extra bonus points if the logged user can personalise the content in the chapters by pressing a button at the start of each chapter.

7. Participants can receive up to 50 extra bonus points if the logged user can translate the content in Urdu in the chapters by pressing a button at the start of each chapter.
"

## Response snapshot

The project constitution has been rewritten and updated to version `0.1.0` to reflect the requirements of the "Unified Book Project." The updated constitution includes new core principles (AI-Driven Development, Modular Architecture, User-Centric Design, Data Integrity & Security, Reproducibility & Verifiability, Extensibility), detailed project deliverables and technical stack, and specific bonus point features.

Rationale for version bump: Minor version increment due to significant content changes, including new core principles, project deliverables, technical stack, and bonus point features, which constitute a material expansion of guidance.

Files flagged for manual follow-up: All project templates (`plan-template.md`, `spec-template.md`, `tasks-template.md`, command files, and `README.md`) require review to align with the new constitution.

Suggested commit message: `docs: amend constitution to v0.1.0 (unified book project principles + deliverables)`

## Outcome

- ✅ Impact: Project constitution updated to reflect new project requirements.
- 🧪 Tests: N/A
- 📁 Files: .specify/memory/constitution.md modified.
- 🔁 Next prompts: User to proceed with project development, potentially reviewing templates.
- 🧠 Reflection: The constitution was successfully updated based on the provided project description, setting the foundational principles for the "Unified Book Project". All placeholders were replaced, and a sync impact report was generated.

## Evaluation notes (flywheel)

- Failure modes observed: None.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
