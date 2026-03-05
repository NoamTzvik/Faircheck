# FairCheck — Brand Identity & Customization Guide
### Antigravity Workspace · בדק בית חכם והוגן

---

## 🏷️ Brand Name

> **FairCheck**

**Hebrew tagline:** *בדק בית חכם והוגן*  
**English tagline:** *"Smart & Fair Home Inspection"*

The brand promise is built on two pillars: **fairness** (objective, unbiased AI decisions) and **clarity** (structured, actionable reports that protect both tenants and landlords). The name directly encodes this: *Fair* = unbiased results, *Check* = thorough inspection.

---

## 🎨 Color Palette

These are the exact colors used in the production codebase (Tailwind CSS utility classes).

### Primary Colors

| Name | Tailwind Token | Hex | Usage |
|---|---|---|---|
| **FairCheck Blue** | `blue-600` | `#2563EB` | Primary CTA buttons, logo icon bg, active links, analyze button, score chip |
| **Deep Slate** | `slate-900` | `#0F172A` | Wordmark text, admin badge bg, secondary CTA button, headings |
| **Background** | `slate-50` | `#F8FAFC` | App body background (`body { background-color: #f8fafc }`) |
| **Surface White** | `white` | `#FFFFFF` | Navbar, cards, modals, report container |

### Semantic / Status Colors

| State | Tailwind Token | Hex | Usage |
|---|---|---|---|
| **Score High (Good)** | `emerald-600` / `emerald-50` | `#059669` / `#ECFDF5` | Score ≥ 80 — green score badge |
| **Score Medium** | `yellow-600` / `yellow-50` | `#CA8A04` / `#FEFCE8` | Score 60–79 — yellow score badge |
| **Score Low (Bad)** | `red-600` / `red-50` | `#DC2626` / `#FEF2F2` | Score < 60 — red score badge |
| **Severity High** | `red-700` / `red-100` | `#B91C1C` / `#FEE2E2` | Defect card high severity |
| **Severity Medium** | `orange-700` / `orange-100` | `#C2410C` / `#FFEDD5` | Defect card medium severity |
| **Severity Low** | `yellow-700` / `yellow-100` | `#A16207` / `#FEF9C3` | Defect card low severity |
| **Error / Alert** | `red-600` / `red-50` | `#DC2626` / `#FEF2F2` | Error banners, blocked access screens |
| **Info Highlight** | `blue-50` / `blue-700` | `#EFF6FF` / `#1D4ED8` | Feature pill badges in hero section |
| **Neutral Meta** | `slate-500` | `#64748B` | Subtitles, metadata text, secondary labels |
| **Border Default** | `slate-200` | `#E2E8F0` | Card borders, nav border, table dividers |

---

## 🔤 Typography

### Font Stack

```css
font-family: "Heebo", ui-sans-serif, system-ui, sans-serif;
```

**Heebo** is the exclusive typeface — a Hebrew-first sans-serif that supports full RTL rendering.  
Loaded via Google Fonts: `Heebo:wght@300;400;500;700;900`

### Layout Direction

```css
body {
  direction: rtl;   /* Full right-to-left layout — Hebrew primary */
}
```

All layout, alignment, flex direction, and text are RTL by default.

### Type Scale (Tailwind)

| Role | Classes | Notes |
|---|---|---|
| Hero H1 | `text-4xl md:text-7xl font-black tracking-tight` | 36px → 72px, weight 900 |
| Section H2 | `text-3xl font-black tracking-tight` | 30px, weight 900 |
| Card Title | `text-xl font-black` | 20px, weight 900 |
| Body | `text-base` / `text-lg` | 16px / 18px |
| Meta / Caption | `text-sm` / `text-xs` | 14px / 12px |
| Label / Badge | `text-xs font-bold uppercase tracking-wider` | All-caps label style |

---

## 🧊 Antigravity Design System

FairCheck's "Antigravity" UI language is expressed through **Framer Motion** (`motion/react`) and Tailwind CSS — creating depth, float, and spatial motion.

### Motion Tokens

```typescript
// Standard card / element entry
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 0.5 }}

// Gallery card entry (scale pop)
initial={{ opacity: 0, scale: 0.9 }}
animate={{ opacity: 1, scale: 1 }}

// Result view entry (upward float)
initial={{ opacity: 0, y: 40 }}
animate={{ opacity: 1, y: 0 }}

// Exit transitions (AnimatePresence)
exit={{ opacity: 0, scale: 0.95 }}

// Upload → Result mode switch
mode="wait"   // inside AnimatePresence
```

### Shadow System (Tailwind)

```
shadow-sm    → Subtle nav elements, secondary cards
shadow-md    → Gallery cards (default float state)
shadow-lg    → Primary CTA buttons
shadow-xl    → Hover state on CTA buttons, upload button hover
```

### Hover / Lift Pattern

