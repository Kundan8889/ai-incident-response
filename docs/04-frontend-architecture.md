# Frontend Architecture & User Interface Design

The frontend for the AI Incident Response Platform is a modern, responsive web application built with **Next.js 15.2.0**, **React 19.0.0**, **TypeScript 5.7.3**, and **Tailwind CSS 3.4.17**. It delivers an SRE-focused cockpit for monitoring simulated incidents, inspecting multi-agent diagnostic evidence, reviewing syntax-highlighted code diffs, and granting human-in-the-loop approvals.

---

## 1. Directory Structure & App Router Architecture

```
frontend/
├── package.json               # Dependencies (Next 15, React 19, Lucide React, Tailwind)
├── tsconfig.json              # TypeScript strict configuration
├── tailwind.config.js         # Tailwind utility styling & CSS variables
├── postcss.config.mjs         # PostCSS plugins
├── public/                    # Static assets & favicon
└── src/
    ├── app/
    │   ├── globals.css        # CSS variables for light/dark theme, animations, scrollbars
    │   ├── layout.tsx         # Root HTML layout with ThemeProvider and Inter font
    │   ├── page.tsx           # Main Dashboard cockpit (Incident simulation & investigation UI)
    │   ├── not-found.tsx      # Custom 404 error page with navigation fallback
    │   ├── dashboard/page.tsx # Alias export for primary dashboard view
    │   ├── incidents/page.tsx # Incident simulation control center
    │   ├── investigations/    # Investigation history and active dossier view
    │   ├── approvals/page.tsx # Human-in-the-loop pending approval queue
    │   ├── evaluation/page.tsx# Agent benchmark evaluation metrics and scorecard
    │   └── settings/page.tsx  # Platform configuration, theme selection & backend health
    └── components/
        ├── app-frame.tsx      # Responsive shell layout (sidebar, topbar, mobile drawer)
        └── theme-provider.tsx # Context provider for Light / Dark / System themes
```

---

## 2. Key Pages & Routes

### A. Cockpit Dashboard (`src/app/page.tsx` & `/dashboard`)
The central command console of the platform. Features:
- **Simulation Control Grid**: One-click triggers for all 4 simulated failure scenarios (`db_timeout`, `payment_failure`, `slow_api`, `background_failure`).
- **Investigation Launcher**: Select between Single-Agent and Orchestrated Multi-Agent modes.
- **Supervisor Routing Display**: Real-time badge visualizer displaying which specialists were dispatched and why.
- **Specialist Dossier Tabs**: Tabbed interface allowing operators to inspect discrete findings and evidence from the Log, Code, Database, and Trace agents.
- **RCA Synthesis Card**: Prominently highlights the identified Root Cause, affected component, and confidence score.
- **Diff Viewer & Sandbox Verification Box**: Syntax-highlighted unified diff preview with pass/fail test output badges.
- **Approval Actions**: Interactive **Approve** and **Reject** buttons that trigger GitHub PR workflows.

### B. Incidents Management (`src/app/incidents/page.tsx`)
Detailed configuration page for customizing incident injection parameters (artificial latency sliders, error injection toggles, reset switches).

### C. Approvals Queue (`src/app/approvals/page.tsx`)
Dedicated audit queue displaying all pending, approved, and rejected remediation proposals with reviewer identities and timestamps.

### D. Agent Evaluation Benchmark (`src/app/evaluation/page.tsx`)
LLMOps evaluation dashboard presenting quantitative metrics across the 5 benchmark scenarios (routing accuracy, RCA precision, test pass rate, execution time).

### E. Settings & System Health (`src/app/settings/page.tsx`)
System diagnostics panel displaying backend connectivity status, active LLM provider (`GeminiProvider` vs `MockLLMProvider`), OpenTelemetry status, and Theme preferences.

---

## 3. Responsive Design & Layout Engineering (`app-frame.tsx`)

The dashboard implements an enterprise application frame designed to scale seamlessly from 4K desktop monitors down to mobile smartphones:

- **Desktop (>= 1024px)**: Fixed 64-width left navigation sidebar with intuitive icons, active route indicators, and persistent status badges.
- **Tablet (768px - 1023px)**: Compact sidebar mode with icon-only tooltips.
- **Mobile (< 768px)**: Hidden slide-out drawer accessible via an animated hamburger menu toggle (`Menu` / `X` icons) with a full-screen backdrop overlay (`bg-black/50 backdrop-blur-sm`).
- **Safe Area & Horizontal Overflow**: Strict `overflow-x-hidden` containers and custom slim scrollbars prevent horizontal page stretching regardless of screen size.

---

## 4. Theme System: Light, Dark & System (`theme-provider.tsx`)

The platform implements a flicker-free theme system utilizing CSS custom properties:
- **Light Mode**: High-contrast slate backgrounds (`#f8fafc`), crisp borders, and dark typography for brightly lit control rooms.
- **Dark Mode**: Deep midnight navy backgrounds (`#0a0f1d`), muted borders, and bright neon accents for nocturnal debugging sessions.
- **System Mode**: Automatically listens to OS `prefers-color-scheme` media queries via `window.matchMedia`.
- **Zero Hydration Mismatch**: Uses React `useEffect` with local storage synchronization (`localStorage.getItem('theme')`) to prevent hydration mismatches during server rendering.

---

## 5. Visual Dashboard Screenshots

The following screenshots illustrate the actual running interface:

### 1. Full Multi-Agent Investigation Cockpit
Shows the supervisor routing decision, specialist dossier tabs, synthesized RCA, and verified unified diff patch.
![Full Investigation Cockpit](assets/dashboard-full-investigation.png)

### 2. Dashboard Overview & Active Telemetry
Displays real-time incident counters, latency histograms, and system health status.
![Dashboard Overview](assets/dashboard-overview.png)

### 3. Specialist Agent Evidence Dossier
Detailed view of findings collected by Log, Code, DB, and Trace agents via read-only MCP tools.
![Specialist Dossier](assets/specialist-dossier.png)

### 4. Root Cause Analysis & Supporting Evidence
Synthesized root cause explanation with confidence score and supporting evidence items.
![RCA Detail](assets/rca-evidence-detail.png)

### 5. Mobile Responsive View
Clean, uncluttered layout on mobile viewports with collapsible navigation.
![Mobile Responsive](assets/mobile-responsive.png)

### 6. Settings & Theme Customization
Theme switching panel (Light, Dark, System) and backend connectivity indicators.
![Settings & Theme](assets/settings-theme.png)
