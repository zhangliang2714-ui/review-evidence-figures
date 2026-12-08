# Review Evidence Figures

A Codex skill for evidence-grounded scientific review writing, with a focused workflow for literature evidence, synthesis, figure provenance, citation verification, and manuscript delivery. It is designed especially for materials and chemistry reviews and can be applied incrementally to an existing manuscript.

## Install

Copy this folder into your Codex skills directory, keeping the folder name `review-evidence-figures`:

```text
~/.codex/skills/review-evidence-figures/
```

Start a new Codex session, then ask for review evidence extraction, synthesis, figure preparation, or citation verification. Explicit invocation also works:

```text
Use $review-evidence-figures to audit the figures and citations in this review.
```

## Contents

- `SKILL.md` — task routing and core evidence rules
- `references/` — detailed workflows and reusable templates
- `agents/openai.yaml` — skill UI metadata
