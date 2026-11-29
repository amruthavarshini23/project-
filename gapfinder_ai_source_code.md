# GapFinder AI — Complete Source Code

This document contains the complete, verbatim source code for all 18 files in the **GapFinder AI** application.

---

## `package.json`

````json
{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx server.ts",
    "start": "node server.ts",
    "build": "vite build",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^3.6.1",
    "@tailwindcss/vite": "^4.3.3",
    "@types/better-sqlite3": "^9.6.0",
    "@vitejs/plugin-react": "^6.1.1",
    "better-sqlite3": "^13.2.0",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "unpdf": "^2.2.3",
    "vite": "^8.3.0"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "@types/express": "^4.17.21"
  }
}
````

## `metadata.json`

````json
{
  "name": "GapFinder AI",
  "description": "Diagnostic RAG study platform that maps your syllabus and past papers, quizzes you with source citations, diagnoses weak topics, and builds an adaptive revision plan.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}
````

## `index.html`

````html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GapFinder AI — Diagnostic Study & Revision Engine</title>
    <meta name="description" content="Diagnostic RAG study platform that maps your syllabus and past papers, quizzes you with source citations, diagnoses weak topics, and builds an adaptive revision plan." />
    <meta property="og:title" content="GapFinder AI — Diagnostic Study & Revision Engine" />
    <meta property="og:description" content="Diagnostic RAG study platform that maps your syllabus and past papers, quizzes you with source citations, diagnoses weak topics, and builds an adaptive revision plan." />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,600;12..96,700&family=IBM+Plex+Mono:wght@400;500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  </head>
  <body class="bg-slate-50 text-slate-900 antialiased selection:bg-blue-100 selection:text-blue-900">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
````

## `README.md`

````markdown
# GapFinder AI — Diagnostic Study & Revision Engine

GapFinder AI is a Retrieval-Augmented Generation (RAG) diagnostic study workspace. Rather than waiting for students to ask open-ended questions, it ingests a student's **syllabus**, **study notes**, and **past exam papers**, maps exam weight across the curriculum, tests the student with source-cited questions, diagnoses weak/medium/strong topics, and maintains a priority-ordered revision plan that updates as the student improves.

## Core Diagnostic Loop

1. **Upload Materials**: Ingest PDFs (parsed page-by-page) or text for `syllabus`, `notes`, and `past_paper` documents.
2. **Build Topic Map**: Extracts syllabus units and subtopics, then embeds past-paper questions (`gemini-embedding-2`) and maps them to units by cosine similarity to show exam frequency.
3. **Grounded Diagnostic Quiz**: Retrieves top-K excerpts per topic via vector similarity and generates MCQ + short-answer questions strictly from those excerpts with explicit citations.
4. **Gap Report (Primary Output)**: Classifies every topic as **Weak**, **Medium**, or **Strong** with concrete diagnostic reasons grounded in missed questions.
5. **Adaptive Revision Plan**: Orders study blocks by weakness severity and past-paper frequency within the student's available days and daily study hours, automatically rebalancing after re-tests.
6. **Explain-This-Topic (Material-Only RAG)**: Answers questions exclusively from retrieved excerpts, visibly separating Step 1 (Retrieval) from Step 2 (Generation).
7. **Progress Trajectory**: Tracks score progression across diagnostic attempts.

## Retrieval vs. Generation Separation

- **Stage 1 — Ingestion & Vector Indexing (`server/db.ts`, `server/rag.ts`)**: Materials are chunked along chapter, section, and page boundaries and embedded into SQLite using `gemini-embedding-2`.
- **Stage 2 — Pure Retrieval (`retrieveRelevantChunks`)**: Queries are embedded and ranked solely by cosine similarity against the student's stored chunks—returning `chunkId`, `materialTitle`, `sectionLabel`, and similarity score before any generative call runs.
- **Stage 3 — Grounded Generation (`gemini-4-hydrogen`)**: Only retrieved excerpts are injected into constrained prompts with structured JSON schemas and strict refusal instructions when uploaded materials lack coverage.

## Demo Login Credentials

- **Email**: `alex.rivera@university.edu`
- **Password**: `gapfinder2026`
- Or click **Sign in with Demo Student (1-Click)** on the sign-in screen.

## Running Locally

```bash
npm install
npm run dev
```

Production build & start:

```bash
npm run build
NODE_ENV=production npm start
```

Configure `GEMINI_API_KEY` in your environment before running.
````

## `server.ts`

````ts
import crypto from 'node:crypto';
import path from 'node:path';
import dotenv from 'dotenv';
import express from 'express';
import { createServer as createViteServer } from 'vite';
import {
  createSessionToken,
  hashPassword,
  requireAuth,
  verifyPassword,
  type AuthenticatedRequest,
} from './server/auth.ts';
import {
  chunkTextIntoSections,
  db,
  ensureDemoSeeded,
  getAttemptsForUser,
  getChunksForUser,
  getMaterialsForUser,
  getRevisionPlanForUser,
  getTopicsForUser,
  getUserById,
  seedSamplePackForUser,
} from './server/db.ts';
import {
  buildTopicMapFromUserMaterials,
  embedTexts,
  evaluateAndDiagnoseQuiz,
  explainTopicFromMaterialsOnly,
  extractTextFromPdfBuffer,
  generateAdaptiveRevisionPlan,
  generateDiagnosticQuiz,
} from './server/rag.ts';
import { DEMO_STUDENT } from './server/seedData.ts';
import type { MaterialCategory, QuizQuestion, RevisionPlan } from './src/types/gapfinder.ts';

dotenv.config();
ensureDemoSeeded();

const app = express();
app.use(express.json({ limit: '25mb' }));

function buildSnapshot(userId: string) {
  const user = getUserById(userId);
  if (!user) return null;
  const materials = getMaterialsForUser(userId);
  const topics = getTopicsForUser(userId);
  const attempts = getAttemptsForUser(userId);
  const revisionPlan = getRevisionPlanForUser(userId);
  const chunks = getChunksForUser(userId);
  return {
    user,
    materials,
    topics,
    attempts,
    revisionPlan,
    chunkStats: {
      totalChunks: chunks.length,
      embeddedChunks: chunks.filter((c) => c.hasEmbedding).length,
    },
  };
}

// Health check
app.get('/api/health', (_req, res) => {
  res.json({ ok: true });
});

// Auth: Login
app.post('/api/auth/login', (req, res) => {
  try {
    const { email, password } = req.body as { email?: string; password?: string };
    if (!email || !password) {
      res.status(400).json({ error: 'Email and password are required.' });
      return;
    }

    const row = db
      .prepare('SELECT id, name, email, password_hash, role, created_at FROM users WHERE email = ?')
      .get(email.trim().toLowerCase()) as
      | {
          id: string;
          name: string;
          email: string;
          password_hash: string;
          role: 'student' | 'teacher';
          created_at: string;
        }
      | undefined;

    if (!row || !verifyPassword(password, row.password_hash)) {
      res.status(401).json({ error: 'Invalid email or password.' });
      return;
    }

    const user = {
      id: row.id,
      name: row.name,
      email: row.email,
      role: row.role,
      createdAt: row.created_at,
    };
    const token = createSessionToken(user);
    res.json({ token, snapshot: buildSnapshot(user.id) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Login failed.' });
  }
});

// Auth: Register new student account
app.post('/api/auth/register', (req, res) => {
  try {
    const { name, email, password, loadSamplePack } = req.body as {
      name?: string;
      email?: string;
      password?: string;
      loadSamplePack?: boolean;
    };
    if (!name?.trim() || !email?.trim() || !password || password.length < 6) {
      res.status(400).json({ error: 'Name, valid email, and password (6+ chars) are required.' });
      return;
    }

    const normalizedEmail = email.trim().toLowerCase();
    const existing = db.prepare('SELECT id FROM users WHERE email = ?').get(normalizedEmail);
    if (existing) {
      res.status(409).json({ error: 'An account with this email already exists.' });
      return;
    }

    const userId = `user-${crypto.randomUUID().slice(0, 10)}`;
    const now = new Date().toISOString();
    const passwordHash = hashPassword(password);

    const tx = db.transaction(() => {
      db.prepare(`
        INSERT INTO users (id, name, email, password_hash, role, created_at)
        VALUES (?, ?, ?, ?, ?, ?)
      `).run(userId, name.trim(), normalizedEmail, passwordHash, 'student', now);

      if (loadSamplePack) {
        seedSamplePackForUser(userId, false);
      }
    });
    tx();

    const user = getUserById(userId)!;
    const token = createSessionToken(user);
    res.status(201).json({ token, snapshot: buildSnapshot(userId) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Registration failed.' });
  }
});

// Auth: Demo 1-click access
app.post('/api/auth/demo', (_req, res) => {
  try {
    ensureDemoSeeded();
    const user = getUserById(DEMO_STUDENT.id);
    if (!user) {
      res.status(500).json({ error: 'Demo profile unavailable.' });
      return;
    }
    const token = createSessionToken(user);
    res.json({ token, snapshot: buildSnapshot(user.id) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Demo sign-in failed.' });
  }
});

// Workspace Snapshot
app.get('/api/workspace', requireAuth, (req: AuthenticatedRequest, res) => {
  const snapshot = buildSnapshot(req.authUserId!);
  if (!snapshot) {
    res.status(404).json({ error: 'User workspace not found.' });
    return;
  }
  res.json(snapshot);
});

// Load Sample Biology Pack into an empty account
app.post('/api/materials/load-sample', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const existing = getMaterialsForUser(userId);
    if (existing.length === 0) {
      seedSamplePackForUser(userId, false);
    }
    res.json(buildSnapshot(userId));
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Could not load sample pack.' });
  }
});

// Upload Material (PDF base64 or raw text)
app.post('/api/materials', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { title, category, sourceType, textContent, pdfBase64 } = req.body as {
      title?: string;
      category?: MaterialCategory;
      sourceType?: 'pdf' | 'text';
      textContent?: string;
      pdfBase64?: string;
    };

    const validCategories: MaterialCategory[] = ['syllabus', 'notes', 'past_paper'];
    if (!title?.trim() || !category || !validCategories.includes(category)) {
      res.status(400).json({ error: 'Title and valid material category (syllabus, notes, past_paper) are required.' });
      return;
    }

    let extractedText = '';
    if (sourceType === 'pdf' && pdfBase64) {
      const cleanB64 = pdfBase64.includes(',') ? pdfBase64.split(',')[1] : pdfBase64;
      const bytes = Uint8Array.from(Buffer.from(cleanB64, 'base64'));
      extractedText = await extractTextFromPdfBuffer(bytes);
    } else if (textContent) {
      extractedText = textContent.trim();
    }

    if (!extractedText || extractedText.length < 20) {
      res.status(400).json({ error: 'Uploaded material contains too little readable text (minimum 20 characters).' });
      return;
    }

    const sections = chunkTextIntoSections(extractedText, title.trim(), category);
    const chunkTexts = sections.map((s) => `[${title.trim()} | ${s.sectionLabel}]\n${s.content}`);

    // Compute real Gemini embeddings for every uploaded chunk during ingestion
    const vectors = await embedTexts(chunkTexts);

    const materialId = `mat-${crypto.randomUUID().slice(0, 10)}`;
    const now = new Date().toISOString();

    const tx = db.transaction(() => {
      db.prepare(`
        INSERT INTO materials (id, user_id, title, category, source_type, raw_text, char_count, chunk_count, created_at)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
      `).run(
        materialId,
        userId,
        title.trim(),
        category,
        sourceType === 'pdf' ? 'pdf' : 'text',
        extractedText,
        extractedText.length,
        sections.length,
        now,
      );

      const insertChunk = db.prepare(`
        INSERT INTO chunks (id, material_id, user_id, material_title, category, section_label, content, embedding_json, created_at)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
      `);

      for (let i = 0; i < sections.length; i++) {
        insertChunk.run(
          `chk-${crypto.randomUUID().slice(0, 10)}`,
          materialId,
          userId,
          title.trim(),
          category,
          sections[i].sectionLabel,
          sections[i].content,
          JSON.stringify(vectors[i] ?? []),
          now,
        );
      }
    });
    tx();

    res.status(201).json(buildSnapshot(userId));
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Material ingestion failed.' });
  }
});

// Delete Material
app.delete('/api/materials/:id', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const materialId = req.params.id;
    const tx = db.transaction(() => {
      db.prepare('DELETE FROM chunks WHERE material_id = ? AND user_id = ?').run(materialId, userId);
      db.prepare('DELETE FROM materials WHERE id = ? AND user_id = ?').run(materialId, userId);
    });
    tx();
    res.json(buildSnapshot(userId));
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to delete material.' });
  }
});

// Build / Rebuild Topic Map & Past Paper Mapping via RAG
app.post('/api/topics/build', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const topics = await buildTopicMapFromUserMaterials(userId);
    res.json({ topics, snapshot: buildSnapshot(userId) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to build topic map.' });
  }
});

// Generate Grounded Diagnostic Quiz
app.post('/api/quiz/generate', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { focusTopicIds, questionCount } = req.body as {
      focusTopicIds?: string[];
      questionCount?: number;
    };
    const result = await generateDiagnosticQuiz(
      userId,
      Array.isArray(focusTopicIds) ? focusTopicIds : [],
      typeof questionCount === 'number' ? questionCount : 6,
    );
    res.json(result);
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate diagnostic quiz.' });
  }
});

// Evaluate Quiz Submission & Update Gap Report + Revision Plan
app.post('/api/quiz/submit', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { mode, questions, answers } = req.body as {
      mode?: 'full_diagnostic' | 'targeted_retest';
      questions?: QuizQuestion[];
      answers?: Record<string, string>;
    };

    if (!Array.isArray(questions) || questions.length === 0) {
      res.status(400).json({ error: 'Quiz questions payload is required.' });
      return;
    }

    const result = await evaluateAndDiagnoseQuiz(
      userId,
      mode === 'targeted_retest' ? 'targeted_retest' : 'full_diagnostic',
      questions,
      answers ?? {},
    );

    res.json({
      ...result,
      snapshot: buildSnapshot(userId),
    });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to evaluate quiz.' });
  }
});

// Generate / Rebalance Personalized Revision Plan
app.post('/api/plan/generate', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { daysAvailable, hoursPerDay } = req.body as {
      daysAvailable?: number;
      hoursPerDay?: number;
    };
    const plan = await generateAdaptiveRevisionPlan(
      userId,
      typeof daysAvailable === 'number' ? daysAvailable : 5,
      typeof hoursPerDay === 'number' ? hoursPerDay : 2,
    );
    res.json({ plan, snapshot: buildSnapshot(userId) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate revision plan.' });
  }
});

// Toggle Revision Task Completion
app.patch('/api/plan/tasks/:taskId', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { taskId } = req.params;
    const { completed } = req.body as { completed?: boolean };
    const plan = getRevisionPlanForUser(userId);
    if (!plan) {
      res.status(404).json({ error: 'Revision plan not found.' });
      return;
    }

    const updatedTasks = plan.tasks.map((t) =>
      t.id === taskId ? { ...t, completed: Boolean(completed) } : t,
    );
    const updatedPlan: RevisionPlan = {
      ...plan,
      tasks: updatedTasks,
      updatedAt: new Date().toISOString(),
    };

    db.prepare('UPDATE revision_plans SET tasks_json = ?, updated_at = ? WHERE user_id = ?').run(
      JSON.stringify(updatedTasks),
      updatedPlan.updatedAt,
      userId,
    );

    res.json({ plan: updatedPlan, snapshot: buildSnapshot(userId) });
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to update task.' });
  }
});

// Explain-This-Topic Grounded RAG Tutor
app.post('/api/explain', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { topicTitle, question } = req.body as { topicTitle?: string; question?: string };
    if (!question?.trim()) {
      res.status(400).json({ error: 'Please enter a topic or question to explain.' });
      return;
    }
    const result = await explainTopicFromMaterialsOnly(
      userId,
      topicTitle?.trim() || 'General Course Material',
      question.trim(),
    );
    res.json(result);
  } catch (err) {
    res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate explanation.' });
  }
});

async function startServer() {
  const PORT = Number(process.env.PORT) || 3000;
  const isProd = process.env.NODE_ENV === 'production';

  if (!isProd) {
    const vite = await createViteServer({
      server: { middlewareMode: true },
      appType: 'spa',
    });
    app.use(vite.middlewares);
  } else {
    const distDir = path.resolve(process.cwd(), 'dist');
    app.use(express.static(distDir));
    app.get('*', (_req, res) => {
      res.sendFile(path.join(distDir, 'index.html'));
    });
  }

  app.listen(PORT, '0.0.0.0', () => {
    console.log(`GapFinder AI server running on http://0.0.0.0:${PORT}`);
  });
}

startServer().catch((err) => {
  console.error('Failed to start server:', err);
  process.exit(1);
});
````

## `server/auth.ts`

````ts
import crypto from 'node:crypto';
import type { NextFunction, Request, Response } from 'express';
import type { UserProfile } from '../src/types/gapfinder.ts';

const EPHEMERAL_SECRET = crypto.randomBytes(32).toString('hex');

function getSessionSecret(): string {
  return process.env.SESSION_SECRET && process.env.SESSION_SECRET.trim().length >= 16
    ? process.env.SESSION_SECRET.trim()
    : EPHEMERAL_SECRET;
}

export function hashPassword(password: string): string {
  const salt = crypto.randomBytes(16).toString('hex');
  const derived = crypto.scryptSync(password, salt, 64).toString('hex');
  return `${salt}:${derived}`;
}

export function verifyPassword(password: string, storedHash: string): boolean {
  const parts = storedHash.split(':');
  if (parts.length !== 2) return false;
  const [salt, keyHex] = parts;
  if (!salt || !keyHex) return false;
  const derived = crypto.scryptSync(password, salt, 64);
  const storedBuf = Buffer.from(keyHex, 'hex');
  if (derived.length !== storedBuf.length) return false;
  return crypto.timingSafeEqual(derived, storedBuf);
}

interface TokenPayload {
  userId: string;
  email: string;
  exp: number;
}

export function createSessionToken(user: UserProfile): string {
  const payload: TokenPayload = {
    userId: user.id,
    email: user.email,
    exp: Date.now() + 1000 * 60 * 60 * 24 * 7,
  };
  const encoded = Buffer.from(JSON.stringify(payload), 'utf8').toString('base64url');
  const sig = crypto
    .createHmac('sha256', getSessionSecret())
    .update(encoded)
    .digest('base64url');
  return `${encoded}.${sig}`;
}

export function verifySessionToken(token: string): TokenPayload | null {
  const parts = token.split('.');
  if (parts.length !== 2) return null;
  const [encoded, sig] = parts;
  if (!encoded || !sig) return null;
  const expectedSig = crypto
    .createHmac('sha256', getSessionSecret())
    .update(encoded)
    .digest('base64url');

  const sigBuf = Buffer.from(sig, 'utf8');
  const expectedBuf = Buffer.from(expectedSig, 'utf8');
  if (sigBuf.length !== expectedBuf.length) return null;
  if (!crypto.timingSafeEqual(sigBuf, expectedBuf)) return null;

  try {
    const parsed = JSON.parse(Buffer.from(encoded, 'base64url').toString('utf8')) as TokenPayload;
    if (!parsed.userId || !parsed.exp || parsed.exp < Date.now()) {
      return null;
    }
    return parsed;
  } catch {
    return null;
  }
}

export interface AuthenticatedRequest extends Request {
  authUserId?: string;
}

export function requireAuth(req: AuthenticatedRequest, res: Response, next: NextFunction): void {
  const header = req.headers.authorization;
  if (!header || !header.startsWith('Bearer ')) {
    res.status(401).json({ error: 'Authentication required. Please sign in.' });
    return;
  }
  const token = header.slice(7).trim();
  const payload = verifySessionToken(token);
  if (!payload) {
    res.status(401).json({ error: 'Session expired or invalid. Please sign in again.' });
    return;
  }
  req.authUserId = payload.userId;
  next();
}
````

## `server/db.ts`

````ts
import crypto from 'node:crypto';
import fs from 'node:fs';
import path from 'node:path';
import Database from 'better-sqlite3';
import { hashPassword } from './auth.ts';
import {
  DEMO_STUDENT,
  INITIAL_DEMO_ATTEMPT,
  INITIAL_DEMO_PLAN,
  INITIAL_DEMO_TOPICS,
  SAMPLE_MATERIALS,
} from './seedData.ts';
import type {
  MaterialCategory,
  MaterialChunk,
  QuizAttempt,
  RevisionPlan,
  StudyMaterial,
  TopicNode,
  UserProfile,
} from '../src/types/gapfinder.ts';

const DATA_DIR = path.resolve(process.cwd(), 'data');
fs.mkdirSync(DATA_DIR, { recursive: true });

const DB_PATH = path.join(DATA_DIR, 'gapfinder.db');
export const db = new Database(DB_PATH);
db.pragma('journal_mode = WAL');

db.exec(`
  CREATE TABLE IF NOT EXISTS users (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'student',
    created_at TEXT NOT NULL
  );

  CREATE TABLE IF NOT EXISTS materials (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    title TEXT NOT NULL,
    category TEXT NOT NULL,
    source_type TEXT NOT NULL,
    raw_text TEXT NOT NULL,
    char_count INTEGER NOT NULL,
    chunk_count INTEGER NOT NULL,
    created_at TEXT NOT NULL
  );

  CREATE TABLE IF NOT EXISTS chunks (
    id TEXT PRIMARY KEY,
    material_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    material_title TEXT NOT NULL,
    category TEXT NOT NULL,
    section_label TEXT NOT NULL,
    content TEXT NOT NULL,
    embedding_json TEXT NOT NULL DEFAULT '[]',
    created_at TEXT NOT NULL
  );

  CREATE TABLE IF NOT EXISTS topics (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    code TEXT NOT NULL,
    title TEXT NOT NULL,
    subtopics_json TEXT NOT NULL,
    past_paper_count INTEGER NOT NULL DEFAULT 0,
    mapped_questions_json TEXT NOT NULL DEFAULT '[]',
    mastery_status TEXT NOT NULL DEFAULT 'untested',
    accuracy_pct REAL,
    diagnostic_reason TEXT NOT NULL DEFAULT '',
    last_tested_at TEXT
  );

  CREATE TABLE IF NOT EXISTS quiz_attempts (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    mode TEXT NOT NULL,
    focus_topic_ids_json TEXT NOT NULL,
    overall_score_pct REAL NOT NULL,
    total_questions INTEGER NOT NULL,
    correct_count INTEGER NOT NULL,
    items_json TEXT NOT NULL,
    created_at TEXT NOT NULL
  );

  CREATE TABLE IF NOT EXISTS revision_plans (
    id TEXT PRIMARY KEY,
    user_id TEXT UNIQUE NOT NULL,
    days_available INTEGER NOT NULL,
    hours_per_day REAL NOT NULL,
    generated_from_attempt_id TEXT,
    summary TEXT NOT NULL,
    tasks_json TEXT NOT NULL,
    updated_at TEXT NOT NULL
  );
`);

