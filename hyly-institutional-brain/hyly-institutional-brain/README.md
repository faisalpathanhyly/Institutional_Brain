# Hyly Institutional Brain

## Purpose

Hyly Institutional Brain is the Git-based source of truth for institutional knowledge created and managed through the Knowledge Management practice.

This repository is designed to organize knowledge so it can be used by humans, AI agents, and the S.Academy learning platform.

Git acts as the brain. S.Academy acts as the AI-backed learning platform that consumes selected knowledge from this brain and delivers it as courses, assessments, knowledge assets, and guided learning experiences.

## Current Structure

```text
hyly-institutional-brain/
├── README.md
├── learn.md
├── CHANGELOG.md
├── docs/
├── governance/
├── shared/
└── s-academy/
    ├── multifamily-industry/
    ├── client-intelligence/
    ├── ai-intelligence/
    ├── partner-integrations/
    └── competitor-intelligence/
```

## First 30 Days Focus

The first version focuses on three active knowledge domains:

1. Multifamily Industry Knowledge
2. Client Intelligence
3. AI Intelligence

Partner Integrations and Competitor Intelligence are included as scaffolded domains for future expansion.

## Core Principle

Knowledge is the source of truth. Learning assets are outputs. S.Academy consumes the brain but does not replace it.

## How to Use This Repository

Start with `docs/architecture-specification.md` to understand the full architecture. Then read `learn.md` if you are an AI agent or a human using AI to work with this repository.

Use `shared/templates/` when creating new knowledge assets. Use `governance/` to understand ownership, review, lifecycle, and quality standards.
