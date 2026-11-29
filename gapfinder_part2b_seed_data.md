# GapFinder AI — Part 2B: Pre-Seeded Dataset (`server/seedData.ts`)

Files included: `server/seedData.ts`.

---

## `server/seedData.ts`

```ts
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
```
