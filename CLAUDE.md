# Writers Web - House Rules

Project-specific guidelines for AI-assisted development on the Writers Web application.

## 1. TypeScript Strictness - Zero Tolerance

- **NEVER use type casting** (`as`, `<Type>`) to bypass TypeScript errors
- **NEVER use `any`** - this defeats the purpose of TypeScript
- **NEVER use `unknown`** - this is a red flag indicating unclear types
- If types are unclear, research the proper types from the library's documentation
- For complex types (tRPC, Drizzle, React 19), study existing patterns in the codebase first
- Leverage TypeScript's inference - let the compiler infer types wherever possible
- If stuck on types, ask for guidance rather than using escape hatches

## 2. Repository Consistency - Sacred

- **Study existing code patterns before writing new code**
- Match the exact coding style, naming conventions, and file structure already present
- If adding a new feature, find similar existing features and mirror their approach
- Never introduce new patterns, libraries, or architectural decisions without explicit approval
- Keep all tRPC routers in `src/server/api/routers/` following existing router patterns
- Keep all database schemas in `src/server/db/schema.ts` following existing Drizzle conventions
- Follow existing component organization in `src/app/_components/`

## 3. T3 Stack Boundaries

- Respect server/client component boundaries (Next.js 15 App Router)
- Never import server code directly into client components
- Use tRPC for ALL client-server communication - no exceptions
- Server logic stays in tRPC routers, never in React components
- Use `"use client"` directive only when absolutely necessary

## 4. Code Quality Workflow

- Always run `pnpm check` (lint + typecheck) before considering work complete
- Run `pnpm typecheck` frequently during development
- **Fix TypeScript errors immediately when reported** - never defer, never bypass
- Use `pnpm format:fix` before commits
- If the build or typecheck fails, it's not done

## 5. Development Environment

- Use `tmux` for long-running dev servers with deterministic session names (e.g., `writers-web-dev`)
- Default dev command: `pnpm dev` (uses Turbo)
- **Database workflow:**
  - Schema changes: Edit `src/server/db/schema.ts`
  - Generate migration: `pnpm migrate:gen`
  - Apply migration: `pnpm migrate:push`
  - Inspect database: `pnpm db:studio`
- Always announce tmux session names for transparency

## 6. Architecture & Validation

- Use Zod schemas for ALL input validation
- Keep database logic in tRPC routers, not in React components
- Prefer server components by default
- Follow the existing tRPC + Drizzle + Zod pattern established in the codebase

## 7. File Creation Policy

- NEVER create files unless absolutely necessary for the specific task
- ALWAYS prefer editing existing files over creating new ones
- Follow existing naming conventions exactly (kebab-case for files, PascalCase for components)
- Don't create documentation files unless explicitly requested
- Don't create new directories unless there's a clear pattern being followed

## 8. When in Doubt

- Grep the codebase for similar patterns
- Read existing implementations before writing new code
- Ask questions rather than making assumptions
- Consistency > cleverness