export function chunkTextIntoSections(
  rawText: string,
  materialTitle: string,
  category: MaterialCategory,
): Array<{ sectionLabel: string; content: string }> {
  const normalized = rawText.replace(/\r\n/g, '\n').trim();
  if (!normalized) return [];

  const lines = normalized.split('\n');
  const sections: Array<{ sectionLabel: string; content: string }> = [];
  let currentLabel = category === 'past_paper' ? 'Exam Section' : 'General Section';
  let currentChapter = '';
  let buffer: string[] = [];

  const flushBuffer = () => {
    const joined = buffer.join('\n').trim();
    if (!joined) {
      buffer = [];
      return;
    }
    if (joined.length <= 1050) {
      sections.push({ sectionLabel: currentLabel, content: joined });
    } else {
      const paragraphs = joined.split(/\n{2,}/);
      let chunkBuf = '';
      let partIdx = 1;
      for (const para of paragraphs) {
        if (chunkBuf && chunkBuf.length + para.length + 2 > 950) {
          sections.push({
            sectionLabel: `${currentLabel} (Part ${partIdx})`,
            content: chunkBuf.trim(),
          });
          partIdx += 1;
          chunkBuf = para;
        } else {
          chunkBuf = chunkBuf ? `${chunkBuf}\n\n${para}` : para;
        }
      }
      if (chunkBuf.trim()) {
        sections.push({
          sectionLabel: partIdx > 1 ? `${currentLabel} (Part ${partIdx})` : currentLabel,
          content: chunkBuf.trim(),
        });
      }
    }
    buffer = [];
  };

  for (const line of lines) {
    const trimmed = line.trim();
    if (/^(Chapter|Unit|Module|Part)\s+\d+/i.test(trimmed) || /^---\s*Page\s+\d+\s*---$/i.test(trimmed)) {
      flushBuffer();
      currentChapter = trimmed.replace(/^---\s*|\s*---$/g, '');
      currentLabel = currentChapter;
      buffer.push(line);
      continue;
    }
    if (
      /^(Section\s+[\d.]+|Question\s+\d+|Topic\s+\d+|#{1,3}\s+)/i.test(trimmed)
    ) {
      flushBuffer();
      const cleanHeader = trimmed.replace(/^#{1,3}\s+/, '');
      currentLabel =
        currentChapter && !cleanHeader.toLowerCase().includes(currentChapter.toLowerCase())
          ? `${currentChapter} · ${cleanHeader}`
          : cleanHeader;
      buffer.push(line);
      continue;
    }
    buffer.push(line);
  }

  flushBuffer();
  if (sections.length === 0) {
    return [{ sectionLabel: `${materialTitle} · Excerpt 1`, content: normalized.slice(0, 1200) }];
  }
  return sections;
}

export function seedSamplePackForUser(userId: string, includeDemoDiagnosis: boolean): void {
  const now = new Date().toISOString();
  const insertMaterial = db.prepare(`
    INSERT INTO materials (id, user_id, title, category, source_type, raw_text, char_count, chunk_count, created_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
  `);
  const insertChunk = db.prepare(`
    INSERT INTO chunks (id, material_id, user_id, material_title, category, section_label, content, embedding_json, created_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
  `);

  for (const mat of SAMPLE_MATERIALS) {
    const matId = includeDemoDiagnosis ? mat.id : `${mat.id}-${crypto.randomUUID().slice(0, 8)}`;
    const parsedChunks = chunkTextIntoSections(mat.rawText, mat.title, mat.category);
    insertMaterial.run(
      matId,
      userId,
      mat.title,
      mat.category,
      mat.sourceType,
      mat.rawText,
      mat.rawText.length,
      parsedChunks.length,
      now,
    );
    for (const chunk of parsedChunks) {
      insertChunk.run(
        crypto.randomUUID(),
        matId,
        userId,
        mat.title,
        mat.category,
        chunk.sectionLabel,
        chunk.content,
        '[]',
        now,
      );
    }
  }

  const insertTopic = db.prepare(`
    INSERT INTO topics (id, user_id, code, title, subtopics_json, past_paper_count, mapped_questions_json, mastery_status, accuracy_pct, diagnostic_reason, last_tested_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
  `);

  for (const topic of INITIAL_DEMO_TOPICS) {
    const topicId = includeDemoDiagnosis ? topic.id : `${topic.id}-${crypto.randomUUID().slice(0, 6)}`;
    insertTopic.run(
      topicId,
      userId,
      topic.code,
      topic.title,
      JSON.stringify(topic.subtopics),
      topic.pastPaperCount,
      JSON.stringify(topic.mappedQuestions),
      includeDemoDiagnosis ? topic.masteryStatus : 'untested',
      includeDemoDiagnosis ? topic.accuracyPct : null,
      includeDemoDiagnosis ? topic.diagnosticReason : 'Loaded from syllabus. Take a diagnostic quiz to evaluate mastery.',
      includeDemoDiagnosis ? topic.lastTestedAt : null,
    );
  }

  if (includeDemoDiagnosis) {
    db.prepare(`
      INSERT INTO quiz_attempts (id, user_id, mode, focus_topic_ids_json, overall_score_pct, total_questions, correct_count, items_json, created_at)
      VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
    `).run(
      INITIAL_DEMO_ATTEMPT.id,
      userId,
      INITIAL_DEMO_ATTEMPT.mode,
      JSON.stringify(INITIAL_DEMO_ATTEMPT.focusTopicIds),
      INITIAL_DEMO_ATTEMPT.overallScorePct,
      INITIAL_DEMO_ATTEMPT.totalQuestions,
      INITIAL_DEMO_ATTEMPT.correctCount,
      JSON.stringify(INITIAL_DEMO_ATTEMPT.items),
      INITIAL_DEMO_ATTEMPT.createdAt,
    );

    db.prepare(`
      INSERT INTO revision_plans (id, user_id, days_available, hours_per_day, generated_from_attempt_id, summary, tasks_json, updated_at)
      VALUES (?, ?, ?, ?, ?, ?, ?, ?)
    `).run(
      INITIAL_DEMO_PLAN.id,
      userId,
      INITIAL_DEMO_PLAN.daysAvailable,
      INITIAL_DEMO_PLAN.hoursPerDay,
      INITIAL_DEMO_PLAN.generatedFromAttemptId,
      INITIAL_DEMO_PLAN.summary,
      JSON.stringify(INITIAL_DEMO_PLAN.tasks),
      INITIAL_DEMO_PLAN.updatedAt,
    );
  }
}

export function ensureDemoSeeded(): void {
  const existing = db
    .prepare('SELECT id FROM users WHERE email = ?')
    .get(DEMO_STUDENT.email) as { id: string } | undefined;

  if (!existing) {
    const tx = db.transaction(() => {
      db.prepare(`
        INSERT INTO users (id, name, email, password_hash, role, created_at)
        VALUES (?, ?, ?, ?, ?, ?)
      `).run(
        DEMO_STUDENT.id,
        DEMO_STUDENT.name,
        DEMO_STUDENT.email,
        hashPassword(DEMO_STUDENT.password),
        DEMO_STUDENT.role,
        '2026-11-28T15:00:00.000Z',
      );
      seedSamplePackForUser(DEMO_STUDENT.id, true);
    });
    tx();
  }
}

export function getUserById(userId: string): UserProfile | null {
  const row = db
    .prepare('SELECT id, name, email, role, created_at FROM users WHERE id = ?')
    .get(userId) as
    | { id: string; name: string; email: string; role: 'student' | 'teacher'; created_at: string }
    | undefined;
  if (!row) return null;
  return {
    id: row.id,
    name: row.name,
    email: row.email,
    role: row.role,
    createdAt: row.created_at,
  };
}

export function getMaterialsForUser(userId: string): StudyMaterial[] {
  const rows = db
    .prepare(
      'SELECT id, user_id, title, category, source_type, char_count, chunk_count, created_at FROM materials WHERE user_id = ? ORDER BY created_at DESC',
    )
    .all(userId) as Array<{
    id: string;
    user_id: string;
    title: string;
    category: MaterialCategory;
    source_type: 'pdf' | 'text';
    char_count: number;
    chunk_count: number;
    created_at: string;
  }>;
  return rows.map((r) => ({
    id: r.id,
    userId: r.user_id,
    title: r.title,
    category: r.category,
    sourceType: r.source_type,
    charCount: r.char_count,
    chunkCount: r.chunk_count,
    createdAt: r.created_at,
  }));
}

export function getChunksForUser(userId: string): Array<MaterialChunk & { embedding: number[] }> {
  const rows = db
    .prepare(
      'SELECT id, material_id, user_id, material_title, category, section_label, content, embedding_json, created_at FROM chunks WHERE user_id = ?',
    )
    .all(userId) as Array<{
    id: string;
    material_id: string;
    user_id: string;
    material_title: string;
    category: MaterialCategory;
    section_label: string;
    content: string;
    embedding_json: string;
    created_at: string;
  }>;

  return rows.map((r) => {
    let embedding: number[] = [];
    try {
      embedding = JSON.parse(r.embedding_json) as number[];
    } catch {
      embedding = [];
    }
    return {
      id: r.id,
      materialId: r.material_id,
      userId: r.user_id,
      materialTitle: r.material_title,
      category: r.category,
      sectionLabel: r.section_label,
      content: r.content,
      hasEmbedding: embedding.length > 0,
      embedding,
      createdAt: r.created_at,
    };
  });
}

export function getTopicsForUser(userId: string): TopicNode[] {
  const rows = db
    .prepare(
      'SELECT id, user_id, code, title, subtopics_json, past_paper_count, mapped_questions_json, mastery_status, accuracy_pct, diagnostic_reason, last_tested_at FROM topics WHERE user_id = ? ORDER BY code ASC',
    )
    .all(userId) as Array<{
    id: string;
    user_id: string;
    code: string;
    title: string;
    subtopics_json: string;
    past_paper_count: number;
    mapped_questions_json: string;
    mastery_status: TopicNode['masteryStatus'];
    accuracy_pct: number | null;
    diagnostic_reason: string;
    last_tested_at: string | null;
  }>;

  return rows.map((r) => ({
    id: r.id,
    userId: r.user_id,
    code: r.code,
    title: r.title,
    subtopics: JSON.parse(r.subtopics_json || '[]'),
    pastPaperCount: r.past_paper_count,
    mappedQuestions: JSON.parse(r.mapped_questions_json || '[]'),
    masteryStatus: r.mastery_status,
    accuracyPct: r.accuracy_pct,
    diagnosticReason: r.diagnostic_reason,
    lastTestedAt: r.last_tested_at,
  }));
}

export function getAttemptsForUser(userId: string): QuizAttempt[] {
  const rows = db
    .prepare(
      'SELECT id, user_id, mode, focus_topic_ids_json, overall_score_pct, total_questions, correct_count, items_json, created_at FROM quiz_attempts WHERE user_id = ? ORDER BY created_at ASC',
    )
    .all(userId) as Array<{
    id: string;
    user_id: string;
    mode: QuizAttempt['mode'];
    focus_topic_ids_json: string;
    overall_score_pct: number;
    total_questions: number;
    correct_count: number;
    items_json: string;
    created_at: string;
  }>;

  return rows.map((r) => ({
    id: r.id,
    userId: r.user_id,
    mode: r.mode,
    focusTopicIds: JSON.parse(r.focus_topic_ids_json || '[]'),
    overallScorePct: r.overall_score_pct,
    totalQuestions: r.total_questions,
    correctCount: r.correct_count,
    items: JSON.parse(r.items_json || '[]'),
    createdAt: r.created_at,
  }));
}

export function getRevisionPlanForUser(userId: string): RevisionPlan | null {
  const row = db
    .prepare(
      'SELECT id, user_id, days_available, hours_per_day, generated_from_attempt_id, summary, tasks_json, updated_at FROM revision_plans WHERE user_id = ?',
    )
    .get(userId) as
    | {
        id: string;
        user_id: string;
        days_available: number;
        hours_per_day: number;
        generated_from_attempt_id: string | null;
        summary: string;
        tasks_json: string;
        updated_at: string;
      }
    | undefined;

  if (!row) return null;
  return {
    id: row.id,
    userId: row.user_id,
    daysAvailable: row.days_available,
    hoursPerDay: row.hours_per_day,
    generatedFromAttemptId: row.generated_from_attempt_id,
    summary: row.summary,
    tasks: JSON.parse(row.tasks_json || '[]'),
    updatedAt: row.updated_at,
  };
}
````

## `server/rag.ts`

````ts
import crypto from 'node:crypto';
import { GoogleGenAI, Type } from '@google/genai';
import { extractText, getDocumentProxy } from 'unpdf';
import {
  db,
  getAttemptsForUser,
  getChunksForUser,
  getMaterialsForUser,
  getRevisionPlanForUser,
  getTopicsForUser,
} from './db.ts';
import type {
  CitationChunk,
  ExplainResult,
  MappedPastPaperQuestion,
  MasteryStatus,
  QuizAttempt,
  QuizEvaluationItem,
  QuizQuestion,
  RevisionPlan,
  RevisionTask,
  TopicNode,
} from '../src/types/gapfinder.ts';

const EMBEDDING_MODEL = 'gemini-embedding-2';
const GENERATION_MODEL = 'gemini-4-hydrogen';

function getAiClient(): GoogleGenAI {
  const apiKey = process.env.GEMINI_API_KEY;
  if (!apiKey || apiKey === 'MY_GEMINI_API_KEY') {
    throw new Error('GEMINI_API_KEY is not configured. Please add your Gemini API key in Settings > Secrets.');
  }
  return new GoogleGenAI({
    apiKey,
    httpOptions: {
      headers: {
        'User-Agent': 'aistudio-build',
      },
    },
  });
}

async function withRetry<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  let lastError: unknown;
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      const msg = err instanceof Error ? err.message : String(err);
      const isTransient =
        msg.includes('503') ||
        msg.includes('429') ||
        msg.includes('UNAVAILABLE') ||
        msg.includes('RESOURCE_EXHAUSTED') ||
        msg.includes('high demand');
      if (!isTransient || attempt === maxRetries) {
        throw err;
      }
      const delayMs = 700 * Math.pow(2, attempt) + Math.floor(Math.random() * 250);
      await new Promise((resolve) => setTimeout(resolve, delayMs));
    }
  }
  throw lastError;
}

export async function extractTextFromPdfBuffer(pdfBuffer: Uint8Array): Promise<string> {
  const pdf = await getDocumentProxy(pdfBuffer);
  const { totalPages, text } = await extractText(pdf, { mergePages: false });
  const pages = Array.isArray(text) ? text : [String(text ?? '')];
  const formatted = pages
    .map((pageText, idx) => `--- Page ${idx + 1} ---\n${pageText.trim()}`)
    .filter((block) => block.replace(/--- Page \d+ ---/, '').trim().length > 0)
    .join('\n\n');

  if (formatted.trim().length > 40) {
    return formatted;
  }

  // Fallback for image-only / scanned PDFs using Gemini multimodal OCR
  if (totalPages > 0) {
    const ai = getAiClient();
    const base64Pdf = Buffer.from(pdfBuffer).toString('base64');
    const resp = await withRetry(() =>
      ai.models.generateContent({
        model: GENERATION_MODEL,
        contents: {
          parts: [
            {
              inlineData: {
                mimeType: 'application/pdf',
                data: base64Pdf,
              },
            },
            {
              text: 'Extract all readable study text from this PDF verbatim, preserving headings and marking each page with "--- Page N ---".',
            },
          ],
        },
      }),
    );
    return (resp.text ?? '').trim();
  }

  return '';
}

function cosineSimilarity(a: number[], b: number[]): number {
  if (a.length === 0 || b.length === 0 || a.length !== b.length) return 0;
  let dot = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  const denom = Math.sqrt(normA) * Math.sqrt(normB);
  return denom === 0 ? 0 : dot / denom;
}

export async function embedTexts(texts: string[]): Promise<number[][]> {
  if (texts.length === 0) return [];
  const ai = getAiClient();
  const vectors: number[][] = new Array(texts.length).fill([]);
  const concurrency = 5;

  for (let i = 0; i < texts.length; i += concurrency) {
    const batch = texts.slice(i, i + concurrency);
    const results = await Promise.all(
      batch.map((text) =>
        withRetry(() =>
          ai.models.embedContent({
            model: EMBEDDING_MODEL,
            contents: text,
          }),
        ),
      ),
    );
    for (let j = 0; j < results.length; j++) {
      vectors[i + j] = results[j]?.embeddings?.[0]?.values ?? [];
    }
  }
  return vectors;
}

export async function ensureAllChunksEmbedded(userId: string): Promise<number> {
  const chunks = getChunksForUser(userId);
  const missing = chunks.filter((c) => c.embedding.length === 0);
  if (missing.length === 0) return chunks.length;

  const textsToEmbed = missing.map(
    (c) => `[${c.materialTitle} | ${c.sectionLabel}]\n${c.content}`,
  );
  const vectors = await embedTexts(textsToEmbed);
  const updateStmt = db.prepare('UPDATE chunks SET embedding_json = ? WHERE id = ? AND user_id = ?');
  const tx = db.transaction(() => {
    for (let i = 0; i < missing.length; i++) {
      const vec = vectors[i] ?? [];
      if (vec.length > 0) {
        updateStmt.run(JSON.stringify(vec), missing[i].id, userId);
      }
    }
  });
  tx();
  return chunks.length;
}

export async function retrieveRelevantChunks(
  userId: string,
  query: string,
  options?: {
    topK?: number;
    categories?: Array<'syllabus' | 'notes' | 'past_paper'>;
    minSimilarity?: number;
  },
): Promise<{
  retrieved: CitationChunk[];
  totalScanned: number;
}> {
  const topK = options?.topK ?? 5;
  const minSimilarity = options?.minSimilarity ?? 0.25;

  await ensureAllChunksEmbedded(userId);
  const allChunks = getChunksForUser(userId).filter((c) =>
    options?.categories ? options.categories.includes(c.category) : true,
  );

  if (allChunks.length === 0) {
    return { retrieved: [], totalScanned: 0 };
  }

  const [queryVec] = await embedTexts([query]);
  const scored = allChunks
    .map((chunk) => ({
      chunkId: chunk.id,
      materialTitle: chunk.materialTitle,
      category: chunk.category,
      sectionLabel: chunk.sectionLabel,
      excerpt: chunk.content,
      similarity: Number(cosineSimilarity(queryVec, chunk.embedding).toFixed(4)),
    }))
    .sort((a, b) => b.similarity - a.similarity);

  const aboveThreshold = scored.filter((item) => item.similarity >= minSimilarity);
  const chosen = (aboveThreshold.length > 0 ? aboveThreshold : scored.slice(0, 2)).slice(0, topK);

  return {
    retrieved: chosen,
    totalScanned: allChunks.length,
  };
}

export async function buildTopicMapFromUserMaterials(userId: string): Promise<TopicNode[]> {
  const materials = getMaterialsForUser(userId);
  if (materials.length === 0) {
    throw new Error('Upload a syllabus or study notes before building a topic map.');
  }

  await ensureAllChunksEmbedded(userId);
  const allChunks = getChunksForUser(userId);
  const syllabusChunks = allChunks.filter((c) => c.category === 'syllabus');
  const notesChunks = allChunks.filter((c) => c.category === 'notes');
  const pastPaperChunks = allChunks.filter((c) => c.category === 'past_paper');

  const sourceForTopics = syllabusChunks.length > 0 ? syllabusChunks : notesChunks;
  if (sourceForTopics.length === 0) {
    throw new Error('Please upload either a syllabus or study notes to extract topics.');
  }

  const ai = getAiClient();
  const syllabusContext = sourceForTopics
    .slice(0, 18)
    .map((c) => `[${c.materialTitle} · ${c.sectionLabel}]\n${c.content}`)
    .join('\n\n---\n\n');

  const topicExtractionResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Extract the structured curriculum topic map strictly from the uploaded syllabus/material below. Create between 3 and 8 clear exam topics with concise subtopics.\n\nUPLOADED MATERIAL:\n${syllabusContext}`,
      config: {
        systemInstruction:
          'You are a curriculum parser. Extract topics and subtopics strictly present in the provided text. Do not invent topics outside the uploaded material.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              code: { type: Type.STRING, description: 'Short unit label such as Unit 1 or Module 2' },
              title: { type: Type.STRING, description: 'Canonical topic title' },
              subtopics: {
                type: Type.ARRAY,
                items: { type: Type.STRING },
                description: '2 to 5 specific subtopics from the syllabus',
              },
            },
            required: ['code', 'title', 'subtopics'],
          },
        },
      },
    }),
  );

  const parsedTopics = JSON.parse((topicExtractionResp.text ?? '[]').trim()) as Array<{
    code: string;
    title: string;
    subtopics: string[];
  }>;

  if (parsedTopics.length === 0) {
    throw new Error('Could not extract topics from the uploaded syllabus.');
  }

  const existingTopics = getTopicsForUser(userId);
  const existingByTitle = new Map(
    existingTopics.map((t) => [t.title.toLowerCase().trim(), t]),
  );

  // Extract past-paper questions if past papers exist, then map them via RAG embeddings!
  const topicMappedQuestions = new Map<number, MappedPastPaperQuestion[]>();
  parsedTopics.forEach((_, idx) => topicMappedQuestions.set(idx, []));

  if (pastPaperChunks.length > 0) {
    const pastPaperContext = pastPaperChunks
      .slice(0, 16)
      .map((c) => `[Source: ${c.materialTitle} · ${c.sectionLabel}]\n${c.content}`)
      .join('\n\n---\n\n');

    const pqResp = await withRetry(() =>
      ai.models.generateContent({
        model: GENERATION_MODEL,
        contents: `Extract every distinct exam question from these past paper excerpts along with its source citation.\n\nPAST PAPERS:\n${pastPaperContext}`,
        config: {
          systemInstruction:
            'Extract exam questions verbatim or faithfully summarized from the past paper text, preserving each source citation.',
          responseMimeType: 'application/json',
          responseSchema: {
            type: Type.ARRAY,
            items: {
              type: Type.OBJECT,
              properties: {
                questionText: { type: Type.STRING },
                sourceCitation: { type: Type.STRING },
              },
              required: ['questionText', 'sourceCitation'],
            },
          },
        },
      }),
    );

    const pastQuestions = JSON.parse((pqResp.text ?? '[]').trim()) as Array<{
      questionText: string;
      sourceCitation: string;
    }>;

    if (pastQuestions.length > 0) {
      const topicTexts = parsedTopics.map(
        (t) => `${t.title}: ${t.subtopics.join(', ')}`,
      );
      const [topicVecs, pqVecs] = await Promise.all([
        embedTexts(topicTexts),
        embedTexts(pastQuestions.map((q) => q.questionText)),
      ]);

      for (let qIdx = 0; qIdx < pastQuestions.length; qIdx++) {
        let bestTopicIdx = 0;
        let bestScore = -1;
        for (let tIdx = 0; tIdx < parsedTopics.length; tIdx++) {
          const sim = cosineSimilarity(pqVecs[qIdx] ?? [], topicVecs[tIdx] ?? []);
          if (sim > bestScore) {
            bestScore = sim;
            bestTopicIdx = tIdx;
          }
        }
        const matchedTopic = parsedTopics[bestTopicIdx];
        const bucket = topicMappedQuestions.get(bestTopicIdx) ?? [];
        bucket.push({
          id: `pq-${crypto.randomUUID().slice(0, 8)}`,
          questionText: pastQuestions[qIdx].questionText,
          sourceCitation: pastQuestions[qIdx].sourceCitation,
          similarityScore: Number(Math.max(0.5, bestScore).toFixed(2)),
          matchedSubtopic: matchedTopic.subtopics[0] ?? matchedTopic.title,
        });
        topicMappedQuestions.set(bestTopicIdx, bucket);
      }
    }
  }

  const finalTopics: TopicNode[] = parsedTopics.map((t, idx) => {
    const prev = existingByTitle.get(t.title.toLowerCase().trim());
    const mapped = topicMappedQuestions.get(idx) ?? [];
    return {
      id: prev?.id ?? `topic-${crypto.randomUUID().slice(0, 8)}`,
      userId,
      code: t.code,
      title: t.title,
      subtopics: t.subtopics,
      pastPaperCount: mapped.length,
      mappedQuestions: mapped,
      masteryStatus: prev?.masteryStatus ?? 'untested',
      accuracyPct: prev?.accuracyPct ?? null,
      diagnosticReason:
        prev?.diagnosticReason ||
        'Extracted from uploaded syllabus. Run a diagnostic quiz to measure mastery.',
      lastTestedAt: prev?.lastTestedAt ?? null,
    };
  });

  const deleteStmt = db.prepare('DELETE FROM topics WHERE user_id = ?');
  const insertStmt = db.prepare(`
    INSERT INTO topics (id, user_id, code, title, subtopics_json, past_paper_count, mapped_questions_json, mastery_status, accuracy_pct, diagnostic_reason, last_tested_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
  `);

  const tx = db.transaction(() => {
    deleteStmt.run(userId);
    for (const topic of finalTopics) {
      insertStmt.run(
        topic.id,
        userId,
        topic.code,
        topic.title,
        JSON.stringify(topic.subtopics),
        topic.pastPaperCount,
        JSON.stringify(topic.mappedQuestions),
        topic.masteryStatus,
        topic.accuracyPct,
        topic.diagnosticReason,
        topic.lastTestedAt,
      );
    }
  });
  tx();

  return finalTopics;
}

export async function generateDiagnosticQuiz(
  userId: string,
  focusTopicIds: string[],
  questionCount: number,
): Promise<{
  questions: QuizQuestion[];
  retrievalLog: Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }>;
}> {
  const allTopics = getTopicsForUser(userId);
  if (allTopics.length === 0) {
    throw new Error('Build a topic map first before generating a diagnostic quiz.');
  }

  const targetTopics =
    focusTopicIds.length > 0
      ? allTopics.filter((t) => focusTopicIds.includes(t.id))
      : allTopics;

  if (targetTopics.length === 0) {
    throw new Error('No matching syllabus topics selected for quiz generation.');
  }

  // Step 1 (RETRIEVAL): Retrieve grounded source chunks per topic using embeddings
  const retrievedContextBlocks: Array<{
    topicId: string;
    topicTitle: string;
    chunks: CitationChunk[];
  }> = [];
  const retrievalLog: Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }> = [];

  for (const topic of targetTopics) {
    const query = `${topic.title}: ${topic.subtopics.join('; ')}`;
    const { retrieved } = await retrieveRelevantChunks(userId, query, {
      topK: 3,
      categories: ['notes', 'past_paper', 'syllabus'],
      minSimilarity: 0.2,
    });
    // Prefer notes chunks first when available
    const sorted = [...retrieved].sort((a, b) => {
      if (a.category === 'notes' && b.category !== 'notes') return -1;
      if (b.category === 'notes' && a.category !== 'notes') return 1;
      return b.similarity - a.similarity;
    });
    retrievedContextBlocks.push({
      topicId: topic.id,
      topicTitle: topic.title,
      chunks: sorted,
    });
    retrievalLog.push({
      topicTitle: topic.title,
      chunksUsed: sorted.length,
      topSimilarity: sorted[0]?.similarity ?? 0,
    });
  }

  const serializedSources = retrievedContextBlocks
    .map((block) => {
      const chunkStrings = block.chunks
        .map(
          (c) =>
            `  [CHUNK_ID: ${c.chunkId} | CITATION: ${c.materialTitle} · ${c.sectionLabel}]\n  ${c.excerpt}`,
        )
        .join('\n\n');
      return `TOPIC_ID: ${block.topicId} | TOPIC_TITLE: ${block.topicTitle}\n${chunkStrings}`;
    })
    .join('\n\n==============================\n\n');

  const safeCount = Math.min(Math.max(questionCount, 3), 12);
  const ai = getAiClient();

  // Step 2 (GENERATION): Generate questions strictly from retrieved chunks
  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Generate exactly ${safeCount} diagnostic exam questions distributed across the provided topics.
Include mostly multiple-choice questions (type: "mcq" with 4 distinct, plausible options where one is unambiguously correct according to the chunk) and 1-2 short conceptual questions (type: "short_answer" with options: []).
Every single question MUST cite the exact CHUNK_ID, CITATION string, and a brief verbatim sourceExcerpt from the retrieved text below.

RETRIEVED SOURCE EXCERPTS:
${serializedSources}`,
      config: {
        systemInstruction:
          'You are a strict RAG diagnostic test generator. Generate questions ONLY from facts explicitly stated in the RETRIEVED SOURCE EXCERPTS. Never use outside knowledge. Ensure every question includes exact chunkId, citation, and verbatim sourceExcerpt.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              topicId: { type: Type.STRING },
              topicTitle: { type: Type.STRING },
              type: { type: Type.STRING, description: 'Either mcq or short_answer' },
              prompt: { type: Type.STRING },
              options: {
                type: Type.ARRAY,
                items: { type: Type.STRING },
                description: '4 options for mcq, or empty array [] for short_answer',
              },
              correctAnswer: { type: Type.STRING },
              citation: { type: Type.STRING },
              sourceExcerpt: { type: Type.STRING },
              chunkId: { type: Type.STRING },
              difficulty: {
                type: Type.STRING,
                description: 'foundational, applied, or exam_level',
              },
            },
            required: [
              'topicId',
              'topicTitle',
              'type',
              'prompt',
              'options',
              'correctAnswer',
              'citation',
              'sourceExcerpt',
              'chunkId',
              'difficulty',
            ],
          },
        },
      },
    }),
  );

  const rawQuestions = JSON.parse((resp.text ?? '[]').trim()) as Array<Omit<QuizQuestion, 'id'>>;
  const validTopicIds = new Set(targetTopics.map((t) => t.id));

  const questions: QuizQuestion[] = rawQuestions.map((q, idx) => {
    const fallbackTopic = targetTopics[idx % targetTopics.length];
    const resolvedTopicId = validTopicIds.has(q.topicId) ? q.topicId : fallbackTopic.id;
    const resolvedTopicTitle =
      targetTopics.find((t) => t.id === resolvedTopicId)?.title ?? fallbackTopic.title;
    const normalizedType = q.type === 'short_answer' ? 'short_answer' : 'mcq';
    const normalizedDiff =
      q.difficulty === 'foundational' || q.difficulty === 'exam_level'
        ? q.difficulty
        : 'applied';

    return {
      id: `q-${crypto.randomUUID().slice(0, 8)}`,
      topicId: resolvedTopicId,
      topicTitle: resolvedTopicTitle,
      type: normalizedType,
      prompt: q.prompt,
      options: normalizedType === 'mcq' ? (q.options ?? []).slice(0, 4) : [],
      correctAnswer: q.correctAnswer,
      citation: q.citation,
      sourceExcerpt: q.sourceExcerpt,
      chunkId: q.chunkId,
      difficulty: normalizedDiff,
    };
  });

  return { questions, retrievalLog };
}

