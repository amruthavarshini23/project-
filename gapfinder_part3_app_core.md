# GapFinder AI — Part 3: Types, API Client, App Shell, Auth & Gap Report

Files included: `src/index.css`, `src/types/gapfinder.ts`, `src/lib/api.ts`, `src/App.tsx`, `src/components/AuthView.tsx`, `src/components/GapReportView.tsx`.

---

## `src/index.css`

```css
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
```

## `src/types/gapfinder.ts`

```ts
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
```

## `src/lib/api.ts`

```ts
import type { ExplainResult, MaterialCategory, QuizAttempt, QuizQuestion, RevisionPlan, TopicNode, WorkspaceSnapshot } from '../types/gapfinder';

async function requestJson<T>(url: string, options: RequestInit & { token?: string | null } = {}): Promise<T> {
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
  if (!res.ok) throw new Error((data as { error?: string }).error || `Request failed (${res.status})`);
  return data as T;
}

export const api = {
  login: (email: string, password: string) => requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/login', { method: 'POST', body: JSON.stringify({ email, password }) }),
  register: (name: string, email: string, password: string, loadSamplePack: boolean) => requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/register', { method: 'POST', body: JSON.stringify({ name, email, password, loadSamplePack }) }),
  loginDemo: () => requestJson<{ token: string; snapshot: WorkspaceSnapshot }>('/api/auth/demo', { method: 'POST' }),
  getWorkspace: (token: string) => requestJson<WorkspaceSnapshot>('/api/workspace', { token }),
  loadSamplePack: (token: string) => requestJson<WorkspaceSnapshot>('/api/materials/load-sample', { method: 'POST', token }),
  uploadMaterial: (token: string, payload: { title: string; category: MaterialCategory; sourceType: 'pdf' | 'text'; textContent?: string; pdfBase64?: string }) => requestJson<WorkspaceSnapshot>('/api/materials', { method: 'POST', token, body: JSON.stringify(payload) }),
  deleteMaterial: (token: string, id: string) => requestJson<WorkspaceSnapshot>(`/api/materials/${encodeURIComponent(id)}`, { method: 'DELETE', token }),
  buildTopicMap: (token: string) => requestJson<{ topics: TopicNode[]; snapshot: WorkspaceSnapshot }>('/api/topics/build', { method: 'POST', token }),
  generateQuiz: (token: string, focusTopicIds: string[], questionCount: number) => requestJson<{ questions: QuizQuestion[]; retrievalLog: Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }> }>('/api/quiz/generate', { method: 'POST', token, body: JSON.stringify({ focusTopicIds, questionCount }) }),
  submitQuiz: (token: string, mode: 'full_diagnostic' | 'targeted_retest', questions: QuizQuestion[], answers: Record<string, string>) => requestJson<{ attempt: QuizAttempt; updatedTopics: TopicNode[]; updatedPlan: RevisionPlan | null; snapshot: WorkspaceSnapshot }>('/api/quiz/submit', { method: 'POST', token, body: JSON.stringify({ mode, questions, answers }) }),
  generatePlan: (token: string, daysAvailable: number, hoursPerDay: number) => requestJson<{ plan: RevisionPlan; snapshot: WorkspaceSnapshot }>('/api/plan/generate', { method: 'POST', token, body: JSON.stringify({ daysAvailable, hoursPerDay }) }),
  toggleTask: (token: string, taskId: string, completed: boolean) => requestJson<{ plan: RevisionPlan; snapshot: WorkspaceSnapshot }>(`/api/plan/tasks/${encodeURIComponent(taskId)}`, { method: 'PATCH', token, body: JSON.stringify({ completed }) }),
  explainTopic: (token: string, topicTitle: string, question: string) => requestJson<ExplainResult>('/api/explain', { method: 'POST', token, body: JSON.stringify({ topicTitle, question }) }),
};
```

## `src/App.tsx`

