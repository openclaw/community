When making charts/diagrams, you must always use mermaid. You can be creative with shapes, but it must be mermaid, nothing custom drawn.

The `discord.md` file is the copy-and-paste Discord version of the community README. Keep it under Discord's 2,000-character message limit, use Discord-compatible Markdown, and keep its links to the repository README and relevant community references current whenever the main README changes. Do not add emojis.

When opening a pull request, keep **Allow edits from maintainers** enabled so maintainers can help update the branch when needed.

## Source comments

- Omit explanatory source comments by default. Use clear names, types and focused tests instead of prose.
- Do not add PR-history notes (`#12345`, "removed old code"), test step narration, regex restatements, or fake/detached `// SAFETY:` labels.
- Never add `@ts-ignore` or `@ts-nocheck` (use `@ts-expect-error` only for negative type tests). Lint disables must name explicit rule(s); never add blanket disables.
- Preserve legal notices, shebangs, consumer-verified machine directives, type tags and public API contract docs. External OS, vendor or protocol constraints that cannot be encoded in code or tests require reviewer verification — do not invent comment tag bypasses.