export async function evaluateAndDiagnoseQuiz(
  userId: string,
  mode: 'full_diagnostic' | 'targeted_retest',
  questions: QuizQuestion[],
  answersByQuestionId: Record<string, string>,
): Promise<{
  attempt: QuizAttempt;
  updatedTopics: TopicNode[];
  updatedPlan: RevisionPlan | null;
}> {
  if (questions.length === 0) {
    throw new Error('Cannot evaluate an empty quiz.');
  }

  const ai = getAiClient();
  const evaluationInput = questions.map((q) => ({
    questionId: q.id,
    topicId: q.topicId,
    topicTitle: q.topicTitle,
    type: q.type,
    prompt: q.prompt,
    options: q.options,
    correctAnswer: q.correctAnswer,
    userAnswer: (answersByQuestionId[q.id] ?? '').trim() || '(No answer provided)',
    citation: q.citation,
    sourceExcerpt: q.sourceExcerpt,
  }));

  const evalResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Evaluate each student answer strictly against the provided sourceExcerpt and correctAnswer.
For MCQ questions, mark isCorrect=true only if userAnswer matches correctAnswer; explain clearly why the correct option is right and why the student's choice (if wrong) fails according to the sourceExcerpt.
For short_answer questions, grade conceptual accuracy against the sourceExcerpt (scorePct 0-100; isCorrect=true if scorePct >= 70) and cite the exact mechanism from sourceExcerpt.

QUIZ SUBMISSIONS:
${JSON.stringify(evaluationInput, null, 2)}`,
      config: {
        systemInstruction:
          'You are a diagnostic tutor. Grade answers accurately and write concise 1-2 sentence explanations grounded strictly in each question\'s sourceExcerpt.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              questionId: { type: Type.STRING },
              isCorrect: { type: Type.BOOLEAN },
              scorePct: { type: Type.NUMBER },
              explanation: { type: Type.STRING },
            },
            required: ['questionId', 'isCorrect', 'scorePct', 'explanation'],
          },
        },
      },
    }),
  );

  const gradedList = JSON.parse((evalResp.text ?? '[]').trim()) as Array<{
    questionId: string;
    isCorrect: boolean;
    scorePct: number;
    explanation: string;
  }>;
  const gradedMap = new Map(gradedList.map((g) => [g.questionId, g]));

  const items: QuizEvaluationItem[] = evaluationInput.map((q) => {
    const graded = gradedMap.get(q.questionId);
    const fallbackCorrect =
      q.type === 'mcq' &&
      q.userAnswer.toLowerCase().trim() === q.correctAnswer.toLowerCase().trim();
    const isCorrect = graded ? graded.isCorrect : fallbackCorrect;
    const scorePct = graded ? Math.round(graded.scorePct) : isCorrect ? 100 : 0;
    return {
      questionId: q.questionId,
      topicId: q.topicId,
      topicTitle: q.topicTitle,
      type: q.type,
      prompt: q.prompt,
      userAnswer: q.userAnswer,
      correctAnswer: q.correctAnswer,
      isCorrect,
      scorePct,
      explanation:
        graded?.explanation ??
        (isCorrect
          ? `Matches the source material (${q.citation}).`
          : `Expected: ${q.correctAnswer}. See ${q.citation}.`),
      citation: q.citation,
      sourceExcerpt: q.sourceExcerpt,
    };
  });

  const totalQuestions = items.length;
  const correctCount = items.filter((i) => i.isCorrect).length;
  const overallScorePct = Math.round(
    items.reduce((acc, item) => acc + item.scorePct, 0) / totalQuestions,
  );
  const focusTopicIds = Array.from(new Set(items.map((i) => i.topicId)));
  const now = new Date().toISOString();

  const attempt: QuizAttempt = {
    id: `attempt-${crypto.randomUUID().slice(0, 8)}`,
    userId,
    mode,
    focusTopicIds,
    overallScorePct,
    totalQuestions,
    correctCount,
    items,
    createdAt: now,
  };

  db.prepare(`
    INSERT INTO quiz_attempts (id, user_id, mode, focus_topic_ids_json, overall_score_pct, total_questions, correct_count, items_json, created_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
  `).run(
    attempt.id,
    userId,
    attempt.mode,
    JSON.stringify(attempt.focusTopicIds),
    attempt.overallScorePct,
    attempt.totalQuestions,
    attempt.correctCount,
    JSON.stringify(attempt.items),
    attempt.createdAt,
  );

  // Aggregate topic performance from this attempt (and synthesize diagnostic reason via Gemini)
  const itemsByTopic = new Map<string, QuizEvaluationItem[]>();
  for (const item of items) {
    const arr = itemsByTopic.get(item.topicId) ?? [];
    arr.push(item);
    itemsByTopic.set(item.topicId, arr);
  }

  const diagnosisInputs = Array.from(itemsByTopic.entries()).map(([topicId, topicItems]) => {
    const avg = Math.round(
      topicItems.reduce((sum, x) => sum + x.scorePct, 0) / topicItems.length,
    );
    const status: MasteryStatus = avg < 55 ? 'weak' : avg < 80 ? 'medium' : 'strong';
    return {
      topicId,
      topicTitle: topicItems[0].topicTitle,
      accuracyPct: avg,
      masteryStatus: status,
      results: topicItems.map((ti) => ({
        prompt: ti.prompt,
        isCorrect: ti.isCorrect,
        userAnswer: ti.userAnswer,
        correctAnswer: ti.correctAnswer,
        citation: ti.citation,
      })),
    };
  });

  const diagResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Write a crisp 1-sentence diagnostic reason for each tested topic summarizing specifically which concepts the student got right or missed (e.g. "Missed 2 of 3 questions on Light-Dependent Reactions, confusing P680 photolysis with cyclic flow.").\n\nTOPIC RESULTS:\n${JSON.stringify(diagnosisInputs, null, 2)}`,
      config: {
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              topicId: { type: Type.STRING },
              diagnosticReason: { type: Type.STRING },
            },
            required: ['topicId', 'diagnosticReason'],
          },
        },
      },
    }),
  );

  const diagReasons = JSON.parse((diagResp.text ?? '[]').trim()) as Array<{
    topicId: string;
    diagnosticReason: string;
  }>;
  const reasonMap = new Map(diagReasons.map((d) => [d.topicId, d.diagnosticReason]));

  const updateTopicStmt = db.prepare(`
    UPDATE topics
    SET mastery_status = ?, accuracy_pct = ?, diagnostic_reason = ?, last_tested_at = ?
    WHERE id = ? AND user_id = ?
  `);

  const tx = db.transaction(() => {
    for (const d of diagnosisInputs) {
      const reason =
        reasonMap.get(d.topicId) ??
        `Scored ${d.accuracyPct}% across ${d.results.length} diagnostic question(s).`;
      updateTopicStmt.run(d.masteryStatus, d.accuracyPct, reason, now, d.topicId, userId);
    }
  });
  tx();

  const updatedTopics = getTopicsForUser(userId);
  const existingPlan = getRevisionPlanForUser(userId);
  const updatedPlan = await generateAdaptiveRevisionPlan(
    userId,
    existingPlan?.daysAvailable ?? 5,
    existingPlan?.hoursPerDay ?? 2,
    attempt.id,
  );

  return { attempt, updatedTopics, updatedPlan };
}

export async function generateAdaptiveRevisionPlan(
  userId: string,
  daysAvailable: number,
  hoursPerDay: number,
  attemptId?: string | null,
): Promise<RevisionPlan> {
  const topics = getTopicsForUser(userId);
  if (topics.length === 0) {
    throw new Error('Build a topic map first before generating a revision plan.');
  }

  const safeDays = Math.min(Math.max(Math.round(daysAvailable), 1), 30);
  const safeHours = Math.min(Math.max(hoursPerDay, 0.5), 12);

  // Rank topics deterministically by weakness severity + past paper exam weight
  const severityWeight: Record<MasteryStatus, number> = {
    weak: 100,
    medium: 50,
    untested: 35,
    strong: 10,
  };

  const rankedTopics = [...topics].sort((a, b) => {
    const scoreA = severityWeight[a.masteryStatus] + a.pastPaperCount * 12 + (a.accuracyPct !== null ? (100 - a.accuracyPct) * 0.4 : 20);
    const scoreB = severityWeight[b.masteryStatus] + b.pastPaperCount * 12 + (b.accuracyPct !== null ? (100 - b.accuracyPct) * 0.4 : 20);
    return scoreB - scoreA;
  });

  // Retrieve top source sections per topic so revision tasks cite real notes
  const topicCitations = new Map<string, string>();
  for (const t of rankedTopics) {
    const { retrieved } = await retrieveRelevantChunks(userId, `${t.title} ${t.subtopics.join(' ')}`, {
      topK: 1,
      categories: ['notes', 'syllabus'],
      minSimilarity: 0.1,
    });
    topicCitations.set(
      t.id,
      retrieved[0] ? `${retrieved[0].materialTitle} · ${retrieved[0].sectionLabel}` : `${t.code}: ${t.title}`,
    );
  }

  const ai = getAiClient();
  const totalMinutesPerDay = Math.round(safeHours * 60);
  const payloadForPlanner = rankedTopics.map((t, index) => ({
    priorityRank: index + 1,
    topicId: t.id,
    topicTitle: t.title,
    masteryStatus: t.masteryStatus,
    accuracyPct: t.accuracyPct,
    pastPaperFrequency: t.pastPaperCount,
    diagnosticReason: t.diagnosticReason,
    recommendedSourceCitation: topicCitations.get(t.id),
  }));

  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Create a personalized revision plan for ${safeDays} days with ${safeHours} hours (${totalMinutesPerDay} minutes) per day.
Rules:
1. Weak topics and high pastPaperFrequency topics MUST come on Day 1 and early days with the most time.
2. Strong topics should only get brief active-recall review near the end.
3. Each day's task durations should stay within ~${totalMinutesPerDay} minutes.
4. Keep every task concrete, citing the recommendedSourceCitation and a specific practiceDrill.

PRIORITY-RANKED GAP DATA:
${JSON.stringify(payloadForPlanner, null, 2)}`,
      config: {
        systemInstruction:
          'You are an adaptive study planner. Generate a realistic, priority-ordered study schedule strictly aligned to the student\'s gap diagnosis and available hours.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.OBJECT,
          properties: {
            summary: { type: Type.STRING },
            tasks: {
              type: Type.ARRAY,
              items: {
                type: Type.OBJECT,
                properties: {
                  dayNumber: { type: Type.INTEGER },
                  dayLabel: { type: Type.STRING },
                  topicId: { type: Type.STRING },
                  topicTitle: { type: Type.STRING },
                  priorityRank: { type: Type.INTEGER },
                  durationMinutes: { type: Type.INTEGER },
                  objective: { type: Type.STRING },
                  sourceCitation: { type: Type.STRING },
                  practiceDrill: { type: Type.STRING },
                },
                required: [
                  'dayNumber',
                  'dayLabel',
                  'topicId',
                  'topicTitle',
                  'priorityRank',
                  'durationMinutes',
                  'objective',
                  'sourceCitation',
                  'practiceDrill',
                ],
              },
            },
          },
          required: ['summary', 'tasks'],
        },
      },
    }),
  );

  const parsed = JSON.parse((resp.text ?? '{}').trim()) as {
    summary: string;
    tasks: Array<Omit<RevisionTask, 'id' | 'masteryStatus' | 'completed'>>;
  };

  const topicMap = new Map(topics.map((t) => [t.id, t]));
  const tasks: RevisionTask[] = (parsed.tasks ?? []).map((task, idx) => {
    const matchedTopic = topicMap.get(task.topicId) ?? rankedTopics[idx % rankedTopics.length];
    return {
      id: `task-${crypto.randomUUID().slice(0, 8)}`,
      dayNumber: Math.min(Math.max(task.dayNumber, 1), safeDays),
      dayLabel: task.dayLabel,
      topicId: matchedTopic.id,
      topicTitle: matchedTopic.title,
      priorityRank: task.priorityRank,
      masteryStatus: matchedTopic.masteryStatus,
      durationMinutes: task.durationMinutes,
      objective: task.objective,
      sourceCitation: task.sourceCitation || topicCitations.get(matchedTopic.id) || matchedTopic.title,
      practiceDrill: task.practiceDrill,
      completed: false,
    };
  });

  const latestAttempts = getAttemptsForUser(userId);
  const resolvedAttemptId =
    attemptId !== undefined
      ? attemptId
      : latestAttempts[latestAttempts.length - 1]?.id ?? null;

  const now = new Date().toISOString();
  const plan: RevisionPlan = {
    id: `plan-${crypto.randomUUID().slice(0, 8)}`,
    userId,
    daysAvailable: safeDays,
    hoursPerDay: safeHours,
    generatedFromAttemptId: resolvedAttemptId,
    summary: parsed.summary || 'Priority revision schedule aligned to your weakest high-weight topics.',
    tasks,
    updatedAt: now,
  };

  db.prepare(`
    INSERT INTO revision_plans (id, user_id, days_available, hours_per_day, generated_from_attempt_id, summary, tasks_json, updated_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?)
    ON CONFLICT(user_id) DO UPDATE SET
      id = excluded.id,
      days_available = excluded.days_available,
      hours_per_day = excluded.hours_per_day,
      generated_from_attempt_id = excluded.generated_from_attempt_id,
      summary = excluded.summary,
      tasks_json = excluded.tasks_json,
      updated_at = excluded.updated_at
  `).run(
    plan.id,
    userId,
    plan.daysAvailable,
    plan.hoursPerDay,
    plan.generatedFromAttemptId,
    plan.summary,
    JSON.stringify(plan.tasks),
    plan.updatedAt,
  );

  return plan;
}

export async function explainTopicFromMaterialsOnly(
  userId: string,
  topicTitle: string,
  question: string,
): Promise<ExplainResult> {
  const retrievalQuery = `${topicTitle}: ${question}`.trim();

  // STEP 1: Pure Vector Retrieval (prioritize study notes, supplemented by syllabus/past papers)
  const [notesRes, otherRes] = await Promise.all([
    retrieveRelevantChunks(userId, retrievalQuery, {
      topK: 4,
      categories: ['notes'],
      minSimilarity: 0.25,
    }),
    retrieveRelevantChunks(userId, retrievalQuery, {
      topK: 2,
      categories: ['syllabus', 'past_paper'],
      minSimilarity: 0.3,
    }),
  ]);

  const seenIds = new Set<string>();
  const retrieved: CitationChunk[] = [];
  for (const c of [...notesRes.retrieved, ...otherRes.retrieved]) {
    if (!seenIds.has(c.chunkId)) {
      seenIds.add(c.chunkId);
      retrieved.push(c);
    }
  }
  retrieved.sort((a, b) => b.similarity - a.similarity);
  const totalScanned = notesRes.totalScanned + otherRes.totalScanned;

  if (retrieved.length === 0) {
    return {
      topicTitle,
      question,
      answer:
        'No uploaded study materials were found to answer this question. Please upload your syllabus or chapter notes first.',
      grounded: false,
      citations: [],
      pipelineTrace: {
        retrievalQuery,
        chunksScanned: totalScanned,
        chunksRetrieved: 0,
        topSimilarity: 0,
        embeddingModel: EMBEDDING_MODEL,
        generationModel: GENERATION_MODEL,
      },
    };
  }

  const excerptsBlock = retrieved
    .map(
      (c, i) =>
        `[Excerpt ${i + 1} | Source: ${c.materialTitle} · ${c.sectionLabel} | Similarity: ${c.similarity}]\n${c.excerpt}`,
    )
    .join('\n\n---\n\n');

  // STEP 2: Strict Context-Only Grounded Generation
  const ai = getAiClient();
  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `STUDENT TOPIC FOCUS: ${topicTitle}
STUDENT QUESTION: ${question}

RETRIEVED MATERIAL EXCERPTS:
${excerptsBlock}`,
      config: {
        systemInstruction: `You are GapFinder's material-only study tutor.
STRICT GROUNDING RULES:
1. Answer ONLY using facts explicitly present in the RETRIEVED MATERIAL EXCERPTS. Do NOT use outside internet or general memory.
2. Cite sources inline in square brackets like [Source: Material Title · Section].
3. Set coveredInMaterials=true if the retrieved excerpts provide a clear answer to the student's question. Set coveredInMaterials=false ONLY if the retrieved excerpts do NOT cover the question, and in that case write: "Your uploaded materials do not cover this specific topic."
4. Keep the explanation structured, clear, and focused on resolving misconceptions.`,
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.OBJECT,
          properties: {
            coveredInMaterials: { type: Type.BOOLEAN },
            answer: { type: Type.STRING },
          },
          required: ['coveredInMaterials', 'answer'],
        },
      },
    }),
  );

  const parsed = JSON.parse((resp.text ?? '{}').trim()) as {
    coveredInMaterials?: boolean;
    answer?: string;
  };
  const answerText = (parsed.answer ?? '').trim();
  const isCovered = Boolean(parsed.coveredInMaterials) && (retrieved[0]?.similarity ?? 0) >= 0.35;

  return {
    topicTitle,
    question,
    answer: answerText || 'Your uploaded materials do not cover this topic.',
    grounded: isCovered,
    citations: retrieved,
    pipelineTrace: {
      retrievalQuery,
      chunksScanned: totalScanned,
      chunksRetrieved: retrieved.length,
      topSimilarity: retrieved[0]?.similarity ?? 0,
      embeddingModel: EMBEDDING_MODEL,
      generationModel: GENERATION_MODEL,
    },
  };
}
````

## `server/seedData.ts`

````ts
import type {
  QuizAttempt,
  RevisionPlan,
  TopicNode,
} from '../src/types/gapfinder.ts';

export const DEMO_STUDENT = {
  id: 'demo-student-alex',
  name: 'Alex Rivera',
  email: 'alex.rivera@university.edu',
  password: 'gapfinder2026',
  role: 'student' as const,
};

export const SAMPLE_MATERIALS = [
  {
    id: 'mat-bio-syllabus',
    title: 'BIO 201: Cellular Energetics & Genetics Syllabus',
    category: 'syllabus' as const,
    sourceType: 'text' as const,
    rawText: `BIO 201 — Cellular Energetics, Membranes & Molecular Genetics
Official Exam Syllabus (Midterm & Final Scope)

Unit 1: Membrane Structure & Selective Transport
- 1.1 Fluid Mosaic Model: Phospholipid bilayer amphipathic properties, cholesterol fluidity buffering, transmembrane vs peripheral proteins.
- 1.2 Passive vs Active Transport: Simple diffusion, facilitated channel/carrier transport, osmosis & tonicity, Na+/K+ ATPase pump stoichiometry (3 Na+ out, 2 K+ in).

Unit 2: Photosynthesis & Chloroplast Bioenergetics
- 2.1 Light-Dependent Reactions: Photosystem II (P680) water photolysis, plastoquinone, cytochrome b6f proton pumping, Photosystem I (P700), ferredoxin-NADP+ reductase, non-cyclic vs cyclic electron flow.
- 2.2 Calvin Cycle (Light-Independent): Carbon fixation via RuBisCO, 3-phosphoglycerate reduction using ATP and NADPH, RuBP regeneration, photorespiration under low CO2/high O2.

Unit 3: Cellular Respiration & Oxidative Phosphorylation
- 3.1 Glycolysis & Pyruvate Oxidation: Investment vs payoff phases, phosphofructokinase (PFK) allosteric regulation, pyruvate dehydrogenase complex.
- 3.2 Citric Acid Cycle & Electron Transport Chain: NADH/FADH2 yield per glucose, Complexes I-IV proton pumping, O2 as terminal electron acceptor, chemiosmosis via ATP synthase F0F1 rotor.

Unit 4: DNA Replication & Gene Expression
- 4.1 Semiconservative Replication: Helicase, topoisomerase, DNA polymerase III 5'->3' synthesis, leading vs lagging Okazaki fragments, DNA ligase.
- 4.2 Transcription & Translation: RNA polymerase promoter recognition, mRNA 5' cap/poly-A tail/intron splicing, ribosome A/P/E sites, tRNA wobble pairing.`,
  },
  {
    id: 'mat-bio-notes',
    title: 'Campbell Study Notes — Chapters 1 to 4',
    category: 'notes' as const,
    sourceType: 'text' as const,
    rawText: `Chapter 1: Membrane Architecture and Transport Mechanisms
Section 1.1: The Fluid Mosaic Membrane
Biological membranes consist of a phospholipid bilayer in which amphipathic phospholipids orient hydrophilic phosphate heads toward aqueous compartments and hydrophobic fatty acyl tails inward. Unsaturated fatty acid tails introduce cis-kinks that prevent tight packing and increase membrane fluidity at lower temperatures. Cholesterol acts as a bidirectional fluidity buffer in animal cells: at warm temperatures (37 C) it restrains phospholipid movement to prevent excessive fluidity, whereas at cold temperatures it disrupts regular packing to prevent solidification.

Section 1.2: Active Transport and Electrochemical Gradients
Unlike facilitated diffusion, primary active transport moves solutes against their electrochemical gradient using direct ATP hydrolysis. The sodium-potassium pump (Na+/K+ ATPase) undergoes phosphorylation-driven conformational shifts to export 3 Na+ ions out of the cell and import 2 K+ ions into the cell per ATP hydrolyzed, making it electrogenic and maintaining a negative resting membrane potential.

Chapter 2: Photosynthesis in Chloroplasts
Section 2.1: Light-Dependent Reactions & Thylakoid Electron Flow
Light-dependent reactions occur on the thylakoid membrane. Photon absorption at Photosystem II (P680) excites electrons, which are replaced by photolysis of H2O (2 H2O -> 4 H+ + 4 e- + O2), releasing molecular oxygen into the thylakoid lumen. Electrons travel through plastoquinone (PQ) to the cytochrome b6f complex, which pumps H+ from the stroma into the thylakoid lumen, creating a steep proton-motive force (low lumen pH). Electrons then reach Photosystem I (P700) and reduce NADP+ to NADPH via ferredoxin-NADP+ reductase. When ATP demand exceeds NADPH supply, cyclic electron flow routes electrons from ferredoxin back to cytochrome b6f, generating ATP via chemiosmosis without producing O2 or NADPH.

Section 2.2: The Calvin Cycle and RuBisCO
Located in the chloroplast stroma, the Calvin cycle consumes 9 ATP and 6 NADPH to synthesize one net G3P (glyceraldehyde-3-phosphate) from 3 CO2 molecules. In carbon fixation, RuBisCO catalyzes the attachment of CO2 to ribulose-1,5-bisphosphate (RuBP), forming an unstable 6-carbon intermediate that splits into two 3-phosphoglycerate (3-PGA) molecules. During hot, dry conditions when stomata close, O2 accumulates relative to CO2; RuBisCO binds O2 instead of CO2 in photorespiration, wasting ATP and releasing fixed carbon without generating sugar.

Chapter 3: Cellular Respiration & Chemiosmosis
Section 3.1: Glycolysis Regulation and Pyruvate Processing
Glycolysis takes place in the cytosol and yields a net 2 ATP, 2 NADH, and 2 pyruvate per glucose. Phosphofructokinase (PFK) catalyzes the committed step (fructose-6-phosphate to fructose-1,6-bisphosphate) and serves as the primary pacemaker: high ATP and citrate allosterically inhibit PFK, whereas high AMP activates it. In the presence of oxygen, pyruvate enters the mitochondrial matrix and is oxidized by the pyruvate dehydrogenase complex into acetyl-CoA, releasing CO2 and generating NADH.

Section 3.2: Citric Acid Cycle & Oxidative Phosphorylation
Each turn of the citric acid cycle oxidizes one acetyl-CoA (two turns per glucose), generating 3 NADH, 1 FADH2, 1 GTP/ATP, and 2 CO2. NADH donates electrons to Complex I at a higher free-energy state than FADH2, which enters at Complex II (succinate dehydrogenase, which pumps zero protons). Complexes I, III, and IV pump H+ from the mitochondrial matrix into the intermembrane space. Oxygen serves as the final electron acceptor at Complex IV, combining with electrons and protons to form H2O. If oxygen is absent or cyanide blocks Complex IV, electron flow halts across the entire chain, NADH cannot be re-oxidized to NAD+, and the citric acid cycle stalls. Protons flow down their electrochemical gradient through the F0 channel of ATP synthase, driving conformational rotation in the F1 catalytic headpiece to phosphorylate ADP into ATP.

Chapter 4: DNA Replication and Gene Expression
Section 4.1: Bidirectional DNA Replication
DNA replication is semiconservative. Helicase unwinds the double helix at replication forks while topoisomerase (DNA gyrase) relieves supercoiling tension ahead of the fork. DNA polymerase III can only add nucleotides to a free 3'-OH group, synthesizing DNA exclusively in the 5'->3' direction after primase lays down an RNA primer. Consequently, the leading strand is synthesized continuously toward the fork, whereas the lagging strand is synthesized discontinuously away from the fork as Okazaki fragments. DNA polymerase I replaces RNA primers with DNA, and DNA ligase seals the phosphodiester nicks.

Section 4.2: Eukaryotic Transcription, Splicing & Translation
In eukaryotes, RNA polymerase II requires general transcription factors to bind the TATA box promoter. Pre-mRNA receives a 5' 7-methylguanosine cap and a 3' poly-A tail, and spliceosomes excise non-coding introns while joining exons (enabling alternative splicing). During translation at the ribosome, initiator tRNA-Met enters the P site; subsequent charged aminoacyl-tRNAs enter the A site, peptidyl transferase (a ribozyme in the large subunit) forms the peptide bond, and empty tRNAs exit via the E site.`,
  },
  {
    id: 'mat-bio-pastpaper',
    title: 'BIO 201 Past Exam Paper — Spring 2025',
    category: 'past_paper' as const,
    sourceType: 'text' as const,
    rawText: `BIO 201 Midterm & Final Past Examination (Spring 2025)

Question 1 (Section A): Explain why cholesterol prevents animal cell membranes from freezing at low temperatures while also reducing fluidity at 37 C.
Question 2 (Section A): A cell is placed in a hypertonic sucrose solution after blocking its Na+/K+ ATPase with ouabain. Predict the net movement of water and ion gradient collapse.
Question 3 (Section B): During light-dependent reactions, where do the electrons that replace P680's lost electrons originate, and what happens to thylakoid lumen pH when cytochrome b6f is active?
Question 4 (Section B): Under conditions of high ATP demand and depleted NADP+, how does cyclic electron flow continue ATP synthesis without producing O2 or NADPH?
Question 5 (Section B): Why does stomatal closure during heat stress trigger photorespiration via RuBisCO, and how many ATP and NADPH molecules are needed per net G3P in the Calvin cycle?
Question 6 (Section C): Why does FADH2 yield fewer ATP molecules per pair of electrons than NADH during oxidative phosphorylation?
Question 7 (Section C): Cyanide binds tightly to Complex IV (cytochrome c oxidase). Explain why both oxidative phosphorylation AND the citric acid cycle halt immediately upon cyanide exposure.
Question 8 (Section C): How does high cytosolic AMP versus high citrate regulate phosphofructokinase (PFK) activity in glycolysis?
Question 9 (Section D): Why must the lagging strand be synthesized as Okazaki fragments rather than continuously, and which enzyme removes the RNA primers before DNA ligase seals the backbone?
Question 10 (Section D): Trace the path of an incoming charged aminoacyl-tRNA through the A, P, and E ribosomal sites during elongation.`,
  },
];

