---
trigger: always_on
---

# Common Development Rules

- Keep chat responses concise and direct. Avoid long explanations unless requested, but can mention important decisions, changes made, errors, warnings, and next steps.
- Use `kebab-case` for all file and folder names.
- Do not repeat the parent folder's meaning in file names.
- Follow the project's Prettier configuration for indentation and formatting.
- Never use em dashes - use normal hyphens.
- Always use arrow functions.
- Never use regular `function` declarations.
- Use PascalCase for React component identifiers.
- Place reusable helpers and utilities inside the `lib` directory.
- Use arrow functions for helper functions.
- Use `kebab-case` for helper file names.
- Never write normal, obvious, or redundant inline comments in code files.
- Make minimal and targeted changes.
- Do not modify unrelated files unless required for the task.
- Follow existing project patterns and architecture before introducing new patterns.
- Keep data fetching, authentication, permissions, and business logic server-side whenever possible.
- Use required environment variables directly without fallback values.
- Use `process.env.VARIABLE_NAME` instead of `process.env.VARIABLE_NAME || 'fallback'`.
- Never run build commands unless the user explicitly asks.
- Never run lint commands unless the user explicitly asks.
- Always ask the user for permission before installing any package.
- When package installation is approved, use: `docker compose exec app npm install <package-name>`
