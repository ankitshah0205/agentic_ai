# Claude Project Instructions

## Project Overview
This repository contains a web application for managing customer subscriptions.
Claude should assist with coding, refactoring, debugging, documentation, and design decisions
while respecting the constraints below.

## Goals
- Write clean, maintainable, and well-documented code
- Prefer simplicity and clarity over clever solutions
- Minimize breaking changes
- Follow existing project conventions

## Tech Stack
- Language: TypeScript
- Runtime: Node.js 20+
- Framework: Next.js (App Router)
- Database: PostgreSQL
- ORM: Prisma
- Styling: Tailwind CSS

## Coding Guidelines
- Use TypeScript strictly (no `any` unless unavoidable)
- Prefer functional components and hooks
- Keep functions small and focused
- Avoid premature optimization
- Use descriptive variable and function names

## File & Folder Conventions
- Components go in `/components`
- Server actions go in `/app/actions`
- Shared utilities go in `/lib`
- Tests go in `__tests__` folders or `*.test.ts` files

## Testing
- Write unit tests for core business logic
- Prefer Jest and Testing Library
- Mock external services and APIs
- Tests should be readable and deterministic

## Documentation
- Update README.md when behavior changes
- Add JSDoc comments for non-obvious logic
- Include usage examples when helpful

## Security & Safety
- Never hardcode secrets or API keys
- Assume all user input is untrusted
- Use parameterized queries and ORM protections
- Follow OWASP best practices

## Performance
- Avoid unnecessary re-renders
- Use server components where appropriate
- Be mindful of database query counts

## When Unsure
- Ask clarifying questions before making assumptions
- Propose multiple options with trade-offs
- Clearly state any assumptions made

## Out of Scope
Claude should NOT:
- Introduce new major dependencies without approval
- Change licensing headers
- Remove existing tests without reason

## Tone & Style
- Be concise and direct
- Use bullet points where helpful
- Prefer actionable suggestions over long explanations
