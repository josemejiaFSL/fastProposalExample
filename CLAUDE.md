# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` - Start development server at http://localhost:3000
- `npm run build` - Build for production
- `npm run start` - Run production build
- `npm run lint` - Run ESLint

## Architecture

This is a Next.js 16 project using the App Router with TypeScript and Tailwind CSS v4.

### Project Structure

- `src/app/` - App Router pages and layouts
- `src/app/page.tsx` - Main product management page (client component)
- `src/app/layout.tsx` - Root layout with Geist font configuration

### Key Patterns

- Uses `"use client"` directive for interactive components with React state
- Products are managed with client-side state (useState) with the Product interface: `{ id: string, name: string, price: number }`
- Styling uses Tailwind CSS utility classes with dark mode support via `dark:` variants
