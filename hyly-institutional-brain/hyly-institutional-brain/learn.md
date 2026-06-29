# learn.md

## Purpose

This file explains how AI agents and human collaborators should understand and work with the Hyly Institutional Brain.

The repository is not only a storage location. It is the structured institutional brain for knowledge that can be consumed by humans, AI systems, and S.Academy.

## Core Understanding

Git is the brain.

S.Academy is the AI-backed learning platform that consumes knowledge from the brain.

Knowledge domains organize institutional knowledge.

Knowledge assets are the reusable units stored inside each domain.

Learning assets, prompts, assessments, playbooks, and client signals are all treated as knowledge assets when they are reusable and governed.

## Do Not Assume

Do not assume S.Academy is the source of truth.

Do not assume a course is the only type of knowledge asset.

Do not duplicate shared standards inside individual domains.

Do not create new top-level folders unless the architecture is intentionally updated.

## When Creating New Content

Use the closest existing template from `shared/templates/`.

Add metadata using the relevant schema in `shared/schemas/`.

Place the content inside the correct knowledge domain under `s-academy/`.

If the content applies to more than one domain, do not duplicate it. Place the reusable standard in `shared/` or cross-reference the original asset.

## Active MVP Domains

For the first version, prioritize:

- `s-academy/multifamily-industry/`
- `s-academy/client-intelligence/`
- `s-academy/ai-intelligence/`

Do not deeply populate partner integrations or competitor intelligence until the MVP structure is approved.
