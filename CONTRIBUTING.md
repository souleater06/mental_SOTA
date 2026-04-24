# Contributing Guide

Thanks for contributing to **SOTA驾驶舱**.

## Development Setup

1. Clone repository
2. Open `plan-30days.html` directly in browser (or with local static server)
3. Make focused changes and validate core flows manually

## Contribution Principles

- Keep PRs small and scoped
- Prefer clear UX feedback for any new interaction
- Avoid breaking local storage compatibility unless necessary
- Keep text concise and user-oriented

## Before Opening a PR

- [ ] Core page loads correctly
- [ ] No console errors introduced
- [ ] Existing key flows still work:
  - SOTA task card generation
  - Gamification modules (badges/idle/minigames)
  - Backstage toggle and frontstage visual feedback
- [ ] Documentation updated if behavior changed

## Branch and Commit Style

- Branch name examples:
  - `feature/joker-enhancement`
  - `fix/reel-scroll-jump`
  - `docs/readme-update`
- Commit message style:
  - Short imperative summary
  - Optional second paragraph for rationale

## Issue Workflow

- Use the provided issue templates:
  - Bug report
  - Feature request
- Include reproduction steps and expected behavior

## Security and Privacy

- Do not commit secrets or personal tokens
- User data should stay local unless explicitly designed otherwise

## Questions

Open a feature request issue and describe:

1. User problem
2. Proposed UX
3. Expected measurable improvement