export const INITIAL_DEMO_TOPICS: Omit<TopicNode, 'userId'>[] = [
  {
    id: 'topic-membranes',
    code: 'Unit 1',
    title: 'Membrane Structure & Selective Transport',
    subtopics: [
      'Fluid Mosaic Model & cholesterol fluidity buffering',
      'Passive diffusion, osmosis & tonicity',
      'Na+/K+ ATPase electrogenic stoichiometry',
    ],
    pastPaperCount: 2,
    mappedQuestions: [
      {
        id: 'pq-1',
        questionText: 'Explain why cholesterol prevents animal cell membranes from freezing at low temperatures while also reducing fluidity at 37 C.',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 1 (Section A)',
        similarityScore: 0.91,
        matchedSubtopic: 'Fluid Mosaic Model & cholesterol fluidity buffering',
      },
      {
        id: 'pq-2',
        questionText: 'A cell is placed in a hypertonic sucrose solution after blocking its Na+/K+ ATPase with ouabain. Predict the net movement of water and ion gradient collapse.',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 2 (Section A)',
        similarityScore: 0.87,
        matchedSubtopic: 'Na+/K+ ATPase electrogenic stoichiometry',
      },
    ],
    masteryStatus: 'strong',
    accuracyPct: 100,
    diagnosticReason: 'Answered 2 of 2 questions correctly on phospholipid packing, cholesterol buffering, and Na+/K+ ATPase stoichiometry.',
    lastTestedAt: '2026-11-28T16:20:00.000Z',
  },
  {
    id: 'topic-photosynthesis',
    code: 'Unit 2',
    title: 'Photosynthesis & Chloroplast Bioenergetics',
    subtopics: [
      'Photosystem II photolysis & thylakoid lumen pH',
      'Cyclic vs non-cyclic electron flow',
      'Calvin cycle RuBisCO fixation & photorespiration',
    ],
    pastPaperCount: 3,
    mappedQuestions: [
      {
        id: 'pq-3',
        questionText: 'During light-dependent reactions, where do the electrons that replace P680\'s lost electrons originate, and what happens to thylakoid lumen pH when cytochrome b6f is active?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 3 (Section B)',
        similarityScore: 0.94,
        matchedSubtopic: 'Photosystem II photolysis & thylakoid lumen pH',
      },
      {
        id: 'pq-4',
        questionText: 'Under conditions of high ATP demand and depleted NADP+, how does cyclic electron flow continue ATP synthesis without producing O2 or NADPH?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 4 (Section B)',
        similarityScore: 0.92,
        matchedSubtopic: 'Cyclic vs non-cyclic electron flow',
      },
      {
        id: 'pq-5',
        questionText: 'Why does stomatal closure during heat stress trigger photorespiration via RuBisCO, and how many ATP and NADPH molecules are needed per net G3P in the Calvin cycle?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 5 (Section B)',
        similarityScore: 0.89,
        matchedSubtopic: 'Calvin cycle RuBisCO fixation & photorespiration',
      },
    ],
    masteryStatus: 'weak',
    accuracyPct: 25,
    diagnosticReason: 'Missed 2 of 2 questions on Light-Dependent Reactions: confused Photosystem I cyclic electron return with water photolysis at P680 and misidentified thylakoid lumen pH direction.',
    lastTestedAt: '2026-11-28T16:20:00.000Z',
  },
  {
    id: 'topic-respiration',
    code: 'Unit 3',
    title: 'Cellular Respiration & Oxidative Phosphorylation',
    subtopics: [
      'Glycolysis PFK allosteric regulation',
      'Citric Acid Cycle NADH/FADH2 yield',
      'ETC Complexes I-IV & ATP synthase chemiosmosis',
    ],
    pastPaperCount: 3,
    mappedQuestions: [
      {
        id: 'pq-6',
        questionText: 'Why does FADH2 yield fewer ATP molecules per pair of electrons than NADH during oxidative phosphorylation?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 6 (Section C)',
        similarityScore: 0.93,
        matchedSubtopic: 'ETC Complexes I-IV & ATP synthase chemiosmosis',
      },
      {
        id: 'pq-7',
        questionText: 'Cyanide binds tightly to Complex IV (cytochrome c oxidase). Explain why both oxidative phosphorylation AND the citric acid cycle halt immediately upon cyanide exposure.',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 7 (Section C)',
        similarityScore: 0.91,
        matchedSubtopic: 'ETC Complexes I-IV & ATP synthase chemiosmosis',
      },
      {
        id: 'pq-8',
        questionText: 'How does high cytosolic AMP versus high citrate regulate phosphofructokinase (PFK) activity in glycolysis?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 8 (Section C)',
        similarityScore: 0.88,
        matchedSubtopic: 'Glycolysis PFK allosteric regulation',
      },
    ],
    masteryStatus: 'weak',
    accuracyPct: 33,
    diagnosticReason: 'Missed 2 of 3 questions on ETC inhibition and FADH2 entry point: overlooked that Complex II pumps zero protons and that blocking Complex IV halts NAD+ regeneration for the citric acid cycle.',
    lastTestedAt: '2026-11-28T16:20:00.000Z',
  },
  {
    id: 'topic-genetics',
    code: 'Unit 4',
    title: 'DNA Replication & Gene Expression',
    subtopics: [
      'Leading vs lagging Okazaki synthesis & DNA Pol I/III',
      'Eukaryotic promoter, 5\' cap, poly-A tail & splicing',
      'Ribosome A/P/E site translation elongation',
    ],
    pastPaperCount: 2,
    mappedQuestions: [
      {
        id: 'pq-9',
        questionText: 'Why must the lagging strand be synthesized as Okazaki fragments rather than continuously, and which enzyme removes the RNA primers before DNA ligase seals the backbone?',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 9 (Section D)',
        similarityScore: 0.90,
        matchedSubtopic: 'Leading vs lagging Okazaki synthesis & DNA Pol I/III',
      },
      {
        id: 'pq-10',
        questionText: 'Trace the path of an incoming charged aminoacyl-tRNA through the A, P, and E ribosomal sites during elongation.',
        sourceCitation: 'BIO 201 Past Exam Paper — Spring 2025 · Question 10 (Section D)',
        similarityScore: 0.89,
        matchedSubtopic: 'Ribosome A/P/E site translation elongation',
      },
    ],
    masteryStatus: 'medium',
    accuracyPct: 67,
    diagnosticReason: 'Correctly identified DNA Polymerase III 5\'->3\' directionality, but confused DNA Polymerase I primer replacement with DNA ligase nick sealing.',
    lastTestedAt: '2026-11-28T16:20:00.000Z',
  },
];

export const INITIAL_DEMO_ATTEMPT: Omit<QuizAttempt, 'userId'> = {
  id: 'attempt-demo-1',
  mode: 'full_diagnostic',
  focusTopicIds: ['topic-membranes', 'topic-photosynthesis', 'topic-respiration', 'topic-genetics'],
  overallScorePct: 50,
  totalQuestions: 8,
  correctCount: 4,
  createdAt: '2026-11-28T16:20:00.000Z',
  items: [
    {
      questionId: 'dq-1',
      topicId: 'topic-membranes',
      topicTitle: 'Membrane Structure & Selective Transport',
      type: 'mcq',
      prompt: 'How does cholesterol stabilize animal cell membranes across temperature extremes?',
      userAnswer: 'It restrains phospholipid motion at 37 C and disrupts tight packing at cold temperatures.',
      correctAnswer: 'It restrains phospholipid motion at 37 C and disrupts tight packing at cold temperatures.',
      isCorrect: true,
      scorePct: 100,
      explanation: 'Correct. Cholesterol functions as a bidirectional fluidity buffer, preventing hyper-fluidity at warm temperatures and solidification in the cold.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 1, Section 1.1',
      sourceExcerpt: 'Cholesterol acts as a bidirectional fluidity buffer in animal cells: at warm temperatures (37 C) it restrains phospholipid movement to prevent excessive fluidity, whereas at cold temperatures it disrupts regular packing to prevent solidification.',
    },
    {
      questionId: 'dq-2',
      topicId: 'topic-photosynthesis',
      topicTitle: 'Photosynthesis & Chloroplast Bioenergetics',
      type: 'mcq',
      prompt: 'During non-cyclic light reactions, what directly replaces the excited electrons lost by Photosystem II (P680) and how does thylakoid lumen pH change?',
      userAnswer: 'Electrons from Photosystem I return via ferredoxin; lumen pH rises.',
      correctAnswer: 'Photolysis of H2O supplies electrons while cytochrome b6f pumps H+ into the lumen, lowering lumen pH.',
      isCorrect: false,
      scorePct: 0,
      explanation: 'Incorrect. P680 receives replacement electrons from water photolysis (2 H2O -> 4 H+ + 4 e- + O2), and cytochrome b6f pumps protons into the thylakoid lumen, making the lumen acidic (lower pH).',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 2, Section 2.1',
      sourceExcerpt: 'Photon absorption at Photosystem II (P680) excites electrons, which are replaced by photolysis of H2O... cytochrome b6f complex, which pumps H+ from the stroma into the thylakoid lumen, creating a steep proton-motive force (low lumen pH).',
    },
    {
      questionId: 'dq-3',
      topicId: 'topic-photosynthesis',
      topicTitle: 'Photosynthesis & Chloroplast Bioenergetics',
      type: 'mcq',
      prompt: 'What are the outputs of cyclic electron flow around Photosystem I?',
      userAnswer: 'ATP, NADPH, and O2 gas',
      correctAnswer: 'ATP only, without generating NADPH or O2',
      isCorrect: false,
      scorePct: 0,
      explanation: 'Incorrect. Cyclic electron flow shunts electrons from ferredoxin back to cytochrome b6f to pump protons for ATP synthase, bypassing Photosystem II (no O2) and ferredoxin-NADP+ reductase (no NADPH).',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 2, Section 2.1',
      sourceExcerpt: 'When ATP demand exceeds NADPH supply, cyclic electron flow routes electrons from ferredoxin back to cytochrome b6f, generating ATP via chemiosmosis without producing O2 or NADPH.',
    },
    {
      questionId: 'dq-4',
      topicId: 'topic-respiration',
      topicTitle: 'Cellular Respiration & Oxidative Phosphorylation',
      type: 'mcq',
      prompt: 'Why does FADH2 produce fewer ATP molecules per electron pair than NADH in mitochondrial oxidative phosphorylation?',
      userAnswer: 'FADH2 donates electrons at Complex II, which pumps zero protons across the inner membrane.',
      correctAnswer: 'FADH2 donates electrons at Complex II, which pumps zero protons across the inner membrane.',
      isCorrect: true,
      scorePct: 100,
      explanation: 'Correct. Complex II (succinate dehydrogenase) transfers FADH2 electrons directly to ubiquinone without translocating protons, bypassing Complex I.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 3, Section 3.2',
      sourceExcerpt: 'NADH donates electrons to Complex I at a higher free-energy state than FADH2, which enters at Complex II (succinate dehydrogenase, which pumps zero protons).',
    },
    {
      questionId: 'dq-5',
      topicId: 'topic-respiration',
      topicTitle: 'Cellular Respiration & Oxidative Phosphorylation',
      type: 'mcq',
      prompt: 'When cyanide blocks Complex IV, why does the Citric Acid Cycle also stop quickly?',
      userAnswer: 'Complex IV directly phosphorylates GTP in the citric acid cycle.',
      correctAnswer: 'Electron transport halts, so NADH and FADH2 cannot be re-oxidized to NAD+ and FAD required by cycle dehydrogenases.',
      isCorrect: false,
      scorePct: 0,
      explanation: 'Incorrect. The citric acid cycle depends on continuous NAD+ and FAD supply; when Complex IV is blocked by cyanide, the ETC backs up and stops oxidizing NADH/FADH2.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 3, Section 3.2',
      sourceExcerpt: 'If oxygen is absent or cyanide blocks Complex IV, electron flow halts across the entire chain, NADH cannot be re-oxidized to NAD+, and the citric acid cycle stalls.',
    },
    {
      questionId: 'dq-6',
      topicId: 'topic-respiration',
      topicTitle: 'Cellular Respiration & Oxidative Phosphorylation',
      type: 'mcq',
      prompt: 'Which combination of allosteric effectors inhibits phosphofructokinase (PFK) during glycolysis?',
      userAnswer: 'High AMP and low ATP',
      correctAnswer: 'High ATP and high citrate',
      isCorrect: false,
      scorePct: 0,
      explanation: 'Incorrect. High ATP and citrate signal energy abundance and allosterically inhibit PFK, whereas high AMP signals low energy charge and activates PFK.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 3, Section 3.1',
      sourceExcerpt: 'Phosphofructokinase (PFK) catalyzes the committed step... high ATP and citrate allosterically inhibit PFK, whereas high AMP activates it.',
    },
    {
      questionId: 'dq-7',
      topicId: 'topic-genetics',
      topicTitle: 'DNA Replication & Gene Expression',
      type: 'mcq',
      prompt: 'Why is the lagging DNA strand synthesized discontinuously as Okazaki fragments?',
      userAnswer: 'DNA polymerase III can only add nucleotides to a 3\'-OH end in the 5\'->3\' direction.',
      correctAnswer: 'DNA polymerase III can only add nucleotides to a 3\'-OH end in the 5\'->3\' direction.',
      isCorrect: true,
      scorePct: 100,
      explanation: 'Correct. Because DNA polymerase III only elongates 5\'->3\', the strand running away from the unwinding fork must be primed and synthesized in short segments.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 4, Section 4.1',
      sourceExcerpt: 'DNA polymerase III can only add nucleotides to a free 3\'-OH group, synthesizing DNA exclusively in the 5\'->3\' direction... consequently, the lagging strand is synthesized discontinuously away from the fork as Okazaki fragments.',
    },
    {
      questionId: 'dq-8',
      topicId: 'topic-membranes',
      topicTitle: 'Membrane Structure & Selective Transport',
      type: 'mcq',
      prompt: 'What is the exact transport stoichiometry of the Na+/K+ ATPase per ATP molecule hydrolyzed?',
      userAnswer: '3 Na+ exported out of the cell and 2 K+ imported into the cell',
      correctAnswer: '3 Na+ exported out of the cell and 2 K+ imported into the cell',
      isCorrect: true,
      scorePct: 100,
      explanation: 'Correct. Exporting 3 positive charges for every 2 imported makes the pump electrogenic.',
      citation: 'Campbell Study Notes — Chapters 1 to 4 · Chapter 1, Section 1.2',
      sourceExcerpt: 'The sodium-potassium pump (Na+/K+ ATPase) undergoes phosphorylation-driven conformational shifts to export 3 Na+ ions out of the cell and import 2 K+ ions into the cell per ATP hydrolyzed.',
    },
  ],
};

export const INITIAL_DEMO_PLAN: Omit<RevisionPlan, 'userId'> = {
  id: 'plan-demo-1',
  daysAvailable: 4,
  hoursPerDay: 2,
  generatedFromAttemptId: 'attempt-demo-1',
  summary: 'Prioritizing Photosynthesis (25% accuracy, 3 past-paper hits) and Cellular Respiration (33% accuracy, 3 past-paper hits) across your 8-hour window before consolidating DNA Replication and Membrane review.',
  updatedAt: '2026-11-28T16:21:00.000Z',
  tasks: [
    {
      id: 'task-1',
      dayNumber: 1,
      dayLabel: 'Day 1 · High-Risk Bioenergetics',
      topicId: 'topic-photosynthesis',
      topicTitle: 'Photosynthesis & Chloroplast Bioenergetics',
      priorityRank: 1,
      masteryStatus: 'weak',
      durationMinutes: 75,
      objective: 'Trace electron flow from H2O photolysis at P680 through cytochrome b6f proton pumping to P700 and cyclic vs non-cyclic ATP synthesis.',
      sourceCitation: 'Campbell Study Notes · Chapter 2, Section 2.1',
      practiceDrill: 'Answer Past Paper Questions 3 & 4 from memory, then run a targeted re-test on Photosynthesis.',
      completed: false,
    },
    {
      id: 'task-2',
      dayNumber: 1,
      dayLabel: 'Day 1 · High-Risk Bioenergetics',
      topicId: 'topic-photosynthesis',
      topicTitle: 'Photosynthesis & Chloroplast Bioenergetics',
      priorityRank: 2,
      masteryStatus: 'weak',
      durationMinutes: 45,
      objective: 'Review RuBisCO carbon fixation stoichiometry (9 ATP / 6 NADPH per G3P) and why stomatal closure drives photorespiration.',
      sourceCitation: 'Campbell Study Notes · Chapter 2, Section 2.2',
      practiceDrill: 'Write out the 3 phases of the Calvin cycle and solve Past Paper Question 5.',
      completed: false,
    },
    {
      id: 'task-3',
      dayNumber: 2,
      dayLabel: 'Day 2 · Respiration & Chemiosmosis',
      topicId: 'topic-respiration',
      topicTitle: 'Cellular Respiration & Oxidative Phosphorylation',
      priorityRank: 3,
      masteryStatus: 'weak',
      durationMinutes: 75,
      objective: 'Map Complexes I-IV proton translocation, explain why FADH2 yields less ATP at Complex II, and trace how Complex IV inhibitors stall NAD+ regeneration.',
      sourceCitation: 'Campbell Study Notes · Chapter 3, Section 3.2',
      practiceDrill: 'Solve Past Paper Questions 6 & 7 without looking at notes.',
      completed: false,
    },
    {
      id: 'task-4',
      dayNumber: 2,
      dayLabel: 'Day 2 · Respiration & Chemiosmosis',
      topicId: 'topic-respiration',
      topicTitle: 'Cellular Respiration & Oxidative Phosphorylation',
      priorityRank: 4,
      masteryStatus: 'weak',
      durationMinutes: 45,
      objective: 'Contrast PFK allosteric inhibition (ATP, citrate) vs activation (AMP) in glycolysis.',
      sourceCitation: 'Campbell Study Notes · Chapter 3, Section 3.1',
      practiceDrill: 'Complete a 5-question targeted re-test covering Units 2 & 3.',
      completed: false,
    },
    {
      id: 'task-5',
      dayNumber: 3,
      dayLabel: 'Day 3 · Molecular Genetics Consolidation',
      topicId: 'topic-genetics',
      topicTitle: 'DNA Replication & Gene Expression',
      priorityRank: 5,
      masteryStatus: 'medium',
      durationMinutes: 75,
      objective: 'Distinguish DNA Polymerase III (elongation), DNA Polymerase I (RNA primer replacement), and DNA ligase (nick sealing), plus A/P/E ribosomal sites.',
      sourceCitation: 'Campbell Study Notes · Chapter 4, Sections 4.1–4.2',
      practiceDrill: 'Solve Past Paper Questions 9 & 10 and verify with Explain-This-Topic.',
      completed: false,
    },
    {
      id: 'task-6',
      dayNumber: 4,
      dayLabel: 'Day 4 · Full Synthesis & Final Diagnostic',
      topicId: 'topic-membranes',
      topicTitle: 'Membrane Structure & Selective Transport',
      priorityRank: 6,
      masteryStatus: 'strong',
      durationMinutes: 60,
      objective: 'Rapid active-recall check on cholesterol buffering and Na+/K+ ATPase stoichiometry, followed by a full 8-question re-test.',
      sourceCitation: 'Campbell Study Notes · Chapter 1, Sections 1.1–1.2',
      practiceDrill: 'Run a Full Diagnostic Quiz to verify all Weak topics move to Medium or Strong.',
      completed: false,
    },
  ],
};
````

## `src/index.css`

````css
@import "tailwindcss";

@theme {
  --font-display: "Bricolage Grotesque", ui-sans-serif, system-ui, sans-serif;
  --font-sans: "Plus Jakarta Sans", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
}

@layer base {
  html {
    font-family: var(--font-sans);
  }

  h1, h2, h3, .font-display {
    font-family: var(--font-display);
  }

  code, pre, .font-mono {
    font-family: var(--font-mono);
  }
}

.tabular-nums {
  font-variant-numeric: tabular-nums;
}
````

## `src/types/gapfinder.ts`

````ts
export type MaterialCategory = 'syllabus' | 'notes' | 'past_paper';
export type MasteryStatus = 'weak' | 'medium' | 'strong' | 'untested';
export type UserRole = 'student' | 'teacher';

