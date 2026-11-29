# GapFinder AI — Part 1: Config, Express Server, Auth & Database

Files included: `package.json`, `metadata.json`, `index.html`, `README.md`, `server.ts`, `server/auth.ts`, `server/db.ts`.

---

## `package.json`

```json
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
    "@google/genai": "^1.30.0",
    "@tailwindcss/vite": "^4.3.3",
    "@vitejs/plugin-react": "^6.1.1",
    "better-sqlite3": "^11.9.1",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "unpdf": "^0.12.1",
    "vite": "^8.3.0"
  },
  "devDependencies": {
    "@types/better-sqlite3": "^7.6.13",
    "@types/express": "^4.17.21",
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2"
  }
}
```

## `metadata.json`

```json
{
  "name": "GapFinder AI",
  "description": "Diagnostic RAG study platform that maps your syllabus and past papers, quizzes you with source citations, diagnoses weak topics, and builds an adaptive revision plan.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}
```

## `index.html`

```html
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
```

## `server/auth.ts`

```ts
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
```

## `server/db.ts`

```ts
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
    if (/^(Section\s+[\d.]+|Question\s+\d+|Topic\s+\d+|#{1,3}\s+)/i.test(trimmed)) {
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
    insertMaterial.run(matId, userId, mat.title, mat.category, mat.sourceType, mat.rawText, mat.rawText.length, parsedChunks.length, now);
    for (const chunk of parsedChunks) {
      insertChunk.run(crypto.randomUUID(), matId, userId, mat.title, mat.category, chunk.sectionLabel, chunk.content, '[]', now);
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
  const existing = db.prepare('SELECT id FROM users WHERE email = ?').get(DEMO_STUDENT.email) as { id: string } | undefined;
  if (!existing) {
    const tx = db.transaction(() => {
      db.prepare(`INSERT INTO users (id, name, email, password_hash, role, created_at) VALUES (?, ?, ?, ?, ?, ?)`).run(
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
  const row = db.prepare('SELECT id, name, email, role, created_at FROM users WHERE id = ?').get(userId) as
    | { id: string; name: string; email: string; role: 'student' | 'teacher'; created_at: string }
    | undefined;
  if (!row) return null;
  return { id: row.id, name: row.name, email: row.email, role: row.role, createdAt: row.created_at };
}

export function getMaterialsForUser(userId: string): StudyMaterial[] {
  const rows = db
    .prepare('SELECT id, user_id, title, category, source_type, char_count, chunk_count, created_at FROM materials WHERE user_id = ? ORDER BY created_at DESC')
    .all(userId) as Array<{ id: string; user_id: string; title: string; category: MaterialCategory; source_type: 'pdf' | 'text'; char_count: number; chunk_count: number; created_at: string }>;
  return rows.map((r) => ({ id: r.id, userId: r.user_id, title: r.title, category: r.category, sourceType: r.source_type, charCount: r.char_count, chunkCount: r.chunk_count, createdAt: r.created_at }));
}

export function getChunksForUser(userId: string): Array<MaterialChunk & { embedding: number[] }> {
  const rows = db
    .prepare('SELECT id, material_id, user_id, material_title, category, section_label, content, embedding_json, created_at FROM chunks WHERE user_id = ?')
    .all(userId) as Array<{ id: string; material_id: string; user_id: string; material_title: string; category: MaterialCategory; section_label: string; content: string; embedding_json: string; created_at: string }>;

  return rows.map((r) => {
    let embedding: number[] = [];
    try { embedding = JSON.parse(r.embedding_json) as number[]; } catch { embedding = []; }
    return { id: r.id, materialId: r.material_id, userId: r.user_id, materialTitle: r.material_title, category: r.category, sectionLabel: r.section_label, content: r.content, hasEmbedding: embedding.length > 0, embedding, createdAt: r.created_at };
  });
}

export function getTopicsForUser(userId: string): TopicNode[] {
  const rows = db
    .prepare('SELECT id, user_id, code, title, subtopics_json, past_paper_count, mapped_questions_json, mastery_status, accuracy_pct, diagnostic_reason, last_tested_at FROM topics WHERE user_id = ? ORDER BY code ASC')
    .all(userId) as Array<{ id: string; user_id: string; code: string; title: string; subtopics_json: string; past_paper_count: number; mapped_questions_json: string; mastery_status: TopicNode['masteryStatus']; accuracy_pct: number | null; diagnostic_reason: string; last_tested_at: string | null }>;

  return rows.map((r) => ({ id: r.id, userId: r.user_id, code: r.code, title: r.title, subtopics: JSON.parse(r.subtopics_json || '[]'), pastPaperCount: r.past_paper_count, mappedQuestions: JSON.parse(r.mapped_questions_json || '[]'), masteryStatus: r.mastery_status, accuracyPct: r.accuracy_pct, diagnosticReason: r.diagnostic_reason, lastTestedAt: r.last_tested_at }));
}

export function getAttemptsForUser(userId: string): QuizAttempt[] {
  const rows = db
    .prepare('SELECT id, user_id, mode, focus_topic_ids_json, overall_score_pct, total_questions, correct_count, items_json, created_at FROM quiz_attempts WHERE user_id = ? ORDER BY created_at ASC')
    .all(userId) as Array<{ id: string; user_id: string; mode: QuizAttempt['mode']; focus_topic_ids_json: string; overall_score_pct: number; total_questions: number; correct_count: number; items_json: string; created_at: string }>;

  return rows.map((r) => ({ id: r.id, userId: r.user_id, mode: r.mode, focusTopicIds: JSON.parse(r.focus_topic_ids_json || '[]'), overallScorePct: r.overall_score_pct, totalQuestions: r.total_questions, correctCount: r.correct_count, items: JSON.parse(r.items_json || '[]'), createdAt: r.created_at }));
}

export function getRevisionPlanForUser(userId: string): RevisionPlan | null {
  const row = db
    .prepare('SELECT id, user_id, days_available, hours_per_day, generated_from_attempt_id, summary, tasks_json, updated_at FROM revision_plans WHERE user_id = ?')
    .get(userId) as { id: string; user_id: string; days_available: number; hours_per_day: number; generated_from_attempt_id: string | null; summary: string; tasks_json: string; updated_at: string } | undefined;

  if (!row) return null;
  return { id: row.id, userId: row.user_id, daysAvailable: row.days_available, hoursPerDay: row.hours_per_day, generatedFromAttemptId: row.generated_from_attempt_id, summary: row.summary, tasks: JSON.parse(row.tasks_json || '[]'), updatedAt: row.updated_at };
}
```

