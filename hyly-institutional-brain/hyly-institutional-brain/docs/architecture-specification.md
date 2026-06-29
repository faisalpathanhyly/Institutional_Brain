# Hyly Institutional Brain Architecture & Repository Specification

**Version:** 1.0 Draft

## 1. Introduction

The Hyly Institutional Brain is the structured source of truth for institutional knowledge managed through the Knowledge Management practice.

This repository is not only a place to store files. It is the foundation for organizing knowledge so that humans, AI agents, and S.Academy can use it consistently.

The purpose of this document is to define the architecture, structure, and operating logic of the repository.

## 2. Core Architecture

The architecture is based on a simple model.

```text
Hyly Institutional Brain (Git)
        ↓
Knowledge Domains
        ↓
Knowledge Assets
        ↓
AI Layer
        ↓
S.Academy
        ↓
Learners
```

Git acts as the brain. S.Academy acts as the AI-backed learning platform.

## 3. S.Academy

S.Academy is Hyly's AI-backed learning platform. It is similar to an LMS, but instead of relying only on a third-party LMS or a full custom stack, it uses structured knowledge, LLMs, and supporting tools to deliver learning experiences.

S.Academy does not own the knowledge. It consumes selected knowledge from the Institutional Brain.

## 4. Knowledge Domains

The first repository version contains five domains under S.Academy:

```text
s-academy/
├── multifamily-industry/
├── client-intelligence/
├── ai-intelligence/
├── partner-integrations/
└── competitor-intelligence/
```

The first 30 days focus on Multifamily Industry Knowledge, Client Intelligence, and AI Intelligence.

Partner Integrations and Competitor Intelligence exist as placeholders for future work.

## 5. Why One Repository

The first version uses one repository for all five domains because the goal is to build a connected institutional brain.

One repository allows shared governance, shared templates, shared schemas, shared prompts, and consistent standards.

If one knowledge domain becomes too large in the future, it can be moved into its own repository because each domain is structured to be self-contained.

## 6. Folder Responsibility

Each folder has a clear responsibility.

`governance/` contains rules for managing knowledge.

`shared/` contains reusable standards, schemas, templates, prompts, and rubrics.

`s-academy/` contains the knowledge domains currently used by the S.Academy learning platform.

Each knowledge domain contains its own knowledge assets, agent resources, source materials, and documentation.

## 7. Knowledge Asset Principle

A knowledge asset is any reusable unit of institutional knowledge.

Examples include:

- Course
- Prompt
- Assessment
- Glossary
- Framework
- Client signal
- Playbook
- Research note
- AI experiment

Courses are knowledge assets, but not all knowledge assets are courses.

## 8. MVP Direction

The MVP establishes the structure, not the complete future system.

The first version should prove that the repository can support:

- Multifamily learning content
- Client intelligence structure
- AI intelligence research
- Shared templates
- Governance standards
- AI-readable documentation

## 9. Long-Term Direction

The long-term goal is to make the Institutional Brain the trusted, version-controlled, AI-accessible source of truth for S.Academy and future institutional knowledge needs.