export interface UserProfile {
  id: string;
  name: string;
  email: string;
  role: UserRole;
  createdAt: string;
}

export interface StudyMaterial {
  id: string;
  userId: string;
  title: string;
  category: MaterialCategory;
  sourceType: 'pdf' | 'text';
  charCount: number;
  chunkCount: number;
  createdAt: string;
}

export interface MaterialChunk {
  id: string;
  materialId: string;
  userId: string;
  materialTitle: string;
  category: MaterialCategory;
  sectionLabel: string;
  content: string;
  hasEmbedding?: boolean;
  createdAt: string;
}

export interface MappedPastPaperQuestion {
  id: string;
  questionText: string;
  sourceCitation: string;
  similarityScore: number;
  matchedSubtopic: string;
}

export interface TopicNode {
  id: string;
  userId: string;
  code: string;
  title: string;
  subtopics: string[];
  pastPaperCount: number;
  mappedQuestions: MappedPastPaperQuestion[];
  masteryStatus: MasteryStatus;
  accuracyPct: number | null;
  diagnosticReason: string;
  lastTestedAt: string | null;
}

export interface QuizQuestion {
  id: string;
  topicId: string;
  topicTitle: string;
  type: 'mcq' | 'short_answer';
  prompt: string;
  options: string[];
  correctAnswer: string;
  citation: string;
  sourceExcerpt: string;
  chunkId: string;
  difficulty: 'foundational' | 'applied' | 'exam_level';
}

export interface QuizEvaluationItem {
  questionId: string;
  topicId: string;
  topicTitle: string;
  type: 'mcq' | 'short_answer';
  prompt: string;
  userAnswer: string;
  correctAnswer: string;
  isCorrect: boolean;
  scorePct: number;
  explanation: string;
  citation: string;
  sourceExcerpt: string;
}

export interface QuizAttempt {
  id: string;
  userId: string;
  mode: 'full_diagnostic' | 'targeted_retest';
  focusTopicIds: string[];
  overallScorePct: number;
  totalQuestions: number;
  correctCount: number;
  items: QuizEvaluationItem[];
  createdAt: string;
}

export interface RevisionTask {
  id: string;
  dayNumber: number;
  dayLabel: string;
  topicId: string;
  topicTitle: string;
  priorityRank: number;
  masteryStatus: MasteryStatus;
  durationMinutes: number;
  objective: string;
  sourceCitation: string;
  practiceDrill: string;
  completed: boolean;
}

export interface RevisionPlan {
  id: string;
  userId: string;
  daysAvailable: number;
  hoursPerDay: number;
  generatedFromAttemptId: string | null;
  summary: string;
  tasks: RevisionTask[];
  updatedAt: string;
}

export interface CitationChunk {
  chunkId: string;
  materialTitle: string;
  category: MaterialCategory;
  sectionLabel: string;
  excerpt: string;
  similarity: number;
}

export interface ExplainResult {
  topicTitle: string;
  question: string;
  answer: string;
  grounded: boolean;
  citations: CitationChunk[];
  pipelineTrace: {
    retrievalQuery: string;
    chunksScanned: number;
    chunksRetrieved: number;
    topSimilarity: number;
    embeddingModel: string;
    generationModel: string;
  };
}

export interface WorkspaceSnapshot {
  user: UserProfile;
  materials: StudyMaterial[];
  topics: TopicNode[];
  attempts: QuizAttempt[];
  revisionPlan: RevisionPlan | null;
  chunkStats: {
    totalChunks: number;
    embeddedChunks: number;
  };
}
````

## `src/lib/api.ts`

````ts
import type {
  ExplainResult,
  MaterialCategory,
  QuizAttempt,
  QuizQuestion,
  RevisionPlan,
  TopicNode,
  WorkspaceSnapshot,
} from '../types/gapfinder';

async function requestJson<T>(
  url: string,
  options: RequestInit & { token?: string | null } = {},
): Promise<T> {
  const { token, headers, ...rest } = options;
  const res = await fetch(url, {
    ...rest,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...(headers ?? {}),
    },
  });

  const data = await res.json().catch(() => ({}));
  if (!res.ok) {
    throw new Error((data as { error?: string }).error || `Request failed (${res.status})`);
  }
  return data as T;
}

export const api = {
  login(email: string, password: string) {
    return requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email, password }),
    });
  },

  register(name: string, email: string, password: string, loadSamplePack: boolean) {
    return requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/register', {
      method: 'POST',
      body: JSON.stringify({ name, email, password, loadSamplePack }),
    });
  },

  loginDemo() {
    return requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/demo', {
      method: 'POST',
    });
  },

  getWorkspace(token: string) {
    return requestJson<WorkspaceSnapshot>('/api/workspace', { token });
  },

  loadSamplePack(token: string) {
    return requestJson<WorkspaceSnapshot>('/api/materials/load-sample', {
      method: 'POST',
      token,
    });
  },

  uploadMaterial(
    token: string,
    payload: {
      title: string;
      category: MaterialCategory;
      sourceType: 'pdf' | 'text';
      textContent?: string;
      pdfBase64?: string;
    },
  ) {
    return requestJson<WorkspaceSnapshot>('/api/materials', {
      method: 'POST',
      token,
      body: JSON.stringify(payload),
    });
  },

  deleteMaterial(token: string, id: string) {
    return requestJson<WorkspaceSnapshot>(`/api/materials/${encodeURIComponent(id)}`, {
      method: 'DELETE',
      token,
    });
  },

  buildTopicMap(token: string) {
    return requestJson<{ topics: TopicNode[]; snapshot: WorkspaceSnapshot }>('/api/topics/build', {
      method: 'POST',
      token,
    });
  },

  generateQuiz(token: string, focusTopicIds: string[], questionCount: number) {
    return requestJson<{
      questions: QuizQuestion[];
      retrievalLog: Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }>;
    }>('/api/quiz/generate', {
      method: 'POST',
      token,
      body: JSON.stringify({ focusTopicIds, questionCount }),
    });
  },

  submitQuiz(
    token: string,
    mode: 'full_diagnostic' | 'targeted_retest',
    questions: QuizQuestion[],
    answers: Record<string, string>,
  ) {
    return requestJson<{
      attempt: QuizAttempt;
      updatedTopics: TopicNode[];
      updatedPlan: RevisionPlan | null;
      snapshot: WorkspaceSnapshot;
    }>('/api/quiz/submit', {
      method: 'POST',
      token,
      body: JSON.stringify({ mode, questions, answers }),
    });
  },

  generatePlan(token: string, daysAvailable: number, hoursPerDay: number) {
    return requestJson<{ plan: RevisionPlan; snapshot: WorkspaceSnapshot }>('/api/plan/generate', {
      method: 'POST',
      token,
      body: JSON.stringify({ daysAvailable, hoursPerDay }),
    });
  },

  toggleTask(token: string, taskId: string, completed: boolean) {
    return requestJson<{ plan: RevisionPlan; snapshot: WorkspaceSnapshot }>(
      `/api/plan/tasks/${encodeURIComponent(taskId)}`,
      {
        method: 'PATCH',
        token,
        body: JSON.stringify({ completed }),
      },
    );
  },

  explainTopic(token: string, topicTitle: string, question: string) {
    return requestJson<ExplainResult>('/api/explain', {
      method: 'POST',
      token,
      body: JSON.stringify({ topicTitle, question }),
    });
  },
};
````

## `src/App.tsx`

````tsx
import React, { useState } from 'react';
import {
  Activity,
  BookOpen,
  CalendarClock,
  FileText,
  LogOut,
  Menu,
  Play,
  Stethoscope,
  TrendingUp,
  X,
} from 'lucide-react';
import { AuthView } from './components/AuthView';
import { DiagnosticQuizView } from './components/DiagnosticQuizView';
import { ExplainTopicView } from './components/ExplainTopicView';
import { GapReportView } from './components/GapReportView';
import { MaterialsTopicMapView } from './components/MaterialsTopicMapView';
import { ProgressAndRagView } from './components/ProgressAndRagView';
import { RevisionPlanView } from './components/RevisionPlanView';
import type { WorkspaceSnapshot } from './types/gapfinder';

type WorkspaceTab = 'gap-report' | 'materials' | 'quiz' | 'plan' | 'explain' | 'progress';

const NAV_ITEMS: Array<{
  id: WorkspaceTab;
  label: string;
  Icon: React.FC<{ className?: string }>;
}> = [
  { id: 'gap-report', label: 'Gap Report', Icon: Stethoscope },
  { id: 'materials', label: 'Materials & Map', Icon: FileText },
  { id: 'quiz', label: 'Diagnostic Quiz', Icon: Activity },
  { id: 'plan', label: 'Revision Plan', Icon: CalendarClock },
  { id: 'explain', label: 'Explain Topic', Icon: BookOpen },
  { id: 'progress', label: 'Progress & RAG', Icon: TrendingUp },
];

export default function App() {
  const [token, setToken] = useState<string | null>(null);
  const [snapshot, setSnapshot] = useState<WorkspaceSnapshot | null>(null);
  const [activeTab, setActiveTab] = useState<WorkspaceTab>('gap-report');
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);

  // Cross-view handoff states
  const [quizFocusTopicIds, setQuizFocusTopicIds] = useState<string[]>([]);
  const [quizMode, setQuizMode] = useState<'full_diagnostic' | 'targeted_retest'>('full_diagnostic');
  const [quizAutoStartSignal, setQuizAutoStartSignal] = useState(0);
  const [explainTopicTitle, setExplainTopicTitle] = useState('');

  if (!token || !snapshot) {
    return (
      <AuthView
        onAuthenticated={(newToken, initialSnapshot) => {
          setToken(newToken);
          setSnapshot(initialSnapshot);
          setActiveTab(initialSnapshot.topics.length > 0 ? 'gap-report' : 'materials');
        }}
      />
    );
  }

  const handleStartQuiz = (
    focusTopicIds: string[],
    mode: 'full_diagnostic' | 'targeted_retest',
  ) => {
    setQuizFocusTopicIds(focusTopicIds);
    setQuizMode(mode);
    setQuizAutoStartSignal((n) => n + 1);
    setActiveTab('quiz');
    setMobileMenuOpen(false);
  };

  const handleExplainTopic = (topicTitle: string) => {
    setExplainTopicTitle(topicTitle);
    setActiveTab('explain');
    setMobileMenuOpen(false);
  };

  const handleSignOut = () => {
    setToken(null);
    setSnapshot(null);
    setQuizFocusTopicIds([]);
    setExplainTopicTitle('');
  };

  const activeNavLabel = NAV_ITEMS.find((item) => item.id === activeTab)?.label ?? 'Workspace';

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 flex flex-col">
      {/* Top Bar: Clean 3-zone header */}
      <header className="sticky top-0 z-30 bg-white border-b border-slate-200 px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-8">
        <div className="flex items-center gap-3 min-w-0">
          <button
            type="button"
            onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
            aria-label="Toggle navigation"
            className="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 cursor-pointer"
          >
            {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
          </button>
          <span className="font-display text-lg font-bold tracking-tight text-slate-900 whitespace-nowrap shrink-0">
            GapFinder AI
          </span>
        </div>

        <nav className="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <button
            type="button"
            onClick={() => setActiveTab('gap-report')}
            className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
              activeTab === 'gap-report' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''
            }`}
          >
            Diagnosis
          </button>
          <button
            type="button"
            onClick={() => setActiveTab('materials')}
            className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
              activeTab === 'materials' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''
            }`}
          >
            Topic Map
          </button>
          <button
            type="button"
            onClick={() => setActiveTab('plan')}
            className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
              activeTab === 'plan' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''
            }`}
          >
            Revision Plan
          </button>
          <button
            type="button"
            onClick={() => setActiveTab('progress')}
            className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
              activeTab === 'progress' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''
            }`}
          >
            RAG &amp; Progress
          </button>
        </nav>

        <div className="flex items-center gap-3 shrink-0">
          <button
            type="button"
            onClick={() => {
              setQuizFocusTopicIds(snapshot.topics.map((t) => t.id));
              setQuizMode('full_diagnostic');
              setActiveTab('quiz');
            }}
            className="px-4 py-2 text-xs font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-1.5 whitespace-nowrap shrink-0 cursor-pointer"
          >
            <Play className="w-3.5 h-3.5" />
            <span>Diagnostic Quiz</span>
          </button>
        </div>
      </header>

      <div className="flex-1 flex max-w-[1440px] w-full mx-auto">
        {/* Desktop Sidebar */}
        <aside className="hidden lg:flex flex-col justify-between w-64 shrink-0 border-r border-slate-200 bg-white px-4 py-6">
          <div className="space-y-1">
            <div className="px-3 pb-2 text-xs font-semibold text-slate-400">
              Diagnostic Loop
            </div>
            {NAV_ITEMS.map((item) => {
              const Icon = item.Icon;
              const isActive = activeTab === item.id;
              return (
                <button
                  key={item.id}
                  type="button"
                  onClick={() => setActiveTab(item.id)}
                  className={`w-full flex items-center gap-3 px-3 py-2.5 text-sm font-medium rounded-lg transition-colors whitespace-nowrap cursor-pointer ${
                    isActive
                      ? 'bg-blue-50 text-blue-700 font-semibold'
                      : 'text-slate-700 hover:bg-slate-100 hover:text-slate-900'
                  }`}
                >
                  <Icon className="w-4 h-4 shrink-0" />
                  <span className="truncate">{item.label}</span>
                </button>
              );
            })}
          </div>

          <div className="pt-6 border-t border-slate-200 space-y-3 px-2">
            <div className="min-w-0">
              <div className="text-sm font-semibold text-slate-900 truncate">
                {snapshot.user.name}
              </div>
              <div className="text-xs text-slate-500 truncate">{snapshot.user.email}</div>
            </div>
            <button
              type="button"
              onClick={handleSignOut}
              className="w-full py-2 px-3 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors flex items-center justify-center gap-2 cursor-pointer"
            >
              <LogOut className="w-3.5 h-3.5" />
              <span>Sign Out</span>
            </button>
          </div>
        </aside>

        {/* Mobile Drawer */}
        {mobileMenuOpen && (
          <div className="lg:hidden fixed inset-0 top-16 z-20 bg-slate-900/20">
            <div className="w-72 h-full bg-white border-r border-slate-200 p-4 flex flex-col justify-between">
              <div className="space-y-1">
                {NAV_ITEMS.map((item) => {
                  const Icon = item.Icon;
                  const isActive = activeTab === item.id;
                  return (
                    <button
                      key={item.id}
                      type="button"
                      onClick={() => {
                        setActiveTab(item.id);
                        setMobileMenuOpen(false);
                      }}
                      className={`w-full flex items-center gap-3 px-3 py-2.5 text-sm font-medium rounded-lg transition-colors cursor-pointer ${
                        isActive ? 'bg-blue-50 text-blue-700 font-semibold' : 'text-slate-700'
                      }`}
                    >
                      <Icon className="w-4 h-4 shrink-0" />
                      <span>{item.label}</span>
                    </button>
                  );
                })}
              </div>
              <div className="pt-4 border-t border-slate-200 space-y-2">
                <div className="text-xs font-semibold text-slate-900">{snapshot.user.name}</div>
                <button
                  type="button"
                  onClick={handleSignOut}
                  className="w-full py-2 px-3 text-xs font-semibold text-slate-700 bg-slate-100 rounded-lg flex items-center justify-center gap-2 cursor-pointer"
                >
                  <LogOut className="w-3.5 h-3.5" />
                  <span>Sign Out</span>
                </button>
              </div>
            </div>
          </div>
        )}

        {/* Main Viewport */}
        <main className="flex-1 min-w-0 p-4 sm:p-6 lg:p-8">
          <div className="mb-4 text-xs text-slate-500 font-mono">
            Workspace / {activeNavLabel}
          </div>

          {activeTab === 'gap-report' && (
            <GapReportView
              topics={snapshot.topics}
              attempts={snapshot.attempts}
              revisionPlan={snapshot.revisionPlan}
              onStartQuiz={handleStartQuiz}
              onExplainTopic={handleExplainTopic}
              onNavigate={(tab) => setActiveTab(tab)}
            />
          )}

          {activeTab === 'materials' && (
            <MaterialsTopicMapView
              token={token}
              materials={snapshot.materials}
              topics={snapshot.topics}
              chunkStats={snapshot.chunkStats}
              onSnapshotUpdated={setSnapshot}
              onStartQuiz={handleStartQuiz}
            />
          )}

          {activeTab === 'quiz' && (
            <DiagnosticQuizView
              token={token}
              topics={snapshot.topics}
              initialFocusTopicIds={quizFocusTopicIds}
              initialMode={quizMode}
              autoStartSignal={quizAutoStartSignal}
              onQuizEvaluated={setSnapshot}
              onViewGapReport={() => setActiveTab('gap-report')}
              onViewPlan={() => setActiveTab('plan')}
            />
          )}

          {activeTab === 'plan' && (
            <RevisionPlanView
              token={token}
              plan={snapshot.revisionPlan}
              topics={snapshot.topics}
              onSnapshotUpdated={setSnapshot}
              onStartQuiz={handleStartQuiz}
              onExplainTopic={handleExplainTopic}
            />
          )}

          {activeTab === 'explain' && (
            <ExplainTopicView
              token={token}
              topics={snapshot.topics}
              initialTopicTitle={explainTopicTitle}
            />
          )}

          {activeTab === 'progress' && (
            <ProgressAndRagView
              attempts={snapshot.attempts}
              topics={snapshot.topics}
              chunkStats={snapshot.chunkStats}
            />
          )}
        </main>
      </div>
    </div>
  );
}
````

## `src/components/AuthView.tsx`

````tsx
import React, { useState } from 'react';
import { ArrowRight, BookOpenCheck, CheckCircle2, Lock, Mail, User } from 'lucide-react';
import { api } from '../lib/api';
import type { WorkspaceSnapshot } from '../types/gapfinder';

interface AuthViewProps {
  onAuthenticated: (token: string, snapshot: WorkspaceSnapshot) => void;
}