## `server.ts`

```ts
import crypto from 'node:crypto';
import path from 'node:path';
import dotenv from 'dotenv';
import express from 'express';
import { createServer as createViteServer } from 'vite';
import { createSessionToken, hashPassword, requireAuth, verifyPassword, type AuthenticatedRequest } from './server/auth.ts';
import { chunkTextIntoSections, db, ensureDemoSeeded, getAttemptsForUser, getChunksForUser, getMaterialsForUser, getRevisionPlanForUser, getTopicsForUser, getUserById, seedSamplePackForUser } from './server/db.ts';
import { buildTopicMapFromUserMaterials, embedTexts, evaluateAndDiagnoseQuiz, explainTopicFromMaterialsOnly, extractTextFromPdfBuffer, generateAdaptiveRevisionPlan, generateDiagnosticQuiz } from './server/rag.ts';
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
  return { user, materials, topics, attempts, revisionPlan, chunkStats: { totalChunks: chunks.length, embeddedChunks: chunks.filter((c) => c.hasEmbedding).length } };
}

app.get('/api/health', (_req, res) => { res.json({ ok: true }); });

app.post('/api/auth/login', (req, res) => {
  try {
    const { email, password } = req.body as { email?: string; password?: string };
    if (!email || !password) { res.status(400).json({ error: 'Email and password are required.' }); return; }
    const row = db.prepare('SELECT id, name, email, password_hash, role, created_at FROM users WHERE email = ?').get(email.trim().toLowerCase()) as { id: string; name: string; email: string; password_hash: string; role: 'student' | 'teacher'; created_at: string } | undefined;
    if (!row || !verifyPassword(password, row.password_hash)) { res.status(401).json({ error: 'Invalid email or password.' }); return; }
    const user = { id: row.id, name: row.name, email: row.email, role: row.role, createdAt: row.created_at };
    res.json({ token: createSessionToken(user), snapshot: buildSnapshot(user.id) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Login failed.' }); }
});

app.post('/api/auth/register', (req, res) => {
  try {
    const { name, email, password, loadSamplePack } = req.body as { name?: string; email?: string; password?: string; loadSamplePack?: boolean };
    if (!name?.trim() || !email?.trim() || !password || password.length < 6) { res.status(400).json({ error: 'Name, valid email, and password (6+ chars) are required.' }); return; }
    const normalizedEmail = email.trim().toLowerCase();
    if (db.prepare('SELECT id FROM users WHERE email = ?').get(normalizedEmail)) { res.status(409).json({ error: 'An account with this email already exists.' }); return; }
    const userId = `user-${crypto.randomUUID().slice(0, 10)}`;
    const now = new Date().toISOString();
    const passwordHash = hashPassword(password);
    db.transaction(() => {
      db.prepare('INSERT INTO users (id, name, email, password_hash, role, created_at) VALUES (?, ?, ?, ?, ?, ?)').run(userId, name.trim(), normalizedEmail, passwordHash, 'student', now);
      if (loadSamplePack) seedSamplePackForUser(userId, false);
    })();
    const user = getUserById(userId)!;
    res.status(201).json({ token: createSessionToken(user), snapshot: buildSnapshot(userId) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Registration failed.' }); }
});

app.post('/api/auth/demo', (_req, res) => {
  try {
    ensureDemoSeeded();
    const user = getUserById(DEMO_STUDENT.id);
    if (!user) { res.status(500).json({ error: 'Demo profile unavailable.' }); return; }
    res.json({ token: createSessionToken(user), snapshot: buildSnapshot(user.id) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Demo sign-in failed.' }); }
});

app.get('/api/workspace', requireAuth, (req: AuthenticatedRequest, res) => {
  const snapshot = buildSnapshot(req.authUserId!);
  if (!snapshot) { res.status(404).json({ error: 'User workspace not found.' }); return; }
  res.json(snapshot);
});

app.post('/api/materials/load-sample', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    if (getMaterialsForUser(userId).length === 0) seedSamplePackForUser(userId, false);
    res.json(buildSnapshot(userId));
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Could not load sample pack.' }); }
});

app.post('/api/materials', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { title, category, sourceType, textContent, pdfBase64 } = req.body as { title?: string; category?: MaterialCategory; sourceType?: 'pdf' | 'text'; textContent?: string; pdfBase64?: string };
    const validCategories: MaterialCategory[] = ['syllabus', 'notes', 'past_paper'];
    if (!title?.trim() || !category || !validCategories.includes(category)) { res.status(400).json({ error: 'Title and valid material category (syllabus, notes, past_paper) are required.' }); return; }
    let extractedText = '';
    if (sourceType === 'pdf' && pdfBase64) {
      const cleanB64 = pdfBase64.includes(',') ? pdfBase64.split(',')[1] : pdfBase64;
      extractedText = await extractTextFromPdfBuffer(Uint8Array.from(Buffer.from(cleanB64, 'base64')));
    } else if (textContent) { extractedText = textContent.trim(); }
    if (!extractedText || extractedText.length < 20) { res.status(400).json({ error: 'Uploaded material contains too little readable text (minimum 20 characters).' }); return; }
    const sections = chunkTextIntoSections(extractedText, title.trim(), category);
    const vectors = await embedTexts(sections.map((s) => `[${title.trim()} | ${s.sectionLabel}]\n${s.content}`));
    const materialId = `mat-${crypto.randomUUID().slice(0, 10)}`;
    const now = new Date().toISOString();
    db.transaction(() => {
      db.prepare('INSERT INTO materials (id, user_id, title, category, source_type, raw_text, char_count, chunk_count, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)').run(materialId, userId, title.trim(), category, sourceType === 'pdf' ? 'pdf' : 'text', extractedText, extractedText.length, sections.length, now);
      const insertChunk = db.prepare('INSERT INTO chunks (id, material_id, user_id, material_title, category, section_label, content, embedding_json, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)');
      for (let i = 0; i < sections.length; i++) {
        insertChunk.run(`chk-${crypto.randomUUID().slice(0, 10)}`, materialId, userId, title.trim(), category, sections[i].sectionLabel, sections[i].content, JSON.stringify(vectors[i] ?? []), now);
      }
    })();
    res.status(201).json(buildSnapshot(userId));
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Material ingestion failed.' }); }
});

app.delete('/api/materials/:id', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    db.transaction(() => {
      db.prepare('DELETE FROM chunks WHERE material_id = ? AND user_id = ?').run(req.params.id, userId);
      db.prepare('DELETE FROM materials WHERE id = ? AND user_id = ?').run(req.params.id, userId);
    })();
    res.json(buildSnapshot(userId));
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to delete material.' }); }
});

app.post('/api/topics/build', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const topics = await buildTopicMapFromUserMaterials(userId);
    res.json({ topics, snapshot: buildSnapshot(userId) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to build topic map.' }); }
});

app.post('/api/quiz/generate', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const { focusTopicIds, questionCount } = req.body as { focusTopicIds?: string[]; questionCount?: number };
    const result = await generateDiagnosticQuiz(req.authUserId!, Array.isArray(focusTopicIds) ? focusTopicIds : [], typeof questionCount === 'number' ? questionCount : 6);
    res.json(result);
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate diagnostic quiz.' }); }
});

app.post('/api/quiz/submit', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { mode, questions, answers } = req.body as { mode?: 'full_diagnostic' | 'targeted_retest'; questions?: QuizQuestion[]; answers?: Record<string, string> };
    if (!Array.isArray(questions) || questions.length === 0) { res.status(400).json({ error: 'Quiz questions payload is required.' }); return; }
    const result = await evaluateAndDiagnoseQuiz(userId, mode === 'targeted_retest' ? 'targeted_retest' : 'full_diagnostic', questions, answers ?? {});
    res.json({ ...result, snapshot: buildSnapshot(userId) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to evaluate quiz.' }); }
});

app.post('/api/plan/generate', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const { daysAvailable, hoursPerDay } = req.body as { daysAvailable?: number; hoursPerDay?: number };
    const plan = await generateAdaptiveRevisionPlan(userId, typeof daysAvailable === 'number' ? daysAvailable : 5, typeof hoursPerDay === 'number' ? hoursPerDay : 2);
    res.json({ plan, snapshot: buildSnapshot(userId) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate revision plan.' }); }
});

app.patch('/api/plan/tasks/:taskId', requireAuth, (req: AuthenticatedRequest, res) => {
  try {
    const userId = req.authUserId!;
    const plan = getRevisionPlanForUser(userId);
    if (!plan) { res.status(404).json({ error: 'Revision plan not found.' }); return; }
    const updatedTasks = plan.tasks.map((t) => t.id === req.params.taskId ? { ...t, completed: Boolean((req.body as { completed?: boolean }).completed) } : t);
    const updatedPlan: RevisionPlan = { ...plan, tasks: updatedTasks, updatedAt: new Date().toISOString() };
    db.prepare('UPDATE revision_plans SET tasks_json = ?, updated_at = ? WHERE user_id = ?').run(JSON.stringify(updatedTasks), updatedPlan.updatedAt, userId);
    res.json({ plan: updatedPlan, snapshot: buildSnapshot(userId) });
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to update task.' }); }
});

app.post('/api/explain', requireAuth, async (req: AuthenticatedRequest, res) => {
  try {
    const { topicTitle, question } = req.body as { topicTitle?: string; question?: string };
    if (!question?.trim()) { res.status(400).json({ error: 'Please enter a topic or question to explain.' }); return; }
    res.json(await explainTopicFromMaterialsOnly(req.authUserId!, topicTitle?.trim() || 'General Course Material', question.trim()));
  } catch (err) { res.status(500).json({ error: err instanceof Error ? err.message : 'Failed to generate explanation.' }); }
});

async function startServer() {
  const PORT = Number(process.env.PORT) || 3000;
  const isProd = process.env.NODE_ENV === 'production';
  if (!isProd) {
    const vite = await createViteServer({ server: { middlewareMode: true }, appType: 'spa' });
    app.use(vite.middlewares);
  } else {
    const distDir = path.resolve(process.cwd(), 'dist');
    app.use(express.static(distDir));
    app.get('*', (_req, res) => { res.sendFile(path.join(distDir, 'index.html')); });
  }
  app.listen(PORT, '0.0.0.0', () => { console.log(`GapFinder AI server running on http://0.0.0.0:${PORT}`); });
}

startServer().catch((err) => { console.error('Failed to start server:', err); process.exit(1); });
```

## `README.md`

```markdown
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
```

## `.env.example`

```ini
# GEMINI_API_KEY: Required for Gemini AI API calls.
# AI Studio automatically injects this at runtime from user secrets.
# Users configure this via the Secrets panel in the AI Studio UI.
GEMINI_API_KEY="MY_GEMINI_API_KEY"

# APP_URL: The URL where this applet is hosted.
# AI Studio automatically injects this at runtime with the Cloud Run service URL.
# Used for self-referential links, OAuth callbacks, and API endpoints.
APP_URL="MY_APP_URL"
```

## `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}
```

## `vite.config.ts`

```ts
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';

export default defineConfig(() => {
  return {
    plugins: [
      react(),
      tailwindcss(),
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    resolve: {
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      hmr: process.env.DISABLE_HMR !== 'true',
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
    },
  };
});
```

## `src/main.tsx`

```tsx
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(<App />);
```
