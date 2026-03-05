# Data_Schema.md - Persistence Layers

# [1. SQLite User Table]
# (Comment: Local storage for auth and role-based access)
CREATE TABLE users (
    id TEXT PRIMARY KEY,          -- UUID/Firebase UID
    fullName TEXT NOT NULL,       -- Hebrew Name
    email TEXT UNIQUE NOT NULL,   -- Validated via API
    isAdmin BOOLEAN DEFAULT 0,    -- /admin access
    isPremium BOOLEAN DEFAULT 0,  -- Premium report access
    createdAt TIMESTAMP           -- Registration date
);

# [2. Inspection Reports Table]
# (Comment: Cache for AI results to reduce API costs)
CREATE TABLE reports (
    id TEXT PRIMARY KEY,
    userId TEXT,
    propertyScore INTEGER,
    reportData JSON,              -- Full Gemini AnalysisResult
    marketLeadScore REAL,         -- High severity = High lead value
    timestamp DATETIME
);

# [3. Authentication Flow]
# - LocalStorage: Store 'faircheck_user' for persistent sessions.
# - Nodemailer: Trigger verification email upon registration.