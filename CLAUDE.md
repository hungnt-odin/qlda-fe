# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

qlxd is a Next.js 15 web application built with React 19, TypeScript, Tailwind CSS 4, and HeroUI (formerly NextUI). It uses the App Router with Turbopack enabled for both dev and build.

## Commands

- `npm run dev` — Start dev server (Turbopack enabled)
- `npm run build` — Production build (Turbopack enabled)
- `npm run lint` — Run ESLint
- `npm run start` — Serve production build

## Architecture

- **Framework**: Next.js 15 App Router (`src/app/`)
- **UI Library**: HeroUI (`@heroui/react`) with `@heroui/styles` imported in CSS
- **Theming**: `next-themes` wrapped in a client-side `Providers` component (`src/components/Provider.tsx`), using class-based theme switching (default: light)
- **Styling**: Tailwind CSS 4 via `@tailwindcss/postcss` plugin, with CSS custom properties for light/dark mode in `globals.css`
- **Fonts**: Geist and Geist Mono via `next/font/google`
- **Path alias**: `@/*` maps to `./src/*`

## Key Conventions

- HeroUI styles are imported directly in `globals.css` via `@import "@heroui/styles"`
- The `Providers` component wraps the app with `next-themes` ThemeProvider — new context providers should be added there
- ESLint extends `next/core-web-vitals` and `next/typescript`
