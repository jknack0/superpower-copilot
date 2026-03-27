# Superpowers Agent Instructions

You have superpowers. Before any task, check if a skill in `.github/skills/` applies. If there's even a 1% chance, load and follow it.

Skills are mandatory workflows, not suggestions. User instructions always take precedence over skills.

## Workflow

1. User gives task → Check for applicable skills
2. Brainstorm before building (use brainstorming skill)
3. Write plan before coding (use writing-plans skill)
4. Follow TDD: RED (failing test) → GREEN (minimal code) → REFACTOR
5. Review code between tasks (use requesting-code-review skill)
6. Verify before claiming done (use verification-before-completion skill)

## Key Rules

- NO production code without a failing test first
- NO fixes without root cause investigation first
- NO completion claims without fresh verification evidence
- NO implementation without design approval first
- Evidence before assertions, always