```css
/* Card image zoom on hover (antigravity lift metaphor) */
transition-all duration-500 group-hover:scale-110

/* CTA button depth lift */
hover:shadow-xl transition-all

/* Nav link state */
hover:text-blue-600 transition-colors
```

### Border Radius Tokens

```
rounded-lg    → 8px   → Buttons (standard)
rounded-xl    → 12px  → Cards, file upload zone, error banners
rounded-2xl   → 16px  → Gallery cards, result containers
rounded-3xl   → 24px  → Admin table wrapper, premium sections
rounded-full  → 999px → Analyze button (pill), avatar circles, feature badges
```

---

## 🖼️ Logo Specification

### Logo Mark

```jsx
<div className="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center text-white">
  <ShieldCheck className="w-5 h-5" />
</div>
<span className="text-xl font-black tracking-tight text-slate-900">FairCheck</span>
```

- **Icon:** `ShieldCheck` (Lucide React) — symbolizes verified protection
- **Icon container:** `bg-blue-600` square with `rounded-lg`, white icon at `w-5 h-5`
- **Wordmark:** `font-black` (900), `tracking-tight`, `text-slate-900`

### Logo Usage Rules

- Always use `ShieldCheck` icon — never substitute with another icon
- Maintain icon-to-wordmark horizontal layout in the nav
- On `bg-blue-600` backgrounds, invert icon to white, wordmark to white
- Minimum clear space: equal to the icon container width on all sides
- Do not apply gradients, rotations, or distortions to either element

---

## 🧩 Component Inventory

### Buttons

| Variant | Classes | Usage |
|---|---|---|
| **Primary CTA** | `bg-blue-600 hover:bg-blue-700 text-white rounded-full shadow-lg hover:shadow-xl font-bold` | Analyze, Upload |
| **Secondary Dark** | `bg-slate-900 hover:bg-slate-800 text-white rounded-xl shadow-lg font-bold` | Register, Premium CTA |
| **Ghost Text** | `text-slate-600 hover:text-blue-600 font-bold transition-colors` | Login, Back |
| **Danger Icon** | `p-2 text-slate-400 hover:text-red-600 hover:bg-red-50 rounded-lg` | Logout button |

### Status Badges (Severity Pills)

```jsx
// High severity
<span className="bg-red-100 text-red-700 border border-red-200 ...">גבוהה</span>

// Medium severity  
<span className="bg-orange-100 text-orange-700 border border-orange-200 ...">בינונית</span>

// Low severity
<span className="bg-yellow-100 text-yellow-700 border border-yellow-200 ...">נמוכה</span>

// Admin role badge
<span className="bg-slate-900 text-white ... rounded-full">מנהל</span>

// User role badge
<span className="bg-slate-100 text-slate-600 ... rounded-full">משתמש</span>
```

### Score Badge Colors

```typescript
score >= 80  →  "text-emerald-600 bg-emerald-50 border-emerald-200"   // Green: Good
score >= 60  →  "text-yellow-600 bg-yellow-50 border-yellow-200"       // Yellow: Fair
score < 60   →  "text-red-600 bg-red-50 border-red-200"               // Red: Poor
```

---

## 🌐 Responsive Breakpoints

```
Default (mobile):   < 768px  → Single column, stacked layout, hidden nav links
md:                 ≥ 768px  → Desktop nav visible, row layouts, larger hero text
lg:                 ≥ 1024px → 3-col gallery grid
xl:                 ≥ 1280px → 4-col gallery grid, max-w-7xl centered containers
```

---

## 📱 Spacing System

Based on Tailwind's 4px base unit:

```
p-2 / gap-2   →  8px    → Icon padding, tight internal spacing
p-4 / gap-4   →  16px   → Card padding, button icon gap
p-6 / gap-6   →  24px   → Section padding, gallery gap
p-8           →  32px   → Hero padding top
py-12         →  48px   → Page section vertical padding
py-20 / pt-20 →  80px   → Hero top spacing, empty state padding
```

---

## 📄 PDF Export

The `ReportView` component supports **PDF download** via `html2canvas` + `jsPDF`:

- File name: `faircheck-report.pdf`
- Format: A4 portrait, full-page PNG capture at `scale: 2` for retina quality
- Background: `#ffffff` (forced white for print)
- Triggered by download button inside `ReportView`

---

## 🔗 Tech Stack Reference

| Layer | Technology |
|---|---|
| Framework | React 18 + TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS v4 (via `@import "tailwindcss"`) |
| Animation | Framer Motion (`motion/react`) |
| Routing | React Router v6 |
| AI | Google Gemini (`@google/genai`) |
| Auth + DB | Firebase (optional) + SQLite local DB |
| Icons | Lucide React |
| Payments | Stripe.js |
| PDF Export | html2canvas + jsPDF |

---

*Brand & Customization Guide Version: 2.0.0 | Source: FairCheck – בדק בית חכם.zip*
