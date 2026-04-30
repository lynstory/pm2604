# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 full-stack web application project using TypeScript. The repository is in early development stages.

## Development Approach

### Documentation Source
- **Always use Context7 for answering technical questions** about libraries, frameworks, SDKs, and tools
- Fetch the latest documentation from Context7 instead of relying on training data, especially for:
  - Next.js (API, App Router, features)
  - TypeScript configuration
  - Dependencies and tooling
  - Framework-specific patterns and best practices

### Key Commands (To be added after project setup)
Once the Next.js project is initialized, add:
- `npm run dev` - Start development server
- `npm run build` - Production build
- `npm run lint` - Run linting
- `npm test` - Run test suite

## Technology Stack

- **Framework**: Next.js 16.2.2
- **Language**: TypeScript 5.1+
- **Runtime**: Node.js 20.9.0+
- **Package Manager**: npm (or yarn/pnpm as configured)

### Environment Requirements
- Node.js: 20.9.0 or higher (18.x no longer supported in Next.js 16)
- TypeScript: 5.1.0 or higher
- Browser support: Chrome 111+, Edge 111+, Firefox 111+, Safari 16.4+

## Next.js Configuration

Key configuration points for `next.config.ts`:
- `typedRoutes: true` - Enable statically typed links
- TypeScript configuration with proper `tsconfig.json` paths

Expected `tsconfig.json` structure:
```json
{
  "include": ["next-env.d.ts", "app/**/*", "src/**/*"]
}
```

## Code Style & Architecture

(To be updated as project structure emerges)

## Resources

- [Next.js 16 Documentation](https://nextjs.org/docs)
- Repository initialized with Next.js and TypeScript
