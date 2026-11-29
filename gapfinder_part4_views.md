# GapFinder AI — Part 4: Materials, Topic Map & Diagnostic Quiz Views

Files included: `src/components/MaterialsTopicMapView.tsx`, `src/components/DiagnosticQuizView.tsx`.

---

## `src/components/MaterialsTopicMapView.tsx`

```tsx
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
```

## `src/components/DiagnosticQuizView.tsx`

```tsx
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

      {questions.length > 0 && !evaluationResult && (
        <form onSubmit={handleSubmitQuiz} className="space-y-5">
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
```