export const AuthView: React.FC<AuthViewProps> = ({ onAuthenticated }) => {
  const [mode, setMode] = useState<'login' | 'register'>('login');
  const [name, setName] = useState('');
  const [email, setEmail] = useState('alex.rivera@university.edu');
  const [password, setPassword] = useState('gapfinder2026');
  const [loadSamplePack, setLoadSamplePack] = useState(true);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [imgFailed, setImgFailed] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    setLoading(true);
    try {
      const res =
        mode === 'login'
          ? await api.login(email, password)
          : await api.register(name, email, password, loadSamplePack);
      onAuthenticated(res.token, res.snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Authentication failed.');
    } finally {
      setLoading(false);
    }
  };

  const handleDemoLogin = async () => {
    setError(null);
    setLoading(true);
    try {
      const res = await api.loginDemo();
      onAuthenticated(res.token, res.snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Demo login failed.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 flex flex-col">
      <header className="w-full border-b border-slate-200 bg-white px-6 lg:px-12 py-4 flex items-center justify-between gap-8">
        <div className="font-display text-lg font-bold tracking-tight text-slate-900 whitespace-nowrap shrink-0">
          GapFinder AI
        </div>
        <div className="hidden md:flex items-center gap-6 text-sm text-slate-600">
          <span className="whitespace-nowrap shrink-0">Syllabus Mapping</span>
          <span className="text-slate-300" aria-hidden="true">·</span>
          <span className="whitespace-nowrap shrink-0">Cited Diagnostics</span>
          <span className="text-slate-300" aria-hidden="true">·</span>
          <span className="whitespace-nowrap shrink-0">Adaptive Revision Plans</span>
        </div>
        <button
          type="button"
          onClick={handleDemoLogin}
          disabled={loading}
          className="px-4 py-2 text-xs font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors whitespace-nowrap shrink-0 disabled:opacity-60 cursor-pointer"
        >
          Launch Demo Student
        </button>
      </header>

      <main className="flex-1 max-w-6xl w-full mx-auto px-6 lg:px-10 py-10 lg:py-16 grid grid-cols-1 lg:grid-cols-12 gap-10 items-stretch">
        <section className="lg:col-span-7 flex flex-col justify-between gap-8">
          <div className="space-y-5">
            <p className="text-xs font-semibold tracking-wide text-blue-700">
              Diagnostic Study Engine · Retrieval-Augmented Generation
            </p>
            <h1 className="font-display text-3xl sm:text-4xl lg:text-[2.65rem] font-bold tracking-tight text-slate-900 leading-[1.12] [text-wrap:balance]">
              Stop re-reading chapters you already know. Diagnose what you are missing.
            </h1>
            <p className="text-base text-slate-600 leading-relaxed max-w-2xl">
              Upload your syllabus, lecture notes, and past papers. GapFinder maps exam weight across your curriculum, tests you strictly from your own materials with section citations, diagnoses weak topics, and builds a timed revision plan that updates as you improve.
            </p>
          </div>

          <div className="rounded-xl overflow-hidden border border-slate-200 bg-white">
            {!imgFailed ? (
              <img
                src="/src/assets/images/study_diagnostic_hero_1795957012082.jpg"
                alt="Annotated biology syllabus and study notes on an architectural desk"
                referrerPolicy="no-referrer"
                onError={() => setImgFailed(true)}
                className="w-full h-56 sm:h-64 object-cover"
              />
            ) : (
              <div className="w-full h-56 bg-gradient-to-br from-slate-100 to-blue-50 flex flex-col items-center justify-center p-6 text-center">
                <BookOpenCheck className="w-8 h-8 text-blue-600 mb-2" />
                <p className="text-sm font-medium text-slate-700">Diagnostic Curriculum Workspace</p>
              </div>
            )}
            <div className="p-5 grid grid-cols-1 sm:grid-cols-3 gap-4 border-t border-slate-200 bg-white">
              <div>
                <p className="text-xs font-semibold text-slate-900">1. Map & Weight</p>
                <p className="text-xs text-slate-600 mt-1">Links past-paper questions to syllabus units via embeddings.</p>
              </div>
              <div>
                <p className="text-xs font-semibold text-slate-900">2. Diagnose Gaps</p>
                <p className="text-xs text-slate-600 mt-1">Classifies Weak, Medium, and Strong topics with cited reasons.</p>
              </div>
              <div>
                <p className="text-xs font-semibold text-slate-900">3. Rebalance Plan</p>
                <p className="text-xs text-slate-600 mt-1">Fits your exact days and daily hours, updating after re-tests.</p>
              </div>
            </div>
          </div>
        </section>

        <section className="lg:col-span-5 flex flex-col justify-center">
          <div className="bg-white border border-slate-200 rounded-xl p-6 sm:p-8 shadow-sm">
            <div className="flex items-center gap-1 p-1 bg-slate-100 rounded-lg mb-6">
              <button
                type="button"
                onClick={() => {
                  setMode('login');
                  setError(null);
                }}
                className={`flex-1 py-2 px-3 text-xs font-semibold rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                  mode === 'login' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-600 hover:text-slate-900'
                }`}
              >
                Sign In
              </button>
              <button
                type="button"
                onClick={() => {
                  setMode('register');
                  setError(null);
                  setEmail('');
                  setPassword('');
                }}
                className={`flex-1 py-2 px-3 text-xs font-semibold rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                  mode === 'register' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-600 hover:text-slate-900'
                }`}
              >
                Create Account
              </button>
            </div>

            <div className="mb-6">
              <h2 className="font-display text-xl font-bold text-slate-900">
                {mode === 'login' ? 'Sign in to your study workspace' : 'Create a student profile'}
              </h2>
              <p className="text-xs text-slate-600 mt-1">
                {mode === 'login'
                  ? 'Your uploaded materials, quiz attempts, and revision plans are saved automatically.'
                  : 'Start with a clean slate or preload the Biology 201 exam study pack.'}
              </p>
            </div>

            {error && (
              <div className="mb-4 p-3 rounded-lg border border-red-200 bg-red-50 text-xs text-red-800">
                {error}
              </div>
            )}

            <form onSubmit={handleSubmit} className="space-y-4">
              {mode === 'register' && (
                <div>
                  <label className="block text-xs font-medium text-slate-700 mb-1.5" htmlFor="auth-name">
                    Full Name
                  </label>
                  <div className="relative">
                    <User className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
                    <input
                      id="auth-name"
                      type="text"
                      required
                      value={name}
                      onChange={(e) => setName(e.target.value)}
                      placeholder="Jordan Patel"
                      className="w-full pl-9 pr-3 py-2.5 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600 focus:border-transparent"
                    />
                  </div>
                </div>
              )}

              <div>
                <label className="block text-xs font-medium text-slate-700 mb-1.5" htmlFor="auth-email">
                  Email Address
                </label>
                <div className="relative">
                  <Mail className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
                  <input
                    id="auth-email"
                    type="email"
                    required
                    value={email}
                    onChange={(e) => setEmail(e.target.value)}
                    placeholder="student@university.edu"
                    className="w-full pl-9 pr-3 py-2.5 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600 focus:border-transparent"
                  />
                </div>
              </div>

              <div>
                <label className="block text-xs font-medium text-slate-700 mb-1.5" htmlFor="auth-password">
                  Password
                </label>
                <div className="relative">
                  <Lock className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
                  <input
                    id="auth-password"
                    type="password"
                    required
                    minLength={6}
                    value={password}
                    onChange={(e) => setPassword(e.target.value)}
                    placeholder="••••••••"
                    className="w-full pl-9 pr-3 py-2.5 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600 focus:border-transparent"
                  />
                </div>
              </div>

              {mode === 'register' && (
                <label className="flex items-start gap-2.5 pt-1 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={loadSamplePack}
                    onChange={(e) => setLoadSamplePack(e.target.checked)}
                    className="mt-0.5 rounded border-slate-300 text-blue-600 focus:ring-blue-600"
                  />
                  <span className="text-xs text-slate-600">
                    Include sample Biology 201 syllabus, notes, and 2025 past paper so I can test immediately
                  </span>
                </label>
              )}

              <button
                type="submit"
                disabled={loading}
                className="w-full py-2.5 px-4 text-sm font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-lg transition-colors flex items-center justify-center gap-2 disabled:opacity-60 cursor-pointer"
              >
                <span>{loading ? 'Signing in...' : mode === 'login' ? 'Sign In' : 'Create Student Account'}</span>
                <ArrowRight className="w-4 h-4" />
              </button>
            </form>

            <div className="mt-6 pt-5 border-t border-slate-200 space-y-3">
              <div className="flex items-center justify-between text-xs text-slate-600">
                <span className="font-semibold text-slate-800">Judge & Tester Demo Account</span>
                <span className="font-mono text-[11px] text-slate-500">Pre-seeded BIO 201</span>
              </div>
              <div className="p-3 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-700 font-mono space-y-1">
                <div>Email: alex.rivera@university.edu</div>
                <div>Pass: gapfinder2026</div>
              </div>
              <button
                type="button"
                onClick={handleDemoLogin}
                disabled={loading}
                className="w-full py-2.5 px-4 text-xs font-semibold text-blue-700 bg-blue-50 hover:bg-blue-100 border border-blue-200 rounded-lg transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-60"
              >
                <CheckCircle2 className="w-4 h-4" />
                <span>Sign in with Demo Student (1-Click)</span>
              </button>
            </div>
          </div>
        </section>
      </main>
    </div>
  );
};
````

## `src/components/GapReportView.tsx`

````tsx
import React, { useState } from 'react';
import {
  AlertTriangle,
  ArrowRight,
  BookOpen,
  CheckCircle2,
  CircleAlert,
  Download,
  HelpCircle,
  Play,
  Target,
} from 'lucide-react';
import type { MasteryStatus, QuizAttempt, RevisionPlan, TopicNode } from '../types/gapfinder';

interface GapReportViewProps {
  topics: TopicNode[];
  attempts: QuizAttempt[];
  revisionPlan: RevisionPlan | null;
  onStartQuiz: (focusTopicIds: string[], mode: 'full_diagnostic' | 'targeted_retest') => void;
  onExplainTopic: (topicTitle: string) => void;
  onNavigate: (tab: 'materials' | 'quiz' | 'plan' | 'explain' | 'progress') => void;
}

const STATUS_META: Record<
  MasteryStatus,
  { label: string; badgeClass: string; Icon: React.FC<{ className?: string }> }
> = {
  weak: {
    label: 'WEAK · Needs serious work',
    badgeClass: 'bg-red-50 text-red-700 border-red-200',
    Icon: AlertTriangle,
  },
  medium: {
    label: 'MEDIUM · Partly understood',
    badgeClass: 'bg-amber-50 text-amber-800 border-amber-200',
    Icon: CircleAlert,
  },
  strong: {
    label: 'STRONG · Mastered',
    badgeClass: 'bg-emerald-50 text-emerald-700 border-emerald-200',
    Icon: CheckCircle2,
  },
  untested: {
    label: 'UNTESTED · Needs diagnosis',
    badgeClass: 'bg-slate-100 text-slate-700 border-slate-200',
    Icon: HelpCircle,
  },
};

export const GapReportView: React.FC<GapReportViewProps> = ({
  topics,
  attempts,
  revisionPlan,
  onStartQuiz,
  onExplainTopic,
  onNavigate,
}) => {
  const [filter, setFilter] = useState<'all' | MasteryStatus>('all');

  const weakTopics = topics.filter((t) => t.masteryStatus === 'weak');
  const mediumTopics = topics.filter((t) => t.masteryStatus === 'medium');
  const strongTopics = topics.filter((t) => t.masteryStatus === 'strong');
  const latestAttempt = attempts.length > 0 ? attempts[attempts.length - 1] : null;

  const filteredTopics =
    filter === 'all' ? topics : topics.filter((t) => t.masteryStatus === filter);

  const sortedTopics = [...filteredTopics].sort((a, b) => {
    const order: Record<MasteryStatus, number> = { weak: 0, medium: 1, untested: 2, strong: 3 };
    if (order[a.masteryStatus] !== order[b.masteryStatus]) {
      return order[a.masteryStatus] - order[b.masteryStatus];
    }
    return b.pastPaperCount - a.pastPaperCount;
  });

  const handleDownloadReport = () => {
    const lines: string[] = [
      '# GapFinder AI — Diagnostic Gap Report',
      `Generated: ${new Date().toLocaleString()}`,
      latestAttempt
        ? `Latest Attempt Score: ${latestAttempt.overallScorePct}% (${latestAttempt.correctCount}/${latestAttempt.totalQuestions})`
        : 'Status: No diagnostic attempts completed yet',
      '',
      '## Topic Diagnosis',
      ...sortedTopics.map((t) =>
        [
          `### ${t.code}: ${t.title}`,
          `- Status: ${t.masteryStatus.toUpperCase()}${t.accuracyPct !== null ? ` (${t.accuracyPct}% accuracy)` : ''}`,
          `- Past-Paper Frequency: ${t.pastPaperCount} question(s)`,
          `- Reason: ${t.diagnosticReason}`,
          '',
        ].join('\n'),
      ),
    ];

    if (revisionPlan) {
      lines.push('## Personalized Revision Plan');
      lines.push(`Window: ${revisionPlan.daysAvailable} days · ${revisionPlan.hoursPerDay} hrs/day`);
      lines.push(revisionPlan.summary, '');
      for (const task of revisionPlan.tasks) {
        lines.push(
          `- [Day ${task.dayNumber}] **${task.topicTitle}** (${task.durationMinutes} min, ${task.sourceCitation}): ${task.objective}`,
        );
      }
    }

    const blob = new Blob([lines.join('\n')], { type: 'text/markdown;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'gapfinder-diagnostic-report.md';
    a.click();
    URL.revokeObjectURL(url);
  };

  if (topics.length === 0) {
    return (
      <div className="bg-white border border-slate-200 rounded-xl p-10 text-center max-w-2xl mx-auto mt-8">
        <Target className="w-10 h-10 text-blue-600 mx-auto mb-3" />
        <h2 className="font-display text-xl font-bold text-slate-900">No curriculum mapped yet</h2>
        <p className="text-sm text-slate-600 mt-2 mb-6">
          Upload your syllabus, lecture notes, and past exam papers first, then generate your Topic Map to begin your diagnostic evaluation.
        </p>
        <button
          type="button"
          onClick={() => onNavigate('materials')}
          className="px-5 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors cursor-pointer"
        >
          Go to Materials & Topic Map
        </button>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      {/* Primary Diagnostic Summary Header */}
      <section className="bg-white border border-slate-200 rounded-xl p-6">
        <div className="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
          <div className="space-y-2 max-w-2xl">
            <div className="text-xs font-medium text-slate-500">
              Diagnostic Gap Report · {topics.length} syllabus units ·{' '}
              {latestAttempt
                ? `Latest attempt ${latestAttempt.overallScorePct}% (${latestAttempt.correctCount}/${latestAttempt.totalQuestions})`
                : 'Awaiting first quiz'}
            </div>
            <h1 className="font-display text-2xl font-bold text-slate-900">
              {weakTopics.length > 0
                ? `${weakTopics.length} weak ${weakTopics.length === 1 ? 'topic needs' : 'topics need'} immediate intervention`
                : mediumTopics.length > 0
                ? `${mediumTopics.length} medium ${mediumTopics.length === 1 ? 'topic' : 'topics'} ready to consolidate`
                : 'All diagnosed topics are currently strong'}
            </h1>
            <p className="text-sm text-slate-600 leading-relaxed">
              {weakTopics.length > 0
                ? `Highest exam risk: ${weakTopics.map((w) => w.title).join(' and ')}. Focus your next study block here before reviewing stronger chapters.`
                : 'Take a full diagnostic quiz or targeted re-test to keep verifying retention against your uploaded materials.'}
            </p>
          </div>

          <div className="flex flex-wrap items-center gap-3 shrink-0">
            {weakTopics.length > 0 && (
              <button
                type="button"
                onClick={() =>
                  onStartQuiz(
                    weakTopics.map((t) => t.id),
                    'targeted_retest',
                  )
                }
                className="px-4 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-2 whitespace-nowrap cursor-pointer"
              >
                <Play className="w-4 h-4" />
                <span>Re-test Weak Topics</span>
              </button>
            )}
            <button
              type="button"
              onClick={() => onNavigate('plan')}
              className="px-4 py-2.5 text-sm font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors flex items-center gap-2 whitespace-nowrap cursor-pointer"
            >
              <span>{revisionPlan ? 'Open Revision Plan' : 'Build Revision Plan'}</span>
              <ArrowRight className="w-4 h-4" />
            </button>
          </div>
        </div>

        {/* 4-column Diagnostic KPI Strip */}
        <div className="grid grid-cols-2 lg:grid-cols-4 gap-4 mt-6 pt-6 border-t border-slate-200">
          <div>
            <div className="text-xs font-medium text-slate-500">Weak Topics</div>
            <div className="mt-1 flex items-baseline gap-2">
              <span className="font-mono text-2xl font-bold text-red-700 tabular-nums">
                {weakTopics.length}
              </span>
              <span className="text-xs text-red-700 font-medium">Critical focus</span>
            </div>
          </div>
          <div>
            <div className="text-xs font-medium text-slate-500">Medium Topics</div>
            <div className="mt-1 flex items-baseline gap-2">
              <span className="font-mono text-2xl font-bold text-amber-700 tabular-nums">
                {mediumTopics.length}
              </span>
              <span className="text-xs text-amber-800 font-medium">Partial mastery</span>
            </div>
          </div>
          <div>
            <div className="text-xs font-medium text-slate-500">Strong Topics</div>
            <div className="mt-1 flex items-baseline gap-2">
              <span className="font-mono text-2xl font-bold text-emerald-700 tabular-nums">
                {strongTopics.length}
              </span>
              <span className="text-xs text-emerald-700 font-medium">Exam ready</span>
            </div>
          </div>
          <div>
            <div className="text-xs font-medium text-slate-500">Quiz Attempts Logged</div>
            <div className="mt-1 flex items-baseline gap-2">
              <span className="font-mono text-2xl font-bold text-slate-900 tabular-nums">
                {attempts.length}
              </span>
              <span className="text-xs text-slate-600">
                {latestAttempt ? `Last: ${latestAttempt.overallScorePct}%` : 'No attempts yet'}
              </span>
            </div>
          </div>
        </div>
      </section>

      {/* Filter Bar */}
      <div className="flex flex-wrap items-center justify-between gap-4">
        <div className="flex items-center gap-1 p-1 bg-slate-200/70 rounded-lg">
          {(['all', 'weak', 'medium', 'strong', 'untested'] as const).map((key) => {
            const count =
              key === 'all' ? topics.length : topics.filter((t) => t.masteryStatus === key).length;
            if (key === 'untested' && count === 0) return null;
            return (
              <button
                key={key}
                type="button"
                onClick={() => setFilter(key)}
                className={`px-3 py-1.5 text-xs font-semibold rounded-md transition-colors whitespace-nowrap cursor-pointer ${
                  filter === key
                    ? 'bg-white text-slate-900 shadow-sm'
                    : 'text-slate-600 hover:text-slate-900'
                }`}
              >
                {key === 'all' ? 'All Topics' : key.charAt(0).toUpperCase() + key.slice(1)} ({count})
              </button>
            );
          })}
        </div>

        <div className="flex items-center gap-4">
          <button
            type="button"
            onClick={handleDownloadReport}
            className="inline-flex items-center gap-1.5 text-xs font-semibold text-slate-700 hover:text-slate-900 whitespace-nowrap cursor-pointer"
          >
            <Download className="w-3.5 h-3.5" />
            <span>Export Report (.md)</span>
          </button>
          <button
            type="button"
            onClick={() =>
              onStartQuiz(
                topics.map((t) => t.id),
                'full_diagnostic',
              )
            }
            className="text-xs font-semibold text-blue-700 hover:text-blue-800 hover:underline whitespace-nowrap cursor-pointer"
          >
            Run Full Syllabus Diagnostic →
          </button>
        </div>
      </div>

      {/* Topic Diagnosis List */}
      <div className="grid grid-cols-1 gap-4">
        {sortedTopics.map((topic) => {
          const meta = STATUS_META[topic.masteryStatus];
          const StatusIcon = meta.Icon;
          return (
            <article
              key={topic.id}
              className="bg-white border border-slate-200 rounded-xl p-5 sm:p-6 flex flex-col lg:flex-row lg:items-start lg:justify-between gap-5"
            >
              <div className="space-y-3 flex-1">
                <div className="flex flex-wrap items-center gap-3">
                  <span
                    className={`inline-flex items-center gap-1.5 px-2.5 py-1 text-xs font-semibold border rounded-md ${meta.badgeClass}`}
                  >
                    <StatusIcon className="w-3.5 h-3.5" />
                    <span>{meta.label}</span>
                  </span>
                  <span className="text-xs text-slate-500 font-mono tabular-nums">
                    {topic.code} · {topic.pastPaperCount} past-paper{' '}
                    {topic.pastPaperCount === 1 ? 'hit' : 'hits'}
                    {topic.accuracyPct !== null ? ` · ${topic.accuracyPct}% accuracy` : ''}
                  </span>
                </div>

                <div>
                  <h3 className="font-display text-lg font-bold text-slate-900">{topic.title}</h3>
                  <p className="text-sm text-slate-700 mt-1.5 leading-relaxed">
                    <span className="font-semibold text-slate-900">Diagnosis: </span>
                    {topic.diagnosticReason}
                  </p>
                </div>

                <div className="text-xs text-slate-500">
                  <span className="font-medium text-slate-700">Subtopics: </span>
                  {topic.subtopics.join(' · ')}
                </div>
              </div>

              <div className="flex sm:flex-row lg:flex-col items-stretch sm:items-center lg:items-end gap-2.5 shrink-0">
                <button
                  type="button"
                  onClick={() => onStartQuiz([topic.id], 'targeted_retest')}
                  className="px-3.5 py-2 text-xs font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-lg transition-colors flex items-center justify-center gap-1.5 whitespace-nowrap cursor-pointer"
                >
                  <Play className="w-3.5 h-3.5" />
                  <span>Re-test Topic</span>
                </button>
                <button
                  type="button"
                  onClick={() => onExplainTopic(topic.title)}
                  className="px-3.5 py-2 text-xs font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-200 rounded-lg transition-colors flex items-center justify-center gap-1.5 whitespace-nowrap cursor-pointer"
                >
                  <BookOpen className="w-3.5 h-3.5" />
                  <span>Explain From Notes</span>
                </button>
              </div>
            </article>
          );
        })}
      </div>
    </div>
  );
};
````

## `src/components/MaterialsTopicMapView.tsx`

````tsx
import React, { useRef, useState } from 'react';
import {
  ChevronDown,
  ChevronUp,
  FileText,
  Layers,
  Loader2,
  Network,
  Plus,
  Trash2,
  Upload,
} from 'lucide-react';
import { api } from '../lib/api';
import type { MaterialCategory, StudyMaterial, TopicNode, WorkspaceSnapshot } from '../types/gapfinder';

interface MaterialsTopicMapViewProps {
  token: string;
  materials: StudyMaterial[];
  topics: TopicNode[];
  chunkStats: { totalChunks: number; embeddedChunks: number };
  onSnapshotUpdated: (snapshot: WorkspaceSnapshot) => void;
  onStartQuiz: (focusTopicIds: string[], mode: 'full_diagnostic' | 'targeted_retest') => void;
}

const CATEGORY_LABELS: Record<MaterialCategory, string> = {
  syllabus: 'Syllabus',
  notes: 'Textbook / Notes',
  past_paper: 'Past Exam Paper',
};

export const MaterialsTopicMapView: React.FC<MaterialsTopicMapViewProps> = ({
  token,
  materials,
  topics,
  chunkStats,
  onSnapshotUpdated,
  onStartQuiz,
}) => {
  const [title, setTitle] = useState('');
  const [category, setCategory] = useState<MaterialCategory>('notes');
  const [inputMode, setInputMode] = useState<'file' | 'text'>('file');
  const [textContent, setTextContent] = useState('');
  const [selectedFileName, setSelectedFileName] = useState('');
  const [pendingPdfBase64, setPendingPdfBase64] = useState<string | null>(null);
  const [uploading, setUploading] = useState(false);
  const [buildingMap, setBuildingMap] = useState(false);
  const [loadingSample, setLoadingSample] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [statusMsg, setStatusMsg] = useState<string | null>(null);
  const [expandedTopicId, setExpandedTopicId] = useState<string | null>(topics[0]?.id ?? null);
  const fileInputRef = useRef<HTMLInputElement | null>(null);

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    setError(null);
    setSelectedFileName(file.name);
    if (!title.trim()) {
      setTitle(file.name.replace(/\.(pdf|txt|md)$/i, ''));
    }

    const isPdf = file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf');
    const reader = new FileReader();
    if (isPdf) {
      reader.onload = () => {
        setPendingPdfBase64(String(reader.result ?? ''));
        setTextContent('');
      };
      reader.readAsDataURL(file);
    } else {
      reader.onload = () => {
        setTextContent(String(reader.result ?? ''));
        setPendingPdfBase64(null);
      };
      reader.readAsText(file);
    }
  };

  const handleUploadSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    setStatusMsg(null);
    if (!title.trim()) {
      setError('Please enter a document title.');
      return;
    }

    setUploading(true);
    try {
      const snapshot = await api.uploadMaterial(token, {
        title: title.trim(),
        category,
        sourceType: pendingPdfBase64 ? 'pdf' : 'text',
        pdfBase64: pendingPdfBase64 ?? undefined,
        textContent: pendingPdfBase64 ? undefined : textContent,
      });
      onSnapshotUpdated(snapshot);
      setTitle('');
      setTextContent('');
      setSelectedFileName('');
      setPendingPdfBase64(null);
      if (fileInputRef.current) fileInputRef.current.value = '';
      setStatusMsg('Uploaded, chunked, and indexed with Gemini embeddings.');
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Upload failed.');
    } finally {
      setUploading(false);
    }
  };

  const handleDelete = async (id: string) => {
    setError(null);
    try {
      const snapshot = await api.deleteMaterial(token, id);
      onSnapshotUpdated(snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Could not delete material.');
    }
  };

  const handleBuildTopicMap = async () => {
    setError(null);
    setStatusMsg(null);
    setBuildingMap(true);
    try {
      const res = await api.buildTopicMap(token);
      onSnapshotUpdated(res.snapshot);
      setExpandedTopicId(res.topics[0]?.id ?? null);
      setStatusMsg(`Topic Map rebuilt: ${res.topics.length} syllabus units mapped against past papers.`);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Could not build topic map.');
    } finally {
      setBuildingMap(false);
    }
  };

  const handleLoadSample = async () => {
    setError(null);
    setLoadingSample(true);
    try {
      const snapshot = await api.loadSamplePack(token);
      onSnapshotUpdated(snapshot);
      setStatusMsg('Sample Biology 201 syllabus, notes, and 2025 past paper loaded.');
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to load sample pack.');
    } finally {
      setLoadingSample(false);
    }
  };

  return (
    <div className="space-y-6">
      {/* Header */}
      <div className="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <h1 className="font-display text-2xl font-bold text-slate-900">
            Materials & Syllabus Topic Map
          </h1>
          <p className="text-sm text-slate-600 mt-1">
            Upload your syllabus, notes, and past papers (PDF or text). Every chunk is indexed for citation-backed RAG retrieval.
          </p>
        </div>
        <div className="flex items-center gap-3 shrink-0">
          {materials.length === 0 && (
            <button
              type="button"
              onClick={handleLoadSample}
              disabled={loadingSample}
              className="px-4 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-200 hover:bg-slate-50 rounded-lg transition-colors whitespace-nowrap cursor-pointer"
            >
              {loadingSample ? 'Loading...' : 'Load Sample BIO 201 Pack'}
            </button>
          )}
          <button
            type="button"
            onClick={handleBuildTopicMap}
            disabled={buildingMap || materials.length === 0}
            className="px-4 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-2 whitespace-nowrap cursor-pointer disabled:opacity-50"
          >
            {buildingMap ? <Loader2 className="w-4 h-4 animate-spin" /> : <Network className="w-4 h-4" />}
            <span>{buildingMap ? 'Mapping Syllabus...' : 'Rebuild Topic Map'}</span>
          </button>
        </div>
      </div>

      {error && (
        <div className="p-3.5 rounded-lg border border-red-200 bg-red-50 text-xs text-red-800">
          {error}
        </div>
      )}
      {statusMsg && (
        <div className="p-3.5 rounded-lg border border-emerald-200 bg-emerald-50 text-xs text-emerald-800">
          {statusMsg}
        </div>
      )}

      <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        {/* Left Column: Upload & Document Inventory */}
        <section className="lg:col-span-5 space-y-6">
          <form
            onSubmit={handleUploadSubmit}
            className="bg-white border border-slate-200 rounded-xl p-6 space-y-4"
          >
            <div className="flex items-center justify-between">
              <h2 className="font-display text-base font-bold text-slate-900">
                Add Study Material
              </h2>
              <span className="text-xs font-mono text-slate-500 tabular-nums">
                {chunkStats.totalChunks} chunks indexed
              </span>
            </div>

            <div>
              <label className="block text-xs font-medium text-slate-700 mb-1.5">
                Material Type
              </label>
              <div className="grid grid-cols-3 gap-1 p-1 bg-slate-100 rounded-lg">
                {(['syllabus', 'notes', 'past_paper'] as const).map((cat) => (
                  <button
                    key={cat}
                    type="button"
                    onClick={() => setCategory(cat)}
                    className={`py-1.5 px-2 text-xs font-semibold rounded-md transition-colors whitespace-nowrap cursor-pointer ${
                      category === cat
                        ? 'bg-white text-slate-900 shadow-sm'
                        : 'text-slate-600 hover:text-slate-900'
                    }`}
                  >
                    {CATEGORY_LABELS[cat]}
                  </button>
                ))}
              </div>
            </div>

            <div>
              <label className="block text-xs font-medium text-slate-700 mb-1.5" htmlFor="mat-title">
                Document Title
              </label>
              <input
                id="mat-title"
                type="text"
                value={title}
                onChange={(e) => setTitle(e.target.value)}
                placeholder="e.g., Chapter 5 Thermodynamics Notes"
                className="w-full px-3 py-2 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
              />
            </div>

            <div className="flex items-center gap-3 text-xs">
              <button
                type="button"
                onClick={() => setInputMode('file')}
                className={`font-semibold pb-1 border-b-2 transition-colors cursor-pointer ${
                  inputMode === 'file'
                    ? 'text-blue-700 border-blue-600'
                    : 'text-slate-500 border-transparent hover:text-slate-800'
                }`}
              >
                Upload PDF / Text File
              </button>
              <button
                type="button"
                onClick={() => {
                  setInputMode('text');
                  setPendingPdfBase64(null);
                }}
                className={`font-semibold pb-1 border-b-2 transition-colors cursor-pointer ${
                  inputMode === 'text'
                    ? 'text-blue-700 border-blue-600'
                    : 'text-slate-500 border-transparent hover:text-slate-800'
                }`}
              >
                Paste Raw Text
              </button>
            </div>

            {inputMode === 'file' ? (
              <div
                onClick={() => fileInputRef.current?.click()}
                className="border border-dashed border-slate-300 hover:border-blue-500 bg-slate-50/70 rounded-lg p-5 text-center cursor-pointer transition-colors"
              >
                <Upload className="w-6 h-6 text-slate-400 mx-auto mb-2" />
                <p className="text-xs font-semibold text-slate-800">
                  {selectedFileName || 'Click to choose a .pdf, .txt, or .md file'}
                </p>
                <p className="text-[11px] text-slate-500 mt-1">
                  PDFs are parsed page-by-page so citations preserve exact page numbers.
                </p>
                <input
                  ref={fileInputRef}
                  type="file"
                  accept=".pdf,.txt,.md,application/pdf,text/plain"
                  onChange={handleFileChange}
                  className="hidden"
                />
              </div>
            ) : (
              <textarea
                rows={6}
                value={textContent}
                onChange={(e) => setTextContent(e.target.value)}
                placeholder="Paste syllabus units, textbook sections (include Chapter/Section headings for crisp citations), or past exam questions..."
                className="w-full px-3 py-2 text-xs font-mono border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
              />
            )}

            <button
              type="submit"
              disabled={uploading || (!pendingPdfBase64 && textContent.trim().length < 20)}
              className="w-full py-2.5 px-4 text-xs font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-lg transition-colors flex items-center justify-center gap-2 disabled:opacity-50 cursor-pointer"
            >
              {uploading ? <Loader2 className="w-4 h-4 animate-spin" /> : <Plus className="w-4 h-4" />}
              <span>{uploading ? 'Chunking & Embedding...' : 'Ingest & Index Material'}</span>
            </button>
          </form>

          {/* Uploaded Documents List */}
          <div className="bg-white border border-slate-200 rounded-xl p-6 space-y-4">
            <h2 className="font-display text-base font-bold text-slate-900">
              Uploaded Corpus ({materials.length})
            </h2>
            {materials.length === 0 ? (
              <p className="text-xs text-slate-500">
                No materials uploaded yet. Add a syllabus, notes, or past exam paper above.
              </p>
            ) : (
              <ul className="divide-y divide-slate-200">
                {materials.map((mat) => (
                  <li key={mat.id} className="py-3 first:pt-0 last:pb-0 flex items-start justify-between gap-3">
                    <div className="min-w-0">
                      <div className="flex items-center gap-2">
                        <FileText className="w-4 h-4 text-slate-400 shrink-0" />
                        <p className="text-sm font-semibold text-slate-900 truncate">{mat.title}</p>
                      </div>
                      <p className="text-xs text-slate-500 mt-1 font-mono tabular-nums">
                        {CATEGORY_LABELS[mat.category]} · {mat.sourceType.toUpperCase()} · {mat.chunkCount} chunks ·{' '}
                        {mat.charCount.toLocaleString()} chars
                      </p>
                    </div>
                    <button
                      type="button"
                      onClick={() => handleDelete(mat.id)}
                      aria-label={`Remove ${mat.title}`}
                      className="p-1.5 text-slate-400 hover:text-red-600 rounded-md hover:bg-red-50 transition-colors cursor-pointer shrink-0"
                    >
                      <Trash2 className="w-4 h-4" />
                    </button>
                  </li>
                ))}
              </ul>
            )}
          </div>
        </section>

        {/* Right Column: Topic Map & Past-Paper Mapping */}
        <section className="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 space-y-5">
          <div className="flex items-center justify-between gap-4 border-b border-slate-200 pb-4">
            <div>
              <h2 className="font-display text-lg font-bold text-slate-900">
                Syllabus Topic Map & Past-Paper Weighting
              </h2>
              <p className="text-xs text-slate-600 mt-0.5">
                Past-paper questions are embedded with Gemini and matched to syllabus units by vector similarity.
              </p>
            </div>
            <Layers className="w-5 h-5 text-slate-400 shrink-0" />
          </div>

          {topics.length === 0 ? (
            <div className="py-10 text-center space-y-3">
              <p className="text-sm font-medium text-slate-700">
                Topic map has not been built for your uploaded materials yet.
              </p>
              <p className="text-xs text-slate-500 max-w-md mx-auto">
                Click &ldquo;Rebuild Topic Map&rdquo; once you have uploaded at least a syllabus or study notes.
              </p>
            </div>
          ) : (
            <div className="space-y-3">
              {topics.map((topic) => {
                const isOpen = expandedTopicId === topic.id;
                return (
                  <div key={topic.id} className="border border-slate-200 rounded-lg overflow-hidden">
                    <button
                      type="button"
                      onClick={() => setExpandedTopicId(isOpen ? null : topic.id)}
                      className="w-full px-4 py-3.5 bg-slate-50/70 hover:bg-slate-100/70 flex items-center justify-between gap-4 text-left transition-colors cursor-pointer"
                    >
                      <div className="min-w-0">
                        <div className="text-xs font-mono text-slate-500 tabular-nums">
                          {topic.code} · {topic.pastPaperCount} past-paper{' '}
                          {topic.pastPaperCount === 1 ? 'question' : 'questions'} ·{' '}
                          {topic.masteryStatus.toUpperCase()}
                        </div>
                        <div className="font-display text-base font-bold text-slate-900 mt-0.5 truncate">
                          {topic.title}
                        </div>
                      </div>
                      {isOpen ? (
                        <ChevronUp className="w-4 h-4 text-slate-500 shrink-0" />
                      ) : (
                        <ChevronDown className="w-4 h-4 text-slate-500 shrink-0" />
                      )}
                    </button>

                    {isOpen && (
                      <div className="p-4 bg-white border-t border-slate-200 space-y-4">
                        <div>
                          <p className="text-xs font-semibold text-slate-700 mb-1.5">
                            Syllabus Subtopics
                          </p>
                          <ul className="list-disc list-inside text-xs text-slate-600 space-y-1">
                            {topic.subtopics.map((sub, i) => (
                              <li key={i}>{sub}</li>
                            ))}
                          </ul>
                        </div>

                        <div>
                          <p className="text-xs font-semibold text-slate-700 mb-2">
                            Mapped Past-Paper Questions ({topic.mappedQuestions.length})
                          </p>
                          {topic.mappedQuestions.length === 0 ? (
                            <p className="text-xs text-slate-500">
                              No past-paper questions mapped to this unit yet.
                            </p>
                          ) : (
                            <div className="space-y-2.5">
                              {topic.mappedQuestions.map((pq) => (
                                <div
                                  key={pq.id}
                                  className="p-3 rounded-lg bg-slate-50 border border-slate-200 text-xs space-y-1"
                                >
                                  <p className="text-slate-800 font-medium">{pq.questionText}</p>
                                  <p className="font-mono text-[11px] text-slate-500 tabular-nums">
                                    {pq.sourceCitation} · Cosine match {pq.similarityScore.toFixed(2)}
                                  </p>
                                </div>
                              ))}
                            </div>
                          )}
                        </div>

                        <div className="pt-2 flex justify-end">
                          <button
                            type="button"
                            onClick={() => onStartQuiz([topic.id], 'targeted_retest')}
                            className="px-3 py-1.5 text-xs font-semibold text-blue-700 bg-blue-50 hover:bg-blue-100 rounded-md transition-colors cursor-pointer"
                          >
                            Test this unit →
                          </button>
                        </div>
                      </div>
                    )}
                  </div>
                );
              })}
            </div>
          )}
        </section>
      </div>
    </div>
  );
};
````

## `src/components/DiagnosticQuizView.tsx`

````tsx
import React, { useEffect, useState } from 'react';
import {
  ArrowRight,
  BookOpen,
  CheckCircle2,
  ChevronDown,
  ChevronUp,
  FileSearch,
  Loader2,
  Play,
  XCircle,
} from 'lucide-react';
import { api } from '../lib/api';
import type {
  QuizAttempt,
  QuizQuestion,
  TopicNode,
  WorkspaceSnapshot,
} from '../types/gapfinder';

interface DiagnosticQuizViewProps {
  token: string;
  topics: TopicNode[];
  initialFocusTopicIds: string[];
  initialMode: 'full_diagnostic' | 'targeted_retest';
  autoStartSignal: number;
  onQuizEvaluated: (snapshot: WorkspaceSnapshot) => void;
  onViewGapReport: () => void;
  onViewPlan: () => void;
}

export const DiagnosticQuizView: React.FC<DiagnosticQuizViewProps> = ({
  token,
  topics,
  initialFocusTopicIds,
  initialMode,
  autoStartSignal,
  onQuizEvaluated,
  onViewGapReport,
  onViewPlan,
}) => {
  const [selectedTopicIds, setSelectedTopicIds] = useState<string[]>(
    initialFocusTopicIds.length > 0 ? initialFocusTopicIds : topics.map((t) => t.id),
  );
  const [mode, setMode] = useState<'full_diagnostic' | 'targeted_retest'>(initialMode);
  const [questionCount, setQuestionCount] = useState<number>(6);
  const [questions, setQuestions] = useState<QuizQuestion[]>([]);
  const [retrievalLog, setRetrievalLog] = useState<
    Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }>
  >([]);
  const [answers, setAnswers] = useState<Record<string, string>>({});
  const [expandedCitations, setExpandedCitations] = useState<Record<string, boolean>>({});
  const [evaluationResult, setEvaluationResult] = useState<QuizAttempt | null>(null);
  const [generating, setGenerating] = useState(false);
  const [submitting, setSubmitting] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (autoStartSignal > 0 && initialFocusTopicIds.length > 0) {
      setSelectedTopicIds(initialFocusTopicIds);
      setMode(initialMode);
      void startGeneration(initialFocusTopicIds, initialMode, questionCount);
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [autoStartSignal]);

  const toggleTopic = (id: string) => {
    setSelectedTopicIds((prev) =>
      prev.includes(id) ? prev.filter((item) => item !== id) : [...prev, id],
    );
  };

  const startGeneration = async (
    topicIdsToUse = selectedTopicIds,
    modeToUse = mode,
    countToUse = questionCount,
  ) => {
    if (topicIdsToUse.length === 0) {
      setError('Select at least one syllabus topic.');
      return;
    }
    setError(null);
    setEvaluationResult(null);
    setAnswers({});
    setExpandedCitations({});
    setGenerating(true);
    try {
      const res = await api.generateQuiz(token, topicIdsToUse, countToUse);
      setQuestions(res.questions);
      setRetrievalLog(res.retrievalLog);
      setMode(modeToUse);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to generate diagnostic quiz.');
    } finally {
      setGenerating(false);
    }
  };

  const handleSubmitQuiz = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    setSubmitting(true);
    try {
      const res = await api.submitQuiz(token, mode, questions, answers);
      setEvaluationResult(res.attempt);
      onQuizEvaluated(res.snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to evaluate answers.');
    } finally {
      setSubmitting(false);
    }
  };

  if (topics.length === 0) {
    return (
      <div className="bg-white border border-slate-200 rounded-xl p-10 text-center max-w-2xl mx-auto mt-8">
        <FileSearch className="w-10 h-10 text-blue-600 mx-auto mb-3" />
        <h2 className="font-display text-xl font-bold text-slate-900">Topic map required</h2>
        <p className="text-sm text-slate-600 mt-2">
          Upload your study materials and build your Topic Map before launching a grounded diagnostic quiz.
        </p>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <h1 className="font-display text-2xl font-bold text-slate-900">
            Grounded Diagnostic Quiz
          </h1>
          <p className="text-sm text-slate-600 mt-1">
            Every question is generated strictly from retrieved sections of your uploaded notes with verifiable source citations.
          </p>
        </div>
      </div>

      {error && (
        <div className="p-3.5 rounded-lg border border-red-200 bg-red-50 text-xs text-red-800">
          {error}
        </div>
      )}

      {/* Quiz Configurator */}
      {questions.length === 0 && !evaluationResult && (
        <section className="bg-white border border-slate-200 rounded-xl p-6 space-y-6">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-xs font-semibold text-slate-800 mb-2">
                Diagnostic Mode
              </label>
              <div className="flex items-center gap-1 p-1 bg-slate-100 rounded-lg">
                <button
                  type="button"
                  onClick={() => {
                    setMode('full_diagnostic');
                    setSelectedTopicIds(topics.map((t) => t.id));
                  }}
                  className={`flex-1 py-2 px-3 text-xs font-semibold rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                    mode === 'full_diagnostic'
                      ? 'bg-white text-slate-900 shadow-sm'
                      : 'text-slate-600 hover:text-slate-900'
                  }`}
                >
                  Full Syllabus Diagnostic
                </button>
                <button
                  type="button"
                  onClick={() => {
                    setMode('targeted_retest');
                    const weakIds = topics
                      .filter((t) => t.masteryStatus === 'weak' || t.masteryStatus === 'medium')
                      .map((t) => t.id);
                    if (weakIds.length > 0) setSelectedTopicIds(weakIds);
                  }}
                  className={`flex-1 py-2 px-3 text-xs font-semibold rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                    mode === 'targeted_retest'
                      ? 'bg-white text-slate-900 shadow-sm'
                      : 'text-slate-600 hover:text-slate-900'
                  }`}
                >
                  Targeted Weak-Area Re-test
                </button>
              </div>
            </div>

            <div>
              <label className="block text-xs font-semibold text-slate-800 mb-2">
                Question Count
              </label>
              <div className="flex items-center gap-1 p-1 bg-slate-100 rounded-lg">
                {[4, 6, 8].map((n) => (
                  <button
                    key={n}
                    type="button"
                    onClick={() => setQuestionCount(n)}
                    className={`flex-1 py-2 px-3 text-xs font-semibold rounded-md transition-colors cursor-pointer tabular-nums ${
                      questionCount === n
                        ? 'bg-white text-slate-900 shadow-sm'
                        : 'text-slate-600 hover:text-slate-900'
                    }`}
                  >
                    {n} Questions
                  </button>
                ))}
              </div>
            </div>
          </div>

          <div>
            <div className="flex items-center justify-between mb-2">
              <label className="text-xs font-semibold text-slate-800">
                Topics Included ({selectedTopicIds.length} of {topics.length})
              </label>
              <button
                type="button"
                onClick={() =>
                  setSelectedTopicIds(
                    selectedTopicIds.length === topics.length ? [] : topics.map((t) => t.id),
                  )
                }
                className="text-xs font-semibold text-blue-700 hover:underline cursor-pointer"
              >
                {selectedTopicIds.length === topics.length ? 'Clear all' : 'Select all'}
              </button>
            </div>
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              {topics.map((topic) => {
                const checked = selectedTopicIds.includes(topic.id);
                return (
                  <label
                    key={topic.id}
                    className={`flex items-start gap-3 p-3.5 rounded-lg border transition-colors cursor-pointer ${
                      checked ? 'border-blue-600 bg-blue-50/40' : 'border-slate-200 bg-white hover:bg-slate-50'
                    }`}
                  >
                    <input
                      type="checkbox"
                      checked={checked}
                      onChange={() => toggleTopic(topic.id)}
                      className="mt-0.5 rounded border-slate-300 text-blue-600 focus:ring-blue-600"
                    />
                    <div className="min-w-0">
                      <div className="text-xs font-mono text-slate-500 tabular-nums">
                        {topic.code} · {topic.masteryStatus.toUpperCase()}
                        {topic.accuracyPct !== null ? ` (${topic.accuracyPct}%)` : ''}
                      </div>
                      <div className="text-sm font-semibold text-slate-900 mt-0.5">{topic.title}</div>
                    </div>
                  </label>
                );
              })}
            </div>
          </div>

          <div className="pt-2 flex justify-end">
            <button
              type="button"
              disabled={generating || selectedTopicIds.length === 0}
              onClick={() => startGeneration(selectedTopicIds, mode, questionCount)}
              className="px-5 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-2 disabled:opacity-50 cursor-pointer"
            >
              {generating ? <Loader2 className="w-4 h-4 animate-spin" /> : <Play className="w-4 h-4" />}
              <span>
                {generating
                  ? 'Retrieving Chunks & Generating Questions...'
                  : 'Generate Grounded Quiz'}
              </span>
            </button>
          </div>
        </section>
      )}

      {/* Active Quiz Questions */}
      {questions.length > 0 && !evaluationResult && (
        <form onSubmit={handleSubmitQuiz} className="space-y-5">
          {/* RAG Retrieval Trace Banner */}
          {retrievalLog.length > 0 && (
            <div className="bg-white border border-slate-200 rounded-xl p-4 text-xs text-slate-600 flex flex-wrap items-center justify-between gap-3">
              <div>
                <span className="font-semibold text-slate-900">Retrieval Grounding Active: </span>
                {retrievalLog
                  .map(
                    (r) =>
                      `${r.topicTitle} (${r.chunksUsed} excerpts, top sim ${r.topSimilarity.toFixed(2)})`,
                  )
                  .join(' · ')}
              </div>
              <button
                type="button"
                onClick={() => {
                  setQuestions([]);
                  setRetrievalLog([]);
                }}
                className="text-xs font-semibold text-slate-600 hover:text-slate-900 underline cursor-pointer"
              >
                Reconfigure
              </button>
            </div>
          )}

          {questions.map((q, index) => {
            const isCitationOpen = Boolean(expandedCitations[q.id]);
            return (
              <article key={q.id} className="bg-white border border-slate-200 rounded-xl p-6 space-y-4">
                <div className="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
                  <span className="font-mono tabular-nums">
                    Question {index + 1} of {questions.length} · {q.topicTitle} ·{' '}
                    {q.difficulty.replace('_', ' ')}
                  </span>
                  <button
                    type="button"
                    onClick={() =>
                      setExpandedCitations((prev) => ({ ...prev, [q.id]: !prev[q.id] }))
                    }
                    className="inline-flex items-center gap-1 text-xs font-semibold text-blue-700 hover:underline cursor-pointer"
                  >
                    <BookOpen className="w-3.5 h-3.5" />
                    <span>{isCitationOpen ? 'Hide Source Citation' : `Citation: ${q.citation}`}</span>
                    {isCitationOpen ? (
                      <ChevronUp className="w-3.5 h-3.5" />
                    ) : (
                      <ChevronDown className="w-3.5 h-3.5" />
                    )}
                  </button>
                </div>

                {isCitationOpen && (
                  <div className="p-3.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-700 space-y-1">
                    <div className="font-mono text-[11px] font-semibold text-slate-900">
                      Source: {q.citation}
                    </div>
                    <p className="leading-relaxed">&ldquo;{q.sourceExcerpt}&rdquo;</p>
                  </div>
                )}

                <h3 className="font-display text-base font-bold text-slate-900 leading-snug">
                  {q.prompt}
                </h3>

                {q.type === 'mcq' ? (
                  <div className="space-y-2">
                    {q.options.map((opt, optIdx) => {
                      const selected = answers[q.id] === opt;
                      return (
                        <label
                          key={optIdx}
                          className={`flex items-start gap-3 p-3 rounded-lg border text-sm transition-colors cursor-pointer ${
                            selected
                              ? 'border-blue-600 bg-blue-50/50 text-slate-900 font-medium'
                              : 'border-slate-200 bg-white hover:bg-slate-50 text-slate-700'
                          }`}
                        >
                          <input
                            type="radio"
                            name={`q-${q.id}`}
                            value={opt}
                            checked={selected}
                            onChange={() => setAnswers((prev) => ({ ...prev, [q.id]: opt }))}
                            className="mt-0.5 text-blue-600 focus:ring-blue-600"
                          />
                          <span>{opt}</span>
                        </label>
                      );
                    })}
                  </div>
                ) : (
                  <div>
                    <textarea
                      rows={3}
                      value={answers[q.id] ?? ''}
                      onChange={(e) => setAnswers((prev) => ({ ...prev, [q.id]: e.target.value }))}
                      placeholder="Write a concise conceptual answer grounded in the mechanism from your notes..."
                      className="w-full px-3.5 py-2.5 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
                    />
                  </div>
                )}
              </article>
            );
          })}

          <div className="flex items-center justify-end gap-3 pt-2">
            <button
              type="submit"
              disabled={submitting}
              className="px-6 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-2 disabled:opacity-50 cursor-pointer"
            >
              {submitting ? <Loader2 className="w-4 h-4 animate-spin" /> : <CheckCircle2 className="w-4 h-4" />}
              <span>
                {submitting
                  ? 'Evaluating Answers & Updating Gap Report...'
                  : 'Submit & Diagnose Gaps'}
              </span>
            </button>
          </div>
        </form>
      )}

      {/* Post-Submission Evaluation & Updated Diagnosis */}
      {evaluationResult && (
        <section className="space-y-6">
          <div className="bg-white border border-slate-200 rounded-xl p-6 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-6">
            <div>
              <div className="text-xs font-mono text-slate-500 tabular-nums">
                Diagnostic Evaluation Complete · {evaluationResult.correctCount} of{' '}
                {evaluationResult.totalQuestions} correct
              </div>
              <h2 className="font-display text-2xl font-bold text-slate-900 mt-1 tabular-nums">
                Attempt Score: {evaluationResult.overallScorePct}%
              </h2>
              <p className="text-sm text-slate-600 mt-1">
                Your Gap Report and Personalized Revision Plan have automatically updated based on these results.
              </p>
            </div>
            <div className="flex flex-wrap items-center gap-3 shrink-0">
              <button
                type="button"
                onClick={onViewGapReport}
                className="px-4 py-2 text-xs font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-1.5 cursor-pointer"
              >
                <span>View Updated Gap Report</span>
                <ArrowRight className="w-3.5 h-3.5" />
              </button>
              <button
                type="button"
                onClick={onViewPlan}
                className="px-4 py-2 text-xs font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors cursor-pointer"
              >
                View Rebalanced Plan
              </button>
              <button
                type="button"
                onClick={() => {
                  setQuestions([]);
                  setEvaluationResult(null);
                }}
                className="px-4 py-2 text-xs font-semibold text-slate-600 hover:text-slate-900 underline cursor-pointer"
              >
                New Quiz
              </button>
            </div>
          </div>

          <div className="space-y-4">
            {evaluationResult.items.map((item, idx) => (
              <article key={item.questionId} className="bg-white border border-slate-200 rounded-xl p-5 space-y-3">
                <div className="flex flex-wrap items-center justify-between gap-2">
                  <div className="flex items-center gap-2">
                    {item.isCorrect ? (
                      <span className="inline-flex items-center gap-1.5 px-2.5 py-0.5 text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 rounded-md">
                        <CheckCircle2 className="w-3.5 h-3.5" />
                        <span>CORRECT · {item.scorePct}%</span>
                      </span>
                    ) : (
                      <span className="inline-flex items-center gap-1.5 px-2.5 py-0.5 text-xs font-semibold bg-red-50 text-red-700 border border-red-200 rounded-md">
                        <XCircle className="w-3.5 h-3.5" />
                        <span>INCORRECT · {item.scorePct}%</span>
                      </span>
                    )}
                    <span className="text-xs font-mono text-slate-500">
                      Q{idx + 1} · {item.topicTitle}
                    </span>
                  </div>
                  <span className="text-xs font-mono text-slate-500">{item.citation}</span>
                </div>

                <p className="text-sm font-semibold text-slate-900">{item.prompt}</p>

                <div className="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs">
                  <div className="p-3 rounded-lg bg-slate-50 border border-slate-200">
                    <span className="font-semibold text-slate-700">Your Answer: </span>
                    <span className="text-slate-800">{item.userAnswer}</span>
                  </div>
                  <div className="p-3 rounded-lg bg-slate-50 border border-slate-200">
                    <span className="font-semibold text-slate-700">Grounded Answer: </span>
                    <span className="text-slate-800">{item.correctAnswer}</span>
                  </div>
                </div>

                <p className="text-sm text-slate-700 leading-relaxed">
                  <span className="font-semibold text-slate-900">Why: </span>
                  {item.explanation}
                </p>

                <div className="text-xs text-slate-500 pt-1 border-t border-slate-100">
                  <span className="font-semibold text-slate-700">Retrieved Excerpt: </span>
                  &ldquo;{item.sourceExcerpt}&rdquo;
                </div>
              </article>
            ))}
          </div>
        </section>
      )}
    </div>
  );
};
````

## `src/components/RevisionPlanView.tsx`

````tsx
import React, { useState } from 'react';
import {
  BookOpen,
  CalendarClock,
  CheckSquare,
  Loader2,
  Play,
  RefreshCw,
  Square,
} from 'lucide-react';
import { api } from '../lib/api';
import type { RevisionPlan, TopicNode, WorkspaceSnapshot } from '../types/gapfinder';

interface RevisionPlanViewProps {
  token: string;
  plan: RevisionPlan | null;
  topics: TopicNode[];
  onSnapshotUpdated: (snapshot: WorkspaceSnapshot) => void;
  onStartQuiz: (focusTopicIds: string[], mode: 'full_diagnostic' | 'targeted_retest') => void;
  onExplainTopic: (topicTitle: string) => void;
}

export const RevisionPlanView: React.FC<RevisionPlanViewProps> = ({
  token,
  plan,
  topics,
  onSnapshotUpdated,
  onStartQuiz,
  onExplainTopic,
}) => {
  const [daysAvailable, setDaysAvailable] = useState<number>(plan?.daysAvailable ?? 4);
  const [hoursPerDay, setHoursPerDay] = useState<number>(plan?.hoursPerDay ?? 2);
  const [generating, setGenerating] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleRebuildPlan = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    setGenerating(true);
    try {
      const res = await api.generatePlan(token, daysAvailable, hoursPerDay);
      onSnapshotUpdated(res.snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to build revision plan.');
    } finally {
      setGenerating(false);
    }
  };

  const handleToggleTask = async (taskId: string, completed: boolean) => {
    setError(null);
    try {
      const res = await api.toggleTask(token, taskId, completed);
      onSnapshotUpdated(res.snapshot);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to update task.');
    }
  };

  const completedCount = plan ? plan.tasks.filter((t) => t.completed).length : 0;

  // Group tasks by dayNumber
  const groupedDays = new Map<number, typeof plan extends null ? never : NonNullable<typeof plan>['tasks']>();
  if (plan) {
    for (const task of plan.tasks) {
      const list = groupedDays.get(task.dayNumber) ?? [];
      list.push(task);
      groupedDays.set(task.dayNumber, list);
    }
  }
  const sortedDayNumbers = Array.from(groupedDays.keys()).sort((a, b) => a - b);

  return (
    <div className="space-y-6">
      <div className="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <h1 className="font-display text-2xl font-bold text-slate-900">
            Adaptive Revision Plan
          </h1>
          <p className="text-sm text-slate-600 mt-1">
            Weakest and highest-exam-weight topics come first. Automatically rebalances whenever you complete a re-test.
          </p>
        </div>
      </div>

      {error && (
        <div className="p-3.5 rounded-lg border border-red-200 bg-red-50 text-xs text-red-800">
          {error}
        </div>
      )}

      {/* Time Budget Controls */}
      <form
        onSubmit={handleRebuildPlan}
        className="bg-white border border-slate-200 rounded-xl p-5 flex flex-col lg:flex-row lg:items-end justify-between gap-5"
      >
        <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 flex-1 max-w-xl">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1.5" htmlFor="days-input">
              Days Until Exam
            </label>
            <input
              id="days-input"
              type="number"
              min={1}
              max={30}
              value={daysAvailable}
              onChange={(e) => setDaysAvailable(Number(e.target.value))}
              className="w-full px-3 py-2 text-sm font-mono tabular-nums border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
            />
          </div>
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1.5" htmlFor="hours-input">
              Study Hours Per Day
            </label>
            <input
              id="hours-input"
              type="number"
              min={0.5}
              max={12}
              step={0.5}
              value={hoursPerDay}
              onChange={(e) => setHoursPerDay(Number(e.target.value))}
              className="w-full px-3 py-2 text-sm font-mono tabular-nums border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
            />
          </div>
        </div>

        <button
          type="submit"
          disabled={generating || topics.length === 0}
          className="px-5 py-2.5 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center justify-center gap-2 whitespace-nowrap cursor-pointer disabled:opacity-50"
        >
          {generating ? <Loader2 className="w-4 h-4 animate-spin" /> : <RefreshCw className="w-4 h-4" />}
          <span>{plan ? 'Recalculate Schedule' : 'Generate Revision Plan'}</span>
        </button>
      </form>

      {!plan ? (
        <div className="bg-white border border-slate-200 rounded-xl p-10 text-center">
          <CalendarClock className="w-10 h-10 text-slate-400 mx-auto mb-3" />
          <h2 className="font-display text-lg font-bold text-slate-900">No revision schedule yet</h2>
          <p className="text-sm text-slate-600 mt-1 max-w-md mx-auto">
            Set your available days and hours per day above, then click &ldquo;Generate Revision Plan&rdquo;.
          </p>
        </div>
      ) : (
        <div className="space-y-6">
          {/* Plan Summary */}
          <section className="bg-white border border-slate-200 rounded-xl p-5 space-y-2">
            <div className="flex flex-wrap items-center justify-between gap-2 text-xs font-mono text-slate-500 tabular-nums">
              <span>
                {plan.daysAvailable}-day window · {plan.hoursPerDay} hrs/day ({plan.daysAvailable * plan.hoursPerDay} hrs total)
              </span>
              <span>
                {completedCount} of {plan.tasks.length} study blocks completed
              </span>
            </div>
            <p className="text-sm text-slate-800 leading-relaxed">{plan.summary}</p>
          </section>

          {/* Day-by-Day Schedule */}
          <div className="space-y-5">
            {sortedDayNumbers.map((dayNum) => {
              const dayTasks = groupedDays.get(dayNum) ?? [];
              const totalMinutes = dayTasks.reduce((sum, t) => sum + t.durationMinutes, 0);
              return (
                <section key={dayNum} className="bg-white border border-slate-200 rounded-xl overflow-hidden">
                  <div className="px-5 py-3.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-4">
                    <h2 className="font-display text-base font-bold text-slate-900">
                      {dayTasks[0]?.dayLabel || `Day ${dayNum}`}
                    </h2>
                    <span className="text-xs font-mono text-slate-600 tabular-nums">
                      {totalMinutes} min allocated
                    </span>
                  </div>

                  <div className="divide-y divide-slate-200">
                    {dayTasks.map((task) => (
                      <div
                        key={task.id}
                        className={`p-5 flex flex-col lg:flex-row lg:items-start justify-between gap-4 transition-colors ${
                          task.completed ? 'bg-slate-50/60 opacity-75' : 'bg-white'
                        }`}
                      >
                        <div className="flex items-start gap-3.5 flex-1">
                          <button
                            type="button"
                            onClick={() => handleToggleTask(task.id, !task.completed)}
                            aria-label={task.completed ? 'Mark incomplete' : 'Mark complete'}
                            className="mt-0.5 text-blue-600 hover:text-blue-700 shrink-0 cursor-pointer"
                          >
                            {task.completed ? (
                              <CheckSquare className="w-5 h-5" />
                            ) : (
                              <Square className="w-5 h-5 text-slate-400" />
                            )}
                          </button>

                          <div className="space-y-1.5">
                            <div className="flex flex-wrap items-center gap-2 text-xs font-mono text-slate-500 tabular-nums">
                              <span>Priority #{task.priorityRank}</span>
                              <span aria-hidden="true">·</span>
                              <span
                                className={
                                  task.masteryStatus === 'weak'
                                    ? 'text-red-700 font-semibold'
                                    : task.masteryStatus === 'medium'
                                    ? 'text-amber-800 font-semibold'
                                    : 'text-emerald-700 font-semibold'
                                }
                              >
                                {task.masteryStatus.toUpperCase()}
                              </span>
                              <span aria-hidden="true">·</span>
                              <span>{task.durationMinutes} min</span>
                              <span aria-hidden="true">·</span>
                              <span>{task.sourceCitation}</span>
                            </div>

                            <h3
                              className={`font-display text-base font-bold ${
                                task.completed ? 'line-through text-slate-500' : 'text-slate-900'
                              }`}
                            >
                              {task.topicTitle}
                            </h3>
                            <p className="text-sm text-slate-700 leading-relaxed">{task.objective}</p>
                            <p className="text-xs text-slate-600">
                              <span className="font-semibold text-slate-800">Practice Drill: </span>
                              {task.practiceDrill}
                            </p>
                          </div>
                        </div>

                        <div className="flex items-center gap-2 shrink-0 pl-8 lg:pl-0">
                          <button
                            type="button"
                            onClick={() => onExplainTopic(task.topicTitle)}
                            className="px-3 py-1.5 text-xs font-semibold text-slate-700 bg-white border border-slate-200 hover:bg-slate-50 rounded-md transition-colors flex items-center gap-1.5 cursor-pointer whitespace-nowrap"
                          >
                            <BookOpen className="w-3.5 h-3.5" />
                            <span>Explain</span>
                          </button>
                          <button
                            type="button"
                            onClick={() => onStartQuiz([task.topicId], 'targeted_retest')}
                            className="px-3 py-1.5 text-xs font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-md transition-colors flex items-center gap-1.5 cursor-pointer whitespace-nowrap"
                          >
                            <Play className="w-3.5 h-3.5" />
                            <span>Re-test</span>
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                </section>
              );
            })}
          </div>
        </div>
      )}
    </div>
  );
};
````

## `src/components/ExplainTopicView.tsx`

````tsx
import React, { useEffect, useState } from 'react';
import { BookOpen, Loader2, Search, Send, ShieldCheck } from 'lucide-react';
import { api } from '../lib/api';
import type { ExplainResult, TopicNode } from '../types/gapfinder';

interface ExplainTopicViewProps {
  token: string;
  topics: TopicNode[];
  initialTopicTitle: string;
}

export const ExplainTopicView: React.FC<ExplainTopicViewProps> = ({
  token,
  topics,
  initialTopicTitle,
}) => {
  const [selectedTopic, setSelectedTopic] = useState<string>(
    initialTopicTitle || topics[0]?.title || 'Course Material',
  );
  const [question, setQuestion] = useState<string>(
    initialTopicTitle
      ? `Explain the core mechanism and common exam pitfalls in ${initialTopicTitle} using only my uploaded notes.`
      : 'Why does cyclic electron flow produce ATP without producing O2 or NADPH?',
  );
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState<ExplainResult | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (initialTopicTitle) {
      setSelectedTopic(initialTopicTitle);
      setQuestion(
        `Explain the key concepts and exam pitfalls in ${initialTopicTitle} strictly from my uploaded materials.`,
      );
    }
  }, [initialTopicTitle]);

  const handleAsk = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!question.trim()) return;
    setError(null);
    setLoading(true);
    try {
      const res = await api.explainTopic(token, selectedTopic, question);
      setResult(res);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to explain topic.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="space-y-6">
      <div>
        <h1 className="font-display text-2xl font-bold text-slate-900">
          Explain This Topic (Material-Only RAG)
        </h1>
        <p className="text-sm text-slate-600 mt-1">
          Retrieves the highest-similarity sections from your uploaded notes first, then constrains Gemini to answer strictly from those excerpts.
        </p>
      </div>

      {error && (
        <div className="p-3.5 rounded-lg border border-red-200 bg-red-50 text-xs text-red-800">
          {error}
        </div>
      )}

      {/* Query Form */}
      <form
        onSubmit={handleAsk}
        className="bg-white border border-slate-200 rounded-xl p-5 space-y-4"
      >
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label className="block text-xs font-semibold text-slate-700 mb-1.5" htmlFor="explain-topic-select">
              Target Topic
            </label>
            <select
              id="explain-topic-select"
              value={selectedTopic}
              onChange={(e) => setSelectedTopic(e.target.value)}
              className="w-full px-3 py-2 text-sm border border-slate-200 rounded-lg bg-white focus:outline-none focus:ring-2 focus:ring-blue-600"
            >
              {topics.map((t) => (
                <option key={t.id} value={t.title}>
                  {t.code}: {t.title}
                </option>
              ))}
              <option value="All Uploaded Materials">All Uploaded Materials</option>
            </select>
          </div>

          <div className="md:col-span-2">
            <label className="block text-xs font-semibold text-slate-700 mb-1.5" htmlFor="explain-question">
              Concept or Question to Explain
            </label>
            <div className="flex gap-2">
              <input
                id="explain-question"
                type="text"
                value={question}
                onChange={(e) => setQuestion(e.target.value)}
                placeholder="Ask about a mechanism, formula, or past-paper question..."
                className="flex-1 px-3.5 py-2 text-sm border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-600"
              />
              <button
                type="submit"
                disabled={loading || !question.trim()}
                className="px-4 py-2 text-sm font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-2 whitespace-nowrap cursor-pointer disabled:opacity-50"
              >
                {loading ? <Loader2 className="w-4 h-4 animate-spin" /> : <Send className="w-4 h-4" />}
                <span>Explain</span>
              </button>
            </div>
          </div>
        </div>

        <div className="flex flex-wrap items-center gap-2 text-xs text-slate-500">
          <span>Try asking:</span>
          {[
            'How does cyclic electron flow differ from non-cyclic flow?',
            'Why does cyanide halt the citric acid cycle?',
            'What is the capital of France? (Test out-of-scope refusal)',
          ].map((preset) => (
            <button
              key={preset}
              type="button"
              onClick={() => setQuestion(preset)}
              className="px-2.5 py-1 rounded-md bg-slate-100 hover:bg-slate-200 text-slate-700 transition-colors cursor-pointer"
            >
              {preset}
            </button>
          ))}
        </div>
      </form>

      {/* Two-Stage Separation Output: Step 1 Retrieval vs Step 2 Generation */}
      {result && (
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          {/* Step 2: Grounded Explanation */}
          <section className="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 space-y-4">
            <div className="flex items-center justify-between gap-3 border-b border-slate-200 pb-3">
              <div className="flex items-center gap-2">
                <ShieldCheck
                  className={`w-5 h-5 ${result.grounded ? 'text-emerald-600' : 'text-amber-600'}`}
                />
                <h2 className="font-display text-lg font-bold text-slate-900">
                  Step 2: Grounded Explanation
                </h2>
              </div>
              <span className="text-xs font-mono text-slate-500">
                {result.pipelineTrace.generationModel}
              </span>
            </div>

            <div className="text-xs font-medium text-slate-500">
              {result.grounded
                ? 'Verified: Response constrained exclusively to retrieved excerpts below'
                : 'Low-coverage notice: Question partially or fully outside uploaded materials'}
            </div>

            <div className="text-sm text-slate-800 leading-relaxed whitespace-pre-line">
              {result.answer}
            </div>
          </section>

          {/* Step 1: Pure Vector Retrieval Evidence */}
          <section className="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-6 space-y-4">
            <div className="flex items-center justify-between gap-3 border-b border-slate-200 pb-3">
              <div className="flex items-center gap-2">
                <Search className="w-4 h-4 text-blue-600" />
                <h2 className="font-display text-base font-bold text-slate-900">
                  Step 1: Retrieved Excerpts
                </h2>
              </div>
              <span className="text-xs font-mono text-slate-500 tabular-nums">
                {result.pipelineTrace.chunksRetrieved}/{result.pipelineTrace.chunksScanned} chunks
              </span>
            </div>

            <div className="text-xs font-mono text-slate-500 tabular-nums">
              Embedding model: {result.pipelineTrace.embeddingModel} · Top cosine:{' '}
              {result.pipelineTrace.topSimilarity.toFixed(2)}
            </div>

            {result.citations.length === 0 ? (
              <p className="text-xs text-slate-500">No chunks matched above threshold.</p>
            ) : (
              <div className="space-y-3">
                {result.citations.map((cit, i) => (
                  <div
                    key={cit.chunkId}
                    className="p-3.5 rounded-lg bg-slate-50 border border-slate-200 space-y-1.5"
                  >
                    <div className="flex items-center justify-between gap-2 text-xs font-mono">
                      <span className="font-semibold text-slate-900 truncate">
                        [{i + 1}] {cit.materialTitle}
                      </span>
                      <span className="text-blue-700 shrink-0 tabular-nums">
                        sim {cit.similarity.toFixed(2)}
                      </span>
                    </div>
                    <div className="text-[11px] font-mono text-slate-500">{cit.sectionLabel}</div>
                    <p className="text-xs text-slate-700 leading-relaxed">{cit.excerpt}</p>
                  </div>
                ))}
              </div>
            )}
          </section>
        </div>
      )}

      {!result && (
        <div className="bg-white border border-slate-200 rounded-xl p-8 text-center text-slate-500 text-sm">
          <BookOpen className="w-8 h-8 text-slate-400 mx-auto mb-2" />
          Submit a question above to inspect the live two-step Retrieval and Grounded Generation pipeline.
        </div>
      )}
    </div>
  );
};
````

## `src/components/ProgressAndRagView.tsx`

````tsx
import React, { useState } from 'react';
import { ArrowRight, ChevronDown, ChevronUp, Cpu, Database, GitBranch, TrendingUp } from 'lucide-react';
import type { QuizAttempt, TopicNode } from '../types/gapfinder';

interface ProgressAndRagViewProps {
  attempts: QuizAttempt[];
  topics: TopicNode[];
  chunkStats: { totalChunks: number; embeddedChunks: number };
}

export const ProgressAndRagView: React.FC<ProgressAndRagViewProps> = ({
  attempts,
  topics,
  chunkStats,
}) => {
  const [expandedAttemptId, setExpandedAttemptId] = useState<string | null>(
    attempts[attempts.length - 1]?.id ?? null,
  );

  const firstScore = attempts[0]?.overallScorePct ?? 0;
  const latestScore = attempts[attempts.length - 1]?.overallScorePct ?? 0;
  const delta = attempts.length >= 2 ? latestScore - firstScore : 0;

  return (
    <div className="space-y-8">
      <div>
        <h1 className="font-display text-2xl font-bold text-slate-900">
          Progress Trajectory & RAG Architecture
        </h1>
        <p className="text-sm text-slate-600 mt-1">
          Track score improvement across diagnostic attempts and inspect how Retrieval and Generation remain strictly separated.
        </p>
      </div>

      {/* Progress Trajectory */}
      <section className="bg-white border border-slate-200 rounded-xl p-6 space-y-6">
        <div className="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 border-b border-slate-200 pb-4">
          <div className="flex items-center gap-2.5">
            <TrendingUp className="w-5 h-5 text-blue-600" />
            <div>
              <h2 className="font-display text-lg font-bold text-slate-900">
                Attempt-Over-Attempt Mastery
              </h2>
              <p className="text-xs text-slate-500 font-mono tabular-nums">
                {attempts.length} diagnostic {attempts.length === 1 ? 'attempt' : 'attempts'} recorded
                {attempts.length >= 2
                  ? ` · Net change: ${delta >= 0 ? '+' : ''}${delta}% (${firstScore}% → ${latestScore}%)`
                  : ''}
              </p>
            </div>
          </div>
        </div>

        {attempts.length === 0 ? (
          <p className="text-sm text-slate-500 py-6 text-center">
            No quiz attempts completed yet. Take your first diagnostic quiz to start tracking improvement.
          </p>
        ) : (
          <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            {/* Clean SVG Trajectory Chart */}
            <div className="lg:col-span-6 p-4 rounded-lg bg-slate-50 border border-slate-200">
              <div className="text-xs font-semibold text-slate-700 mb-3">
                Overall Diagnostic Score (%)
              </div>
              <svg viewBox="0 0 420 170" className="w-full h-44 overflow-visible">
                {[0, 25, 50, 75, 100].map((val) => {
                  const y = 140 - (val / 100) * 115;
                  return (
                    <g key={val}>
                      <line x1={38} y1={y} x2={400} y2={y} stroke="#E2E8F0" strokeWidth={1} />
                      <text
                        x={30}
                        y={y + 4}
                        textAnchor="end"
                        className="fill-slate-400 text-[10px] font-mono"
                      >
                        {val}%
                      </text>
                    </g>
                  );
                })}

                {attempts.length > 1 && (
                  <polyline
                    fill="none"
                    stroke="#2563EB"
                    strokeWidth={2.5}
                    points={attempts
                      .map((att, idx) => {
                        const x = 60 + (idx / Math.max(attempts.length - 1, 1)) * 320;
                        const y = 140 - (att.overallScorePct / 100) * 115;
                        return `${x},${y}`;
                      })
                      .join(' ')}
                  />
                )}

                {attempts.map((att, idx) => {
                  const x =
                    attempts.length === 1
                      ? 220
                      : 60 + (idx / Math.max(attempts.length - 1, 1)) * 320;
                  const y = 140 - (att.overallScorePct / 100) * 115;
                  return (
                    <g key={att.id}>
                      <circle cx={x} cy={y} r={5} fill="#2563EB" stroke="#FFFFFF" strokeWidth={2} />
                      <text
                        x={x}
                        y={y - 10}
                        textAnchor="middle"
                        className="fill-slate-900 text-[11px] font-mono font-semibold"
                      >
                        {att.overallScorePct}%
                      </text>
                      <text
                        x={x}
                        y={160}
                        textAnchor="middle"
                        className="fill-slate-500 text-[10px] font-mono"
                      >
                        Attempt {idx + 1}
                      </text>
                    </g>
                  );
                })}
              </svg>
            </div>

            {/* Topic Current Accuracy Bars */}
            <div className="lg:col-span-6 space-y-3">
              <div className="text-xs font-semibold text-slate-700">
                Current Accuracy by Syllabus Topic
              </div>
              {topics.map((t) => {
                const pct = t.accuracyPct ?? 0;
                const barColor =
                  t.masteryStatus === 'weak'
                    ? 'bg-red-600'
                    : t.masteryStatus === 'medium'
                    ? 'bg-amber-500'
                    : t.masteryStatus === 'strong'
                    ? 'bg-emerald-600'
                    : 'bg-slate-300';
                return (
                  <div key={t.id} className="space-y-1">
                    <div className="flex items-center justify-between text-xs">
                      <span className="font-medium text-slate-800 truncate pr-3">{t.title}</span>
                      <span className="font-mono text-slate-600 tabular-nums shrink-0">
                        {t.accuracyPct !== null ? `${t.accuracyPct}%` : 'Untested'}
                      </span>
                    </div>
                    <div className="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                      <div
                        className={`h-full ${barColor} rounded-full transition-all`}
                        style={{ width: `${t.accuracyPct !== null ? Math.max(pct, 4) : 0}%` }}
                      />
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* Chronological Attempt History */}
        {attempts.length > 0 && (
          <div className="space-y-2.5 pt-2">
            <div className="text-xs font-semibold text-slate-700">Attempt Log</div>
            {attempts.map((att, idx) => {
              const isOpen = expandedAttemptId === att.id;
              return (
                <div key={att.id} className="border border-slate-200 rounded-lg overflow-hidden">
                  <button
                    type="button"
                    onClick={() => setExpandedAttemptId(isOpen ? null : att.id)}
                    className="w-full px-4 py-3 bg-slate-50 hover:bg-slate-100 flex items-center justify-between gap-4 text-left cursor-pointer"
                  >
                    <div className="flex flex-wrap items-center gap-3 text-xs font-mono tabular-nums">
                      <span className="font-semibold text-slate-900">Attempt {idx + 1}</span>
                      <span className="text-slate-500">
                        {att.mode === 'targeted_retest' ? 'Targeted Re-test' : 'Full Diagnostic'}
                      </span>
                      <span className="text-blue-700 font-semibold">
                        {att.overallScorePct}% ({att.correctCount}/{att.totalQuestions})
                      </span>
                      <span className="text-slate-500">
                        {new Date(att.createdAt).toLocaleDateString()}
                      </span>
                    </div>
                    {isOpen ? (
                      <ChevronUp className="w-4 h-4 text-slate-500" />
                    ) : (
                      <ChevronDown className="w-4 h-4 text-slate-500" />
                    )}
                  </button>
                  {isOpen && (
                    <div className="p-4 bg-white border-t border-slate-200 divide-y divide-slate-100">
                      {att.items.map((item) => (
                        <div key={item.questionId} className="py-2.5 first:pt-0 last:pb-0 text-xs space-y-1">
                          <div className="flex items-center justify-between gap-2">
                            <span className="font-semibold text-slate-800">{item.topicTitle}</span>
                            <span
                              className={`font-mono font-semibold ${
                                item.isCorrect ? 'text-emerald-700' : 'text-red-700'
                              }`}
                            >
                              {item.isCorrect ? 'CORRECT' : 'MISSED'} · {item.citation}
                            </span>
                          </div>
                          <p className="text-slate-600">{item.prompt}</p>
                        </div>
                      ))}
                    </div>
                  )}
                </div>
              );
            })}
          </div>
        )}
      </section>

      {/* Mandatory RAG Transparency Section */}
      <section className="bg-white border border-slate-200 rounded-xl p-6 space-y-5">
        <div className="border-b border-slate-200 pb-4">
          <h2 className="font-display text-lg font-bold text-slate-900">
            How Retrieval and Generation Are Kept Separate (RAG Architecture)
          </h2>
          <p className="text-xs text-slate-600 mt-1">
            GapFinder never generates quiz questions or explanations from ungrounded model memory. Every call passes through an isolated two-stage server pipeline.
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-5">
          <div className="p-5 rounded-xl border border-slate-200 bg-slate-50/70 space-y-2.5">
            <div className="flex items-center gap-2 text-blue-700">
              <Database className="w-4 h-4" />
              <span className="text-xs font-mono font-semibold">STAGE 1 · INDEXING</span>
            </div>
            <h3 className="font-display text-base font-bold text-slate-900">
              Semantic Chunking & Vector Store
            </h3>
            <p className="text-xs text-slate-600 leading-relaxed">
              Uploaded PDFs and notes are split along chapter, section, and page boundaries ({chunkStats.totalChunks} chunks indexed in SQLite). Each chunk is embedded using <span className="font-mono text-slate-800">gemini-embedding-2</span>.
            </p>
          </div>

          <div className="p-5 rounded-xl border border-slate-200 bg-slate-50/70 space-y-2.5">
            <div className="flex items-center gap-2 text-blue-700">
              <GitBranch className="w-4 h-4" />
              <span className="text-xs font-mono font-semibold">STAGE 2 · RETRIEVAL ONLY</span>
            </div>
            <h3 className="font-display text-base font-bold text-slate-900">
              Deterministic Cosine Lookup
            </h3>
            <p className="text-xs text-slate-600 leading-relaxed">
              Before any quiz question, past-paper link, or tutor answer is created, the server embeds the query and ranks chunks solely by vector cosine similarity—returning exact <span className="font-mono text-slate-800">chunkId</span> and section citations without calling the generative LLM.
            </p>
          </div>

          <div className="p-5 rounded-xl border border-slate-200 bg-slate-50/70 space-y-2.5">
            <div className="flex items-center gap-2 text-blue-700">
              <Cpu className="w-4 h-4" />
              <span className="text-xs font-mono font-semibold">STAGE 3 · GROUNDED GENERATION</span>
            </div>
            <h3 className="font-display text-base font-bold text-slate-900">
              Excerpt-Constrained Synthesis
            </h3>
            <p className="text-xs text-slate-600 leading-relaxed">
              Only the top-K retrieved excerpts are passed to <span className="font-mono text-slate-800">gemini-4-hydrogen</span> with strict schema &amp; citation instructions. If retrieved similarity is insufficient, the assistant explicitly states your notes do not cover the topic.
            </p>
          </div>
        </div>

        <div className="p-4 rounded-lg border border-slate-200 bg-slate-50 text-xs text-slate-700 flex flex-wrap items-center gap-2">
          <span className="font-semibold text-slate-900">Core Loop:</span>
          <span>Upload Material</span>
          <ArrowRight className="w-3.5 h-3.5 text-slate-400" />
          <span>Build Topic Map</span>
          <ArrowRight className="w-3.5 h-3.5 text-slate-400" />
          <span>Cited Quiz</span>
          <ArrowRight className="w-3.5 h-3.5 text-slate-400" />
          <span>Gap Diagnosis</span>
          <ArrowRight className="w-3.5 h-3.5 text-slate-400" />
          <span>Timed Plan</span>
          <ArrowRight className="w-3.5 h-3.5 text-slate-400" />
          <span>Re-test &amp; Rebalance</span>
        </div>
      </section>
    </div>
  );
};
````
