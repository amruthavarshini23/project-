# GapFinder AI — Part 2: Gemini RAG Engine & Demo Dataset

Files included: `server/rag.ts`, `server/seedData.ts`.

---

## `server/rag.ts`

```ts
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
    httpOptions: { headers: { 'User-Agent': 'aistudio-build' } },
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
      if (!isTransient || attempt === maxRetries) throw err;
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

  if (formatted.trim().length > 40) return formatted;

  if (totalPages > 0) {
    const ai = getAiClient();
    const base64Pdf = Buffer.from(pdfBuffer).toString('base64');
    const resp = await withRetry(() =>
      ai.models.generateContent({
        model: GENERATION_MODEL,
        contents: {
          parts: [
            { inlineData: { mimeType: 'application/pdf', data: base64Pdf } },
            { text: 'Extract all readable study text from this PDF verbatim, preserving headings and marking each page with "--- Page N ---".' },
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
        withRetry(() => ai.models.embedContent({ model: EMBEDDING_MODEL, contents: text })),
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

  const vectors = await embedTexts(missing.map((c) => `[${c.materialTitle} | ${c.sectionLabel}]\n${c.content}`));
  const updateStmt = db.prepare('UPDATE chunks SET embedding_json = ? WHERE id = ? AND user_id = ?');
  db.transaction(() => {
    for (let i = 0; i < missing.length; i++) {
      const vec = vectors[i] ?? [];
      if (vec.length > 0) updateStmt.run(JSON.stringify(vec), missing[i].id, userId);
    }
  })();
  return chunks.length;
}

export async function retrieveRelevantChunks(
  userId: string,
  query: string,
  options?: { topK?: number; categories?: Array<'syllabus' | 'notes' | 'past_paper'>; minSimilarity?: number },
): Promise<{ retrieved: CitationChunk[]; totalScanned: number }> {
  const topK = options?.topK ?? 5;
  const minSimilarity = options?.minSimilarity ?? 0.25;

  await ensureAllChunksEmbedded(userId);
  const allChunks = getChunksForUser(userId).filter((c) => (options?.categories ? options.categories.includes(c.category) : true));
  if (allChunks.length === 0) return { retrieved: [], totalScanned: 0 };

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
  return { retrieved: chosen, totalScanned: allChunks.length };
}

export async function buildTopicMapFromUserMaterials(userId: string): Promise<TopicNode[]> {
  const materials = getMaterialsForUser(userId);
  if (materials.length === 0) throw new Error('Upload a syllabus or study notes before building a topic map.');

  await ensureAllChunksEmbedded(userId);
  const allChunks = getChunksForUser(userId);
  const syllabusChunks = allChunks.filter((c) => c.category === 'syllabus');
  const notesChunks = allChunks.filter((c) => c.category === 'notes');
  const pastPaperChunks = allChunks.filter((c) => c.category === 'past_paper');

  const sourceForTopics = syllabusChunks.length > 0 ? syllabusChunks : notesChunks;
  if (sourceForTopics.length === 0) throw new Error('Please upload either a syllabus or study notes to extract topics.');

  const ai = getAiClient();
  const syllabusContext = sourceForTopics.slice(0, 18).map((c) => `[${c.materialTitle} · ${c.sectionLabel}]\n${c.content}`).join('\n\n---\n\n');

  const topicExtractionResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Extract the structured curriculum topic map strictly from the uploaded syllabus/material below. Create between 3 and 8 clear exam topics with concise subtopics.\n\nUPLOADED MATERIAL:\n${syllabusContext}`,
      config: {
        systemInstruction: 'You are a curriculum parser. Extract topics and subtopics strictly present in the provided text. Do not invent topics outside the uploaded material.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              code: { type: Type.STRING },
              title: { type: Type.STRING },
              subtopics: { type: Type.ARRAY, items: { type: Type.STRING } },
            },
            required: ['code', 'title', 'subtopics'],
          },
        },
      },
    }),
  );

  const parsedTopics = JSON.parse((topicExtractionResp.text ?? '[]').trim()) as Array<{ code: string; title: string; subtopics: string[] }>;
  if (parsedTopics.length === 0) throw new Error('Could not extract topics from the uploaded syllabus.');

  const existingTopics = getTopicsForUser(userId);
  const existingByTitle = new Map(existingTopics.map((t) => [t.title.toLowerCase().trim(), t]));
  const topicMappedQuestions = new Map<number, MappedPastPaperQuestion[]>();
  parsedTopics.forEach((_, idx) => topicMappedQuestions.set(idx, []));

  if (pastPaperChunks.length > 0) {
    const pastPaperContext = pastPaperChunks.slice(0, 16).map((c) => `[Source: ${c.materialTitle} · ${c.sectionLabel}]\n${c.content}`).join('\n\n---\n\n');
    const pqResp = await withRetry(() =>
      ai.models.generateContent({
        model: GENERATION_MODEL,
        contents: `Extract every distinct exam question from these past paper excerpts along with its source citation.\n\nPAST PAPERS:\n${pastPaperContext}`,
        config: {
          systemInstruction: 'Extract exam questions verbatim or faithfully summarized from the past paper text, preserving each source citation.',
          responseMimeType: 'application/json',
          responseSchema: {
            type: Type.ARRAY,
            items: {
              type: Type.OBJECT,
              properties: { questionText: { type: Type.STRING }, sourceCitation: { type: Type.STRING } },
              required: ['questionText', 'sourceCitation'],
            },
          },
        },
      }),
    );

    const pastQuestions = JSON.parse((pqResp.text ?? '[]').trim()) as Array<{ questionText: string; sourceCitation: string }>;
    if (pastQuestions.length > 0) {
      const [topicVecs, pqVecs] = await Promise.all([
        embedTexts(parsedTopics.map((t) => `${t.title}: ${t.subtopics.join(', ')}`)),
        embedTexts(pastQuestions.map((q) => q.questionText)),
      ]);
      for (let qIdx = 0; qIdx < pastQuestions.length; qIdx++) {
        let bestTopicIdx = 0;
        let bestScore = -1;
        for (let tIdx = 0; tIdx < parsedTopics.length; tIdx++) {
          const sim = cosineSimilarity(pqVecs[qIdx] ?? [], topicVecs[tIdx] ?? []);
          if (sim > bestScore) { bestScore = sim; bestTopicIdx = tIdx; }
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
      diagnosticReason: prev?.diagnosticReason || 'Extracted from uploaded syllabus. Run a diagnostic quiz to measure mastery.',
      lastTestedAt: prev?.lastTestedAt ?? null,
    };
  });

  db.transaction(() => {
    db.prepare('DELETE FROM topics WHERE user_id = ?').run(userId);
    const insertStmt = db.prepare('INSERT INTO topics (id, user_id, code, title, subtopics_json, past_paper_count, mapped_questions_json, mastery_status, accuracy_pct, diagnostic_reason, last_tested_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)');
    for (const topic of finalTopics) {
      insertStmt.run(topic.id, userId, topic.code, topic.title, JSON.stringify(topic.subtopics), topic.pastPaperCount, JSON.stringify(topic.mappedQuestions), topic.masteryStatus, topic.accuracyPct, topic.diagnosticReason, topic.lastTestedAt);
    }
  })();

  return finalTopics;
}

