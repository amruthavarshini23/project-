# GapFinder AI — Part 5: Revision Plan, Explain Topic & Progress Views

Files included: `src/components/RevisionPlanView.tsx`, `src/components/ExplainTopicView.tsx`, `src/components/ProgressAndRagView.tsx`.

---

## `src/components/RevisionPlanView.tsx`

```tsx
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
```

## `src/components/ExplainTopicView.tsx`

```tsx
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

      {result && (
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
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
```

## `src/components/ProgressAndRagView.tsx`

```tsx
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
```
