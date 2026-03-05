# Core_Architecture.md - System Infrastructure

# [Frontend: Antigravity UI]
# - Framework: React + TypeScript (Vite)
# - Animations: Framer Motion (motion/react) for "floating" feel.
# - Icons: Lucide-React (ShieldCheck, AlertTriangle, Home, etc.).
# - Style: Tailwind CSS with 'border-slate-200' and 'shadow-md' defaults.

# [Backend: Hybrid Data Layer]
# - Server: server.ts (Node/Bun) managing RESTful endpoints.
# - Local DB: SQLite (database.db) for high-speed user/report caching.
# - Cloud DB: Firebase Firestore (for cross-device report syncing).
# - Storage: Firebase Storage for 360° panoramas and defect evidence.

# [Routing Map]
# - / : LandingPage + AI Upload (Public)
# - /gallery : Defect Showcase (Auth Protected)
# - /admin : User & System Management (Admin Only)
# - /checkout : Stripe Premium Session