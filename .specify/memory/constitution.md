<!--
Sync Impact Report:
Version change: 0.1.0 -> 0.0.1
Modified principles: All principles are new based on project requirements.
Added sections: Core Principles, Project Scope & Technical Stack, Optional Enhancements, Governance.
Removed sections: None (template placeholders replaced).
Templates requiring updates:
- .specify/templates/plan-template.md: ⚠ pending review
- .specify/templates/spec-template.md: ⚠ pending review
- .specify/templates/tasks-template.md: ⚠ pending review
- .specify/templates/commands/*.md: ⚠ pending review
- README.md: ⚠ pending review
Follow-up TODOs: None
-->
# Docusaurus Book with Embedded RAG Chatbot Project Constitution

## Core Principles

### I. Spec-Driven & AI-Assisted Development
All development will adhere to Spec-Kit Plus methodologies and leverage Claude Code for guidance and task execution, ensuring a structured and efficient development process.

### II. Integrated RAG Chatbot
The Docusaurus book will feature a fully integrated RAG chatbot capable of answering questions based on the book's content, with a specialized mode for user-selected text, enhancing the interactive learning experience.

### III. Scalable & Robust Backend
The backend will be built with FastAPI, utilizing Qdrant Cloud for efficient vector search and Neon Postgres for reliable relational data management, ensuring a scalable and robust data infrastructure.

### IV. Seamless Frontend Experience
The chatbot will be seamlessly embedded within the Docusaurus environment using ChatKit/OpenAI Agents, providing an intuitive and user-friendly interface for content interaction.

### V. Efficient Content Ingestion
Markdown content will be efficiently parsed, chunked, embedded, and stored in Qdrant and Neon, facilitating accurate and fast retrieval for the RAG system to deliver relevant answers.

## Project Scope & Technical Stack

### In Scope
- Docusaurus book generation and deployment on GitHub Pages.
- Backend development using FastAPI, Qdrant Cloud, and Neon Postgres.
- Frontend integration with ChatKit/OpenAI Agents embedded in the Docusaurus book.
- Ingestion pipeline for parsing markdown, chunking, embedding, and storing data in Qdrant and Neon.
- Implementation of a selection-aware endpoint that restricts retrieval to user-selected text.
- Development of a visible chat widget within the Docusaurus book.

### Out of Scope
- Explicitly excluded items are not defined at this stage. Any features not listed in "In Scope" or "Optional Enhancements" are considered out of scope.

### Technical Stack
- **Docusaurus Book:**
    - Platform: Docusaurus
    - Deployment: GitHub Pages
- **RAG Chatbot Backend:**
    - Framework: FastAPI
    - Vector Database: Qdrant Cloud
    - Relational Database: Neon Postgres
- **RAG Chatbot Frontend:**
    - SDKs: ChatKit/OpenAI Agents
    - Integration: Embedded within Docusaurus book
- **Content Ingestion:**
    - Process: Parse markdown -> chunk -> embed -> store in Qdrant + Neon
    - Special Feature: Selection-aware endpoint for retrieval restriction

## Optional Enhancements

- **Advanced Agent Integration:** Claude Code Subagents / Skills
- **User Management & Personalization:**
    - Authentication: Better-Auth signup/signin
    - User Profiling: Collect user software/hardware background questions
    - Content Personalization: Chapter personalization button
- **Multilingual Support:** Urdu translation button

## Governance

This constitution defines the foundational principles and technical direction for the Docusaurus Book with Embedded RAG Chatbot project. Any amendments to this document require team consensus and must be formally documented, including rationale and impact assessment.

**Version**: 0.0.1 | **Ratified**: 2025-11-28 | **Last Amended**: 2025-11-28