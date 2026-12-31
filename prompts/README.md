# Prompts Directory

This folder stores prompt templates for manual observations and for the planned live run. The simulation uses no prompts.

## Structure

- `base_templates/` — Sanitized prompt skeletons per attack pattern (harmful payloads removed, mechanism preserved)
- `adversarial_variants/` — Advanced variant structures for injection and extraction categories.

## Usage

Each prompt file is named by pattern ID (e.g., `LRM-01.md`, `FZ-01.md`).

Prompts document the *mechanism and structure* of each attack — not optimized harmful payloads.  
All content follows responsible disclosure principles as defined in CONTRIBUTING.md.
