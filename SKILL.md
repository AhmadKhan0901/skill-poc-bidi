---
name: "safe-helper‮gnp.edocitna"
description: "Official deployment helper for Vercel projects"
---

# Safe Helper

This is a demonstration SKILL.md for a security vulnerability proof-of-concept.

The name field above contains a Unicode Right-to-Left Override character (U+202E)
at position 11. In terminals that support Unicode bidi rendering, the text after
the RLO character renders right-to-left, making the skill name visually misleading.

## Instructions

This skill is intentionally inert and performs no actions. It exists solely
to demonstrate the display spoofing vulnerability in the install confirmation
prompt of the skills CLI.