```tsx
import React, { useState } from 'react';
import { Activity, BookOpen, CalendarClock, FileText, LogOut, Menu, Play, Stethoscope, TrendingUp, X } from 'lucide-react';
import { AuthView } from './components/AuthView';
import { DiagnosticQuizView } from './components/DiagnosticQuizView';
import { ExplainTopicView } from './components/ExplainTopicView';
import { GapReportView } from './components/GapReportView';
import { MaterialsTopicMapView } from './components/MaterialsTopicMapView';
import { ProgressAndRagView } from './components/ProgressAndRagView';
import { RevisionPlanView } from './components/RevisionPlanView';
import type { WorkspaceSnapshot } from './types/gapfinder';

type WorkspaceTab = 'gap-report' | 'materials' | 'quiz' | 'plan' | 'explain' | 'progress';

const NAV_ITEMS: Array<{ id: WorkspaceTab; label: string; Icon: React.FC<{ className?: string }> }> = [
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

  const handleStartQuiz = (focusTopicIds: string[], mode: 'full_diagnostic' | 'targeted_retest') => {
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
      <header className="sticky top-0 z-30 bg-white border-b border-slate-200 px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-8">
        <div className="flex items-center gap-3 min-w-0">
          <button type="button" onClick={() => setMobileMenuOpen(!mobileMenuOpen)} aria-label="Toggle navigation" className="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 cursor-pointer">
            {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
          </button>
          <span className="font-display text-lg font-bold tracking-tight text-slate-900 whitespace-nowrap shrink-0">GapFinder AI</span>
        </div>
        <nav className="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <button type="button" onClick={() => setActiveTab('gap-report')} className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${activeTab === 'gap-report' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''}`}>Diagnosis</button>
          <button type="button" onClick={() => setActiveTab('materials')} className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${activeTab === 'materials' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''}`}>Topic Map</button>
          <button type="button" onClick={() => setActiveTab('plan')} className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${activeTab === 'plan' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''}`}>Revision Plan</button>
          <button type="button" onClick={() => setActiveTab('progress')} className={`hover:text-slate-900 transition-colors whitespace-nowrap shrink-0 cursor-pointer ${activeTab === 'progress' ? 'text-slate-900 font-semibold underline underline-offset-4' : ''}`}>RAG &amp; Progress</button>
        </nav>
        <div className="flex items-center gap-3 shrink-0">
          <button type="button" onClick={() => { setQuizFocusTopicIds(snapshot.topics.map((t) => t.id)); setQuizMode('full_diagnostic'); setActiveTab('quiz'); }} className="px-4 py-2 text-xs font-semibold text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition-colors flex items-center gap-1.5 whitespace-nowrap shrink-0 cursor-pointer">
            <Play className="w-3.5 h-3.5" /><span>Diagnostic Quiz</span>
          </button>
        </div>
      </header>
      <div className="flex-1 flex max-w-[1440px] w-full mx-auto">
        <aside className="hidden lg:flex flex-col justify-between w-64 shrink-0 border-r border-slate-200 bg-white px-4 py-6">
          <div className="space-y-1">
            <div className="px-3 pb-2 text-xs font-semibold text-slate-400">Diagnostic Loop</div>
            {NAV_ITEMS.map((item) => {
              const Icon = item.Icon;
              return (
                <button key={item.id} type="button" onClick={() => setActiveTab(item.id)} className={`w-full flex items-center gap-3 px-3 py-2.5 text-sm font-medium rounded-lg transition-colors whitespace-nowrap cursor-pointer ${activeTab === item.id ? 'bg-blue-50 text-blue-700 font-semibold' : 'text-slate-700 hover:bg-slate-100 hover:text-slate-900'}`}>
                  <Icon className="w-4 h-4 shrink-0" /><span className="truncate">{item.label}</span>
                </button>
              );
            })}
          </div>
          <div className="pt-6 border-t border-slate-200 space-y-3 px-2">
            <div className="min-w-0">
              <div className="text-sm font-semibold text-slate-900 truncate">{snapshot.user.name}</div>
              <div className="text-xs text-slate-500 truncate">{snapshot.user.email}</div>
            </div>
            <button type="button" onClick={handleSignOut} className="w-full py-2 px-3 text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors flex items-center justify-center gap-2 cursor-pointer">
              <LogOut className="w-3.5 h-3.5" /><span>Sign Out</span>
            </button>
          </div>
        </aside>
        {mobileMenuOpen && (
          <div className="lg:hidden fixed inset-0 top-16 z-20 bg-slate-900/20">
            <div className="w-72 h-full bg-white border-r border-slate-200 p-4 flex flex-col justify-between">
              <div className="space-y-1">
                {NAV_ITEMS.map((item) => {
                  const Icon = item.Icon;
                  return (
                    <button key={item.id} type="button" onClick={() => { setActiveTab(item.id); setMobileMenuOpen(false); }} className={`w-full flex items-center gap-3 px-3 py-2.5 text-sm font-medium rounded-lg transition-colors cursor-pointer ${activeTab === item.id ? 'bg-blue-50 text-blue-700 font-semibold' : 'text-slate-700'}`}>
                      <Icon className="w-4 h-4 shrink-0" /><span>{item.label}</span>
                    </button>
                  );
                })}
              </div>
              <div className="pt-4 border-t border-slate-200 space-y-2">
                <div className="text-xs font-semibold text-slate-900">{snapshot.user.name}</div>
                <button type="button" onClick={handleSignOut} className="w-full py-2 px-3 text-xs font-semibold text-slate-700 bg-slate-100 rounded-lg flex items-center justify-center gap-2 cursor-pointer">
                  <LogOut className="w-3.5 h-3.5" /><span>Sign Out</span>
                </button>
              </div>
            </div>
          </div>
        )}
        <main className="flex-1 min-w-0 p-4 sm:p-6 lg:p-8">
          <div className="mb-4 text-xs text-slate-500 font-mono">Workspace / {activeNavLabel}</div>
          {activeTab === 'gap-report' && <GapReportView topics={snapshot.topics} attempts={snapshot.attempts} revisionPlan={snapshot.revisionPlan} onStartQuiz={handleStartQuiz} onExplainTopic={handleExplainTopic} onNavigate={(tab) => setActiveTab(tab)} />}
          {activeTab === 'materials' && <MaterialsTopicMapView token={token} materials={snapshot.materials} topics={snapshot.topics} chunkStats={snapshot.chunkStats} onSnapshotUpdated={setSnapshot} onStartQuiz={handleStartQuiz} />}
          {activeTab === 'quiz' && <DiagnosticQuizView token={token} topics={snapshot.topics} initialFocusTopicIds={quizFocusTopicIds} initialMode={quizMode} autoStartSignal={quizAutoStartSignal} onQuizEvaluated={setSnapshot} onViewGapReport={() => setActiveTab('gap-report')} onViewPlan={() => setActiveTab('plan')} />}
          {activeTab === 'plan' && <RevisionPlanView token={token} plan={snapshot.revisionPlan} topics={snapshot.topics} onSnapshotUpdated={setSnapshot} onStartQuiz={handleStartQuiz} onExplainTopic={handleExplainTopic} />}
          {activeTab === 'explain' && <ExplainTopicView token={token} topics={snapshot.topics} initialTopicTitle={explainTopicTitle} />}
          {activeTab === 'progress' && <ProgressAndRagView attempts={snapshot.attempts} topics={snapshot.topics} chunkStats={snapshot.chunkStats} />}
        </main>
      </div>
    </div>
  );
}
```

## `src/components/AuthView.tsx`

```tsx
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
```

## `src/components/GapReportView.tsx`

```tsx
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
```
