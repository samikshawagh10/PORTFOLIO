# Samiksha Portfolio — PRD

## Original Problem Statement
Interactive single-file portfolio for Samiksha (frontend developer & AI/ML builder).
Chic/minimal/3D aesthetic: warm off-white base (#F7F5F1), espresso text (#17150F),
muted gold accent (#8C6D3F). Fraunces (serif) + Inter (grotesk). One signature Three.js
glass blob in hero. Plain HTML/CSS/JS, no build step, Three.js via CDN.

## Architecture
- Single standalone file, no framework/backend/DB.
- Deliverable: /app/portfolio.html (portable) + served at /app/frontend/public/portfolio.html
- Preview URL: <REACT_APP_BACKEND_URL>/portfolio.html
- Three.js r128 (CDN) — IcosahedronGeometry + layered sine-wave vertex displacement,
  MeshPhysicalMaterial (transmission glass), lerped mouse-parallax drift.

## Implemented (2025)
- Fixed nav (mix-blend-difference) + mobile hamburger fullscreen menu
- Hero: eyebrow, serif headline w/ gold italic accents, intro, 2 CTAs, blob canvas
- 01 Info: numbered header, 2-col narrative + skill pill groups (Frontend/AI-ML/Tools)
- 02 Projects: 4 numbered rows, serif names, tech tags, hover tint + shift
- 03 Testimonials: dark inverted rounded section, 3-col hairline-separated quotes
- 04 Connect: centered serif w/ gold italic, mailto CTA, back-to-top, 4 socials
- Footer: name + auto year
- IntersectionObserver fade-up reveals; respects prefers-reduced-motion (disables blob+reveals)
- Fully responsive (nav collapses, rows stack, blob shrinks/fades)
- Tested: testing_agent_v3 iteration_1 -> 100% frontend pass, 0 console errors

## Backlog / Next
- P1: Replace placeholder content (projects, testimonials, email, socials) with real data
- P2: Optional resume/CV download button; project detail links; contact form

## Update 2 (2025) — Aesthetic & functional revamp
- Removed Three.js glass blob; hero now uses a vanilla-canvas particle network (gold nodes + espresso links, cursor-linked). No CDN deps.
- Nav: frosted-glass backboard (rgba paper + backdrop-blur + border + shadow), espresso legible text (replaced mix-blend-difference).
- Projects now open in a NEW TAB -> new standalone /project.html?p=<slug> (data-driven: atlas/lumen/draft/pulse).
- Depth added: drop shadows on cards/testimonials/primary btn + subtle JS 3D hover-tilt (rotateX/rotateY) on project cards.
- Hero layout stabilized (contain: layout paint) — 0px shift verified.
- Tested: testing_agent_v3 iteration_2 -> 100% frontend pass, 0 console errors.

## Update 3 (2025) — "Engineering dashboard" upgrade
- Hero: replaced particle field with a Canvas-API NEURAL-NETWORK "digital twin" — nodes drift (wandering home) + spring toward home + spring-physics cursor repulsion + travelling gold pulse "signals". rAF, GPU-friendly, visibilitychange pause.
- Nav: glass-morphism with backdrop-filter blur(20px), alpha 0.6.
- Projects: clicking a card no longer navigates — opens an OS-level TERMINAL MODAL (data-testid terminal-modal) that expands from center over a blurred backdrop, showing per-project syntax-highlighted SQL/Python (custom regex highlighter, staggered line reveal). Cards keep <a href=project.html?p=slug> as no-JS fallback.
- Depth: perspective(1000px) rotateX/rotateY mouse-tracked tilt + dynamic directional shadow; soft shadows/z-layering.
- Stability: .hero uses contain:layout paint -> 0.00px shift verified. Modal centered/contained at 1920 & 390.
- Fonts: added JetBrains Mono (terminal). Close via button/Esc/backdrop; focus restore + aria-modal.
- Tested: testing_agent_v3 iteration_3 -> 100% frontend pass, 0 console errors.

## Update 5 (2025) — Corporate Minimalist rebrand + refinements
- Full rebrand to "Premium Agency" theme: off-white #F8FAFC base, deep slate #0F172A, precision blue #2563EB accent, muted gold #D4AF37 secondary.
- Typography: Bricolage Grotesque (display headings), Inter (body), JetBrains Mono (data/numbers).
- Projects -> "Services & Capabilities": 4 service cards (Enterprise Portal, E-Commerce, Corporate Landing, Data Dashboard) with CSS production-look mockups. Click/Enter opens a SLIDE-UP modal (Problem Solved / Key Features / Tech Stack / "Request a similar solution" CTA) — NO code.
- Follow-up tweaks: nav "Start a project" recolored slate->precision blue; hero geometric object removed and animated neural-network canvas background restored (blue nodes, gold pulses, cursor spring); service modal now shows a 3-image gallery (desktop + companion + mobile screens).
- BUG FIX: mobile fullscreen menu was clipped (backdrop-filter on <nav> created containing block) -> moved glass to nav::before; #navLinks now fills viewport.
- Tested: testing_agent_v3 iteration_4 (9/10, mobile bug) then iteration_5 -> 100% (11/11), 0 console errors. project.html removed.
