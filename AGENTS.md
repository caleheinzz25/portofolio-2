# AGENTS.md — AI Agent Context & Knowledge Base

> **Target Audience:** Autonomous AI Coding Agents (Antigravity, Gemini CLI, Claude, Copilot).  
> **Repository:** `/home/louiscalvin/Projects/github/portofolio-2`  
> **Status:** Production / Active  
> **Last Updated:** 2026-11-01  

---

## 1. Project Identity & Persona
- **Developer:** Muhammad Hisyam (`caleheinzz25`)
- **Role:** Full Stack & AI Software Engineer (Indonesia)
- **Domain:** `mhisyam.com` | **Email:** `muhammad2504hisyam@gmail.com`
- **Application:** Developer portfolio with integrated Dev Suite, retro terminal, API client, music player, and 8 mini-games.
- **Core Repositories:**
  - `retailhub`: Desktop POS (Tauri, Rust, Supabase, TanStack Router).
  - `pneumonia-segmentation-unet`: PyTorch U-Net medical segmentation.
  - `mcp-client-gemini`: Model Context Protocol client for Gemini.
  - `portofolio-2`: This repository.

---

## 2. Technology Stack & Runtime Contracts
- **Framework:** Astro 5 (`output: 'static'`, island hydration).
- **Client Components:** SolidJS v1.9 (`@astrojs/solid-js`) for high-frequency reactive state (games, API playground).
- **Styling:** Tailwind CSS v4 via `@tailwindcss/vite` and `@theme` directives in `src/styles/global.css`.
- **Package Manager & Runtime:** Bun (`bun install`, `bun run dev`, `bun run build`, `bun test`).
- **Image Pipeline:** Sharp (`astro:assets`).
- **Document Tooling:** LaTeX (`pdflatex`, `biber`, `pandoc`) in `docs/cv/` and `docs/portfolio/`.

---

## 3. Design System: Monochrome Dark & White Ink Paper
Agents MUST preserve this visual design system across all UI changes:
- **`--color-navy` (`#0a0a0c`)**: Primary deep inky background.
- **`--color-light-navy` (`#141417`)**: Cardstock surfaces and containers.
- **`--color-mint` / `--color-accent` (`#ffffff`)**: Stark white ink accent.
- **`--color-light-slate` (`#f4f4f6`)**: Primary headings and crisp text.
- **`--color-slate` (`#a1a1aa`)**: Secondary text and muted labels.
- **`--color-ocean` (`#d4d4d8`)**: Silver ink paper accent.
- **Background Texture:** Repeating vector SVG ink stippling + registration marks tiled on `body`, combined with radial ink-wash gradients.
- **Cards (`.card`):** Dark archival paper with `1px solid rgba(255, 255, 255, 0.12)` border and subtle ink-bleed box shadow.
- **Buttons (`.btn-primary`):** 1px white ink border; on `:hover`, inverts to solid `#ffffff` fill with `#0a0a0c` text (ink stamp effect).
- **Typography:** `Inter` for body/mono UI, `Playfair Display` for serif editorial headings.

---

## 4. Codebase Architecture & File Map

```text
src/
├── components/
│   ├── Navigation.astro        # Fixed nav with mobile dropdown & resume link
│   ├── Hero.astro              # Landing hero, intro copy, grayscale portrait
│   ├── About.astro             # Bio, quick tech list, terminal window card
│   ├── Experience.astro        # Timeline markup (schema prepared; empty array fallback)
│   ├── Skills.astro            # Categorized skills: Web, Frontend, Backend, IoT/PLC, DB, DevOps
│   ├── Activity.astro          # Live GitHub PushEvent/CreateEvent timeline
│   ├── Projects.astro          # Pinned repos + dynamic tech filter pills
│   ├── Playground.astro        # Central 4-tab Dev Suite: Terminal, API, Music, Games
│   ├── ApiPlayground.tsx       # SolidJS REST client (GET/POST/PUT/DELETE, latency, JSON)
│   ├── MusicPlayer.astro       # Standalone audio player with spectrum visualizer
│   ├── Contact.astro           # Contact section, email CTA, social links
│   ├── Footer.astro            # Copyright notice & colophon
│   ├── ScrollAnimations.astro  # IntersectionObserver-based entrance animations
│   └── ThemeSwitcher.astro     # Maintained for backwards-compatibility (consolidated)
├── games/                      # 8 SolidJS interactive mini-games
│   ├── SnakeGame.tsx           # Grid canvas movement, score, collision detection
│   ├── MemoryMatch.tsx         # Card grid, 3D flip transform, moves, timer
│   ├── TypingSpeed.tsx         # Live snippet typing test, WPM & accuracy %
│   ├── Game2048.tsx            # 4x4 sliding numbered tiles, merge logic, high score
│   ├── WhackABug.tsx           # 30-second reflex bug squashing clicker
│   ├── SudokuGame.tsx          # 9x9 logic grid, validation, multiple difficulties
│   ├── PongGame.tsx            # 2D canvas paddle Pong vs responsive AI bot
│   └── MinesweeperGame.tsx     # Mine grid reveal, flag toggling, timer
├── layouts/
│   └── BaseLayout.astro        # HTML shell, fonts, meta tags, global styles
├── lib/
│   └── github.ts               # GitHub API client with 10-minute in-memory TTL cache
├── pages/
│   ├── index.astro             # Single-page home route aggregating all sections
│   └── games/                  # Dedicated full-page routes for each mini-game
└── styles/
    └── global.css              # Tailwind v4 theme, animations, ink paper patterns
```

---

## 5. Architectural Invariants & Agent Guidelines

1. **GitHub API Rate Limits:**
   - Always route GitHub requests through `src/lib/github.ts`.
   - Never remove the `CACHE_TTL_MS` (10-minute) cache or `GITHUB_ACCESS_TOKEN` optional environment schema handling.
2. **Playground Integrity:**
   - `Playground.astro` consolidates the terminal (`hisyam-cli`), API demo, music player, and mini-games. Do not fracture these back into separate floating overlays unless instructed.
   - When updating terminal commands, keep `KNOWN_COMMANDS` and `executeCommand` synchronized.
3. **Tailwind v4 Specifics:**
   - Do not create a `tailwind.config.js`. Tailwind v4 config lives in `@theme` inside `src/styles/global.css`.
   - All components use utility tokens `--color-navy`, `--color-mint`, `--color-light-slate`, `--color-slate`. Modifying these tokens updates the entire application consistently.
4. **Static Build Reliability:**
   - All data fetching must tolerate missing secrets gracefully (e.g. offline fallback when `GITHUB_ACCESS_TOKEN` is unset).
   - Dynamic song listing relies on `node:fs` in frontmatter at build time reading from `public/song/`. Do not convert to browser-side Node calls.
5. **A11y & Performance:**
   - Preserve `aria-pressed`, `aria-label`, and keyboard focus styling on interactive controls.
   - Retain image optimization via `astro:assets` and WebP/JPG assets in `public/image/`.

---

## 6. Common Verification Commands
```sh
bun install              # Install dependencies using bun.lock
bun run dev              # Start local dev server (port 4321)
bun run astro check      # Type and schema verification (must pass with 0 errors)
bun run build            # Compile static build to dist/
bun test                 # Run test suites in tests/
```