export async function generateDiagnosticQuiz(userId: string, focusTopicIds: string[], questionCount: number) {
  const allTopics = getTopicsForUser(userId);
  if (allTopics.length === 0) throw new Error('Build a topic map first before generating a diagnostic quiz.');
  const targetTopics = focusTopicIds.length > 0 ? allTopics.filter((t) => focusTopicIds.includes(t.id)) : allTopics;
  if (targetTopics.length === 0) throw new Error('No matching syllabus topics selected for quiz generation.');

  const retrievedContextBlocks: Array<{ topicId: string; topicTitle: string; chunks: CitationChunk[] }> = [];
  const retrievalLog: Array<{ topicTitle: string; chunksUsed: number; topSimilarity: number }> = [];

  for (const topic of targetTopics) {
    const { retrieved } = await retrieveRelevantChunks(userId, `${topic.title}: ${topic.subtopics.join('; ')}`, { topK: 3, categories: ['notes', 'past_paper', 'syllabus'], minSimilarity: 0.2 });
    const sorted = [...retrieved].sort((a, b) => (a.category === 'notes' && b.category !== 'notes' ? -1 : b.category === 'notes' && a.category !== 'notes' ? 1 : b.similarity - a.similarity));
    retrievedContextBlocks.push({ topicId: topic.id, topicTitle: topic.title, chunks: sorted });
    retrievalLog.push({ topicTitle: topic.title, chunksUsed: sorted.length, topSimilarity: sorted[0]?.similarity ?? 0 });
  }

  const serializedSources = retrievedContextBlocks
    .map((block) => `TOPIC_ID: ${block.topicId} | TOPIC_TITLE: ${block.topicTitle}\n${block.chunks.map((c) => `  [CHUNK_ID: ${c.chunkId} | CITATION: ${c.materialTitle} · ${c.sectionLabel}]\n  ${c.excerpt}`).join('\n\n')}`)
    .join('\n\n==============================\n\n');

  const safeCount = Math.min(Math.max(questionCount, 3), 12);
  const ai = getAiClient();
  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Generate exactly ${safeCount} diagnostic exam questions distributed across the provided topics.\nInclude mostly multiple-choice questions (type: "mcq" with 4 distinct, plausible options where one is unambiguously correct according to the chunk) and 1-2 short conceptual questions (type: "short_answer" with options: []).\nEvery single question MUST cite the exact CHUNK_ID, CITATION string, and a brief verbatim sourceExcerpt from the retrieved text below.\n\nRETRIEVED SOURCE EXCERPTS:\n${serializedSources}`,
      config: {
        systemInstruction: 'You are a strict RAG diagnostic test generator. Generate questions ONLY from facts explicitly stated in the RETRIEVED SOURCE EXCERPTS. Never use outside knowledge. Ensure every question includes exact chunkId, citation, and verbatim sourceExcerpt.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: {
              topicId: { type: Type.STRING },
              topicTitle: { type: Type.STRING },
              type: { type: Type.STRING },
              prompt: { type: Type.STRING },
              options: { type: Type.ARRAY, items: { type: Type.STRING } },
              correctAnswer: { type: Type.STRING },
              citation: { type: Type.STRING },
              sourceExcerpt: { type: Type.STRING },
              chunkId: { type: Type.STRING },
              difficulty: { type: Type.STRING },
            },
            required: ['topicId', 'topicTitle', 'type', 'prompt', 'options', 'correctAnswer', 'citation', 'sourceExcerpt', 'chunkId', 'difficulty'],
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
    const normalizedType = q.type === 'short_answer' ? 'short_answer' : 'mcq';
    return {
      id: `q-${crypto.randomUUID().slice(0, 8)}`,
      topicId: resolvedTopicId,
      topicTitle: targetTopics.find((t) => t.id === resolvedTopicId)?.title ?? fallbackTopic.title,
      type: normalizedType,
      prompt: q.prompt,
      options: normalizedType === 'mcq' ? (q.options ?? []).slice(0, 4) : [],
      correctAnswer: q.correctAnswer,
      citation: q.citation,
      sourceExcerpt: q.sourceExcerpt,
      chunkId: q.chunkId,
      difficulty: q.difficulty === 'foundational' || q.difficulty === 'exam_level' ? q.difficulty : 'applied',
    };
  });

  return { questions, retrievalLog };
}

export async function evaluateAndDiagnoseQuiz(userId: string, mode: 'full_diagnostic' | 'targeted_retest', questions: QuizQuestion[], answersByQuestionId: Record<string, string>) {
  if (questions.length === 0) throw new Error('Cannot evaluate an empty quiz.');
  const ai = getAiClient();
  const evaluationInput = questions.map((q) => ({
    questionId: q.id, topicId: q.topicId, topicTitle: q.topicTitle, type: q.type, prompt: q.prompt, options: q.options, correctAnswer: q.correctAnswer,
    userAnswer: (answersByQuestionId[q.id] ?? '').trim() || '(No answer provided)', citation: q.citation, sourceExcerpt: q.sourceExcerpt,
  }));

  const evalResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Evaluate each student answer strictly against the provided sourceExcerpt and correctAnswer.\n\nQUIZ SUBMISSIONS:\n${JSON.stringify(evaluationInput, null, 2)}`,
      config: {
        systemInstruction: 'You are a diagnostic tutor. Grade answers accurately and write concise 1-2 sentence explanations grounded strictly in each question\'s sourceExcerpt.',
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: {
            type: Type.OBJECT,
            properties: { questionId: { type: Type.STRING }, isCorrect: { type: Type.BOOLEAN }, scorePct: { type: Type.NUMBER }, explanation: { type: Type.STRING } },
            required: ['questionId', 'isCorrect', 'scorePct', 'explanation'],
          },
        },
      },
    }),
  );

  const gradedList = JSON.parse((evalResp.text ?? '[]').trim()) as Array<{ questionId: string; isCorrect: boolean; scorePct: number; explanation: string }>;
  const gradedMap = new Map(gradedList.map((g) => [g.questionId, g]));

  const items: QuizEvaluationItem[] = evaluationInput.map((q) => {
    const graded = gradedMap.get(q.questionId);
    const fallbackCorrect = q.type === 'mcq' && q.userAnswer.toLowerCase().trim() === q.correctAnswer.toLowerCase().trim();
    const isCorrect = graded ? graded.isCorrect : fallbackCorrect;
    const scorePct = graded ? Math.round(graded.scorePct) : isCorrect ? 100 : 0;
    return {
      questionId: q.questionId, topicId: q.topicId, topicTitle: q.topicTitle, type: q.type, prompt: q.prompt,
      userAnswer: q.userAnswer, correctAnswer: q.correctAnswer, isCorrect, scorePct,
      explanation: graded?.explanation ?? (isCorrect ? `Matches the source material (${q.citation}).` : `Expected: ${q.correctAnswer}. See ${q.citation}.`),
      citation: q.citation, sourceExcerpt: q.sourceExcerpt,
    };
  });

  const now = new Date().toISOString();
  const attempt: QuizAttempt = {
    id: `attempt-${crypto.randomUUID().slice(0, 8)}`,
    userId,
    mode,
    focusTopicIds: Array.from(new Set(items.map((i) => i.topicId))),
    overallScorePct: Math.round(items.reduce((acc, item) => acc + item.scorePct, 0) / items.length),
    totalQuestions: items.length,
    correctCount: items.filter((i) => i.isCorrect).length,
    items,
    createdAt: now,
  };

  db.prepare('INSERT INTO quiz_attempts (id, user_id, mode, focus_topic_ids_json, overall_score_pct, total_questions, correct_count, items_json, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)').run(
    attempt.id, userId, attempt.mode, JSON.stringify(attempt.focusTopicIds), attempt.overallScorePct, attempt.totalQuestions, attempt.correctCount, JSON.stringify(attempt.items), attempt.createdAt,
  );

  const itemsByTopic = new Map<string, QuizEvaluationItem[]>();
  for (const item of items) {
    const arr = itemsByTopic.get(item.topicId) ?? [];
    arr.push(item);
    itemsByTopic.set(item.topicId, arr);
  }

  const diagnosisInputs = Array.from(itemsByTopic.entries()).map(([topicId, topicItems]) => {
    const avg = Math.round(topicItems.reduce((sum, x) => sum + x.scorePct, 0) / topicItems.length);
    const status: MasteryStatus = avg < 55 ? 'weak' : avg < 80 ? 'medium' : 'strong';
    return { topicId, topicTitle: topicItems[0].topicTitle, accuracyPct: avg, masteryStatus: status, results: topicItems.map((ti) => ({ prompt: ti.prompt, isCorrect: ti.isCorrect, userAnswer: ti.userAnswer, correctAnswer: ti.correctAnswer, citation: ti.citation })) };
  });

  const diagResp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Write a crisp 1-sentence diagnostic reason for each tested topic summarizing specifically which concepts the student got right or missed.\n\nTOPIC RESULTS:\n${JSON.stringify(diagnosisInputs, null, 2)}`,
      config: {
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.ARRAY,
          items: { type: Type.OBJECT, properties: { topicId: { type: Type.STRING }, diagnosticReason: { type: Type.STRING } }, required: ['topicId', 'diagnosticReason'] },
        },
      },
    }),
  );

  const diagReasons = JSON.parse((diagResp.text ?? '[]').trim()) as Array<{ topicId: string; diagnosticReason: string }>;
  const reasonMap = new Map(diagReasons.map((d) => [d.topicId, d.diagnosticReason]));
  const updateTopicStmt = db.prepare('UPDATE topics SET mastery_status = ?, accuracy_pct = ?, diagnostic_reason = ?, last_tested_at = ? WHERE id = ? AND user_id = ?');
  db.transaction(() => {
    for (const d of diagnosisInputs) {
      updateTopicStmt.run(d.masteryStatus, d.accuracyPct, reasonMap.get(d.topicId) ?? `Scored ${d.accuracyPct}% across ${d.results.length} question(s).`, now, d.topicId, userId);
    }
  })();

  const updatedTopics = getTopicsForUser(userId);
  const existingPlan = getRevisionPlanForUser(userId);
  const updatedPlan = await generateAdaptiveRevisionPlan(userId, existingPlan?.daysAvailable ?? 5, existingPlan?.hoursPerDay ?? 2, attempt.id);
  return { attempt, updatedTopics, updatedPlan };
}

export async function generateAdaptiveRevisionPlan(userId: string, daysAvailable: number, hoursPerDay: number, attemptId?: string | null): Promise<RevisionPlan> {
  const topics = getTopicsForUser(userId);
  if (topics.length === 0) throw new Error('Build a topic map first before generating a revision plan.');
  const safeDays = Math.min(Math.max(Math.round(daysAvailable), 1), 30);
  const safeHours = Math.min(Math.max(hoursPerDay, 0.5), 12);

  const severityWeight: Record<MasteryStatus, number> = { weak: 100, medium: 50, untested: 35, strong: 10 };
  const rankedTopics = [...topics].sort((a, b) => {
    const scoreA = severityWeight[a.masteryStatus] + a.pastPaperCount * 12 + (a.accuracyPct !== null ? (100 - a.accuracyPct) * 0.4 : 20);
    const scoreB = severityWeight[b.masteryStatus] + b.pastPaperCount * 12 + (b.accuracyPct !== null ? (100 - b.accuracyPct) * 0.4 : 20);
    return scoreB - scoreA;
  });

  const topicCitations = new Map<string, string>();
  for (const t of rankedTopics) {
    const { retrieved } = await retrieveRelevantChunks(userId, `${t.title} ${t.subtopics.join(' ')}`, { topK: 1, categories: ['notes', 'syllabus'], minSimilarity: 0.1 });
    topicCitations.set(t.id, retrieved[0] ? `${retrieved[0].materialTitle} · ${retrieved[0].sectionLabel}` : `${t.code}: ${t.title}`);
  }

  const ai = getAiClient();
  const totalMinutesPerDay = Math.round(safeHours * 60);
  const payloadForPlanner = rankedTopics.map((t, index) => ({
    priorityRank: index + 1, topicId: t.id, topicTitle: t.title, masteryStatus: t.masteryStatus, accuracyPct: t.accuracyPct,
    pastPaperFrequency: t.pastPaperCount, diagnosticReason: t.diagnosticReason, recommendedSourceCitation: topicCitations.get(t.id),
  }));

  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `Create a personalized revision plan for ${safeDays} days with ${safeHours} hours (${totalMinutesPerDay} minutes) per day.\n\nPRIORITY-RANKED GAP DATA:\n${JSON.stringify(payloadForPlanner, null, 2)}`,
      config: {
        systemInstruction: 'You are an adaptive study planner. Generate a realistic, priority-ordered study schedule strictly aligned to the student\'s gap diagnosis and available hours.',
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
                  dayNumber: { type: Type.INTEGER }, dayLabel: { type: Type.STRING }, topicId: { type: Type.STRING }, topicTitle: { type: Type.STRING },
                  priorityRank: { type: Type.INTEGER }, durationMinutes: { type: Type.INTEGER }, objective: { type: Type.STRING }, sourceCitation: { type: Type.STRING }, practiceDrill: { type: Type.STRING },
                },
                required: ['dayNumber', 'dayLabel', 'topicId', 'topicTitle', 'priorityRank', 'durationMinutes', 'objective', 'sourceCitation', 'practiceDrill'],
              },
            },
          },
          required: ['summary', 'tasks'],
        },
      },
    }),
  );

  const parsed = JSON.parse((resp.text ?? '{}').trim()) as { summary: string; tasks: Array<Omit<RevisionTask, 'id' | 'masteryStatus' | 'completed'>> };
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
  const now = new Date().toISOString();
  const plan: RevisionPlan = {
    id: `plan-${crypto.randomUUID().slice(0, 8)}`,
    userId,
    daysAvailable: safeDays,
    hoursPerDay: safeHours,
    generatedFromAttemptId: attemptId !== undefined ? attemptId : latestAttempts[latestAttempts.length - 1]?.id ?? null,
    summary: parsed.summary || 'Priority revision schedule aligned to your weakest high-weight topics.',
    tasks,
    updatedAt: now,
  };

  db.prepare(`
    INSERT INTO revision_plans (id, user_id, days_available, hours_per_day, generated_from_attempt_id, summary, tasks_json, updated_at)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?)
    ON CONFLICT(user_id) DO UPDATE SET id = excluded.id, days_available = excluded.days_available, hours_per_day = excluded.hours_per_day, generated_from_attempt_id = excluded.generated_from_attempt_id, summary = excluded.summary, tasks_json = excluded.tasks_json, updated_at = excluded.updated_at
  `).run(plan.id, userId, plan.daysAvailable, plan.hoursPerDay, plan.generatedFromAttemptId, plan.summary, JSON.stringify(plan.tasks), plan.updatedAt);

  return plan;
}

export async function explainTopicFromMaterialsOnly(userId: string, topicTitle: string, question: string): Promise<ExplainResult> {
  const retrievalQuery = `${topicTitle}: ${question}`.trim();
  const [notesRes, otherRes] = await Promise.all([
    retrieveRelevantChunks(userId, retrievalQuery, { topK: 4, categories: ['notes'], minSimilarity: 0.25 }),
    retrieveRelevantChunks(userId, retrievalQuery, { topK: 2, categories: ['syllabus', 'past_paper'], minSimilarity: 0.3 }),
  ]);

  const seenIds = new Set<string>();
  const retrieved: CitationChunk[] = [];
  for (const c of [...notesRes.retrieved, ...otherRes.retrieved]) {
    if (!seenIds.has(c.chunkId)) { seenIds.add(c.chunkId); retrieved.push(c); }
  }
  retrieved.sort((a, b) => b.similarity - a.similarity);
  const totalScanned = notesRes.totalScanned + otherRes.totalScanned;

  if (retrieved.length === 0) {
    return {
      topicTitle, question, answer: 'No uploaded study materials were found to answer this question. Please upload your syllabus or chapter notes first.',
      grounded: false, citations: [],
      pipelineTrace: { retrievalQuery, chunksScanned: totalScanned, chunksRetrieved: 0, topSimilarity: 0, embeddingModel: EMBEDDING_MODEL, generationModel: GENERATION_MODEL },
    };
  }

  const excerptsBlock = retrieved.map((c, i) => `[Excerpt ${i + 1} | Source: ${c.materialTitle} · ${c.sectionLabel} | Similarity: ${c.similarity}]\n${c.excerpt}`).join('\n\n---\n\n');
  const ai = getAiClient();
  const resp = await withRetry(() =>
    ai.models.generateContent({
      model: GENERATION_MODEL,
      contents: `STUDENT TOPIC FOCUS: ${topicTitle}\nSTUDENT QUESTION: ${question}\n\nRETRIEVED MATERIAL EXCERPTS:\n${excerptsBlock}`,
      config: {
        systemInstruction: `You are GapFinder's material-only study tutor. Answer ONLY using facts explicitly present in RETRIEVED MATERIAL EXCERPTS, citing inline like [Source: Material Title · Section]. Set coveredInMaterials=true if answered, else false.`,
        responseMimeType: 'application/json',
        responseSchema: {
          type: Type.OBJECT,
          properties: { coveredInMaterials: { type: Type.BOOLEAN }, answer: { type: Type.STRING } },
          required: ['coveredInMaterials', 'answer'],
        },
      },
    }),
  );

  const parsed = JSON.parse((resp.text ?? '{}').trim()) as { coveredInMaterials?: boolean; answer?: string };
  const answerText = (parsed.answer ?? '').trim();
  const isCovered = Boolean(parsed.coveredInMaterials) && (retrieved[0]?.similarity ?? 0) >= 0.35;

  return {
    topicTitle, question, answer: answerText || 'Your uploaded materials do not cover this topic.', grounded: isCovered, citations: retrieved,
    pipelineTrace: { retrievalQuery, chunksScanned: totalScanned, chunksRetrieved: retrieved.length, topSimilarity: retrieved[0]?.similarity ?? 0, embeddingModel: EMBEDDING_MODEL, generationModel: GENERATION_MODEL },
  };
}
```

## `server/seedData.ts`

See `/server/seedData.ts` in the workspace for the pre-seeded Biology 201 syllabus, Campbell Chapters 1–4 study notes, Spring 2025 past paper, demo attempt, and initial revision plan (`alex.rivera@university.edu` / `gapfinder2026`).
