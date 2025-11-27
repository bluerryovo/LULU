# LULU
123
/*
MOLECULAR_ORBITAL_AI_GAME.jsx
Single-file React component (Tailwind CSS friendly)

What this is:
- A browser React component implementing an "AI-like" online game for teaching Molecular Orbital Theory.
- Adaptive quiz engine (difficulty adjusts to player performance), hint-generator, short explanatory chatbot using a built-in knowledge base and keyword matching.
- No external AI or API required — works offline in the browser. Optional hooks are included where you could plug in a real LLM later.

How to use:
1) Create a React app (Vite / Create React App) with Tailwind CSS enabled.
2) Place this file as a component (e.g. src/components/MOLECULAR_ORBITAL_AI_GAME.jsx).
3) Import and render <MolecularOrbitalAIGame /> in your App.

Features implemented:
- Group-play friendly: supports "teams" (you can enter team names) and a leader mode.
- Game modes: Practice (learn), Challenge (timed rounds), Video Script Helper (generates short script bullet points for a video scene).
- Adaptive difficulty (easy/medium/hard) that changes based on score streak.
- AI-ish Hint generator: extracts keywords from question and provides step hints or worked-out approach.
- Built-in question bank focusing on MO Theory (modifiable).

NOTE: This is intentionally self-contained and easy to read. Comments inside explain sections.
*/

import React, { useState, useEffect, useMemo, useRef } from "react";

export default function MolecularOrbitalAIGame() {
  // ---- Basic UI state ----
  const [teams, setTeams] = useState(["Team A"]);
  const [currentTeamIndex, setCurrentTeamIndex] = useState(0);
  const [leaderMode, setLeaderMode] = useState(false);
  const [mode, setMode] = useState("practice"); // practice | challenge | script
  const [difficulty, setDifficulty] = useState("easy");
  const [question, setQuestion] = useState(null);
  const [answerInput, setAnswerInput] = useState("");
  const [scoreboard, setScoreboard] = useState({});
  const [streak, setStreak] = useState(0);
  const [history, setHistory] = useState([]);
  const [timeLeft, setTimeLeft] = useState(0);
  const timerRef = useRef(null);
  const [showHint, setShowHint] = useState(false);
  const [chatLog, setChatLog] = useState([]);

  // ---- Simple question bank about Molecular Orbital Theory ----
  const QUESTION_BANK = useMemo(() => [
    { id: 1, difficulty: "easy", type: "mcq", q: "What is a bonding molecular orbital?", choices: ["An orbital with higher energy than atomic orbitals","An orbital that stabilizes the molecule when occupied","An orbital that causes repulsion between atoms"], a: 1, explain: "A bonding MO results from in-phase combination of atomic orbitals and stabilizes the molecule when occupied." },
    { id: 2, difficulty: "easy", type: "short", q: "How many electrons can a single molecular orbital hold?", a: "2", explain: "Each molecular orbital, like an atomic orbital, can hold up to 2 electrons with opposite spins." },
    { id: 3, difficulty: "medium", type: "mcq", q: "For O2, which molecular orbital is partially occupied leading to paramagnetism?", choices: ["sigma*2p","pi*2p","sigma2p"], a: 1, explain: "In O2 the two pi*2p orbitals are each singly occupied, causing paramagnetism." },
    { id: 4, difficulty: "medium", type: "short", q: "Write the electron configuration (MO) for H2 (use order: sigma1s, sigma*1s)", a: "sigma1s2", explain: "H2 has two electrons both occupying the bonding sigma1s orbital." },
    { id: 5, difficulty: "hard", type: "mcq", q: "Which factor most influences whether sigma2p or pi2p is higher in energy for diatomic molecules?", choices: ["Atomic number (Z) and s-p mixing","Temperature","External magnetic field"], a: 0, explain: "For lighter diatomics (like B2, C2, N2) s-p mixing reverses MO ordering; for heavier atoms it's different." },
    { id: 6, difficulty: "hard", type: "short", q: "Explain briefly why antibonding orbitals destabilize a molecule.", a: "Out-of-phase combination reduces electron density between nuclei leading to repulsion", explain: "Antibonding orbitals have nodes between nuclei reducing bonding electron density; occupying them weakens the bond." },
    // Add more questions as needed — encourage instructor to expand bank
  ], []);

  // ---- Scoring helpers ----
  useEffect(() => {
    // initialize scoreboard when team names change
    const init = {};
    teams.forEach((t) => (init[t] = { points: 0, correct: 0, wrong: 0 }));
    setScoreboard(init);
  }, [teams]);

  // ---- Question selection (adaptive) ----
  function pickQuestion(desiredDifficulty) {
    // Pick question matching desired difficulty; if none, fall back
    let pool = QUESTION_BANK.filter((q) => q.difficulty === desiredDifficulty);
    if (pool.length === 0) pool = QUESTION_BANK;
    const pick = pool[Math.floor(Math.random() * pool.length)];
    return JSON.parse(JSON.stringify(pick)); // clone
  }

  // Call when starting a round
  function startRound() {
    setShowHint(false);
    setAnswerInput("");
    const q = pickQuestion(difficulty);
    setQuestion(q);

    if (mode === "challenge") {
      setTimeLeft(difficulty === "easy" ? 30 : difficulty === "medium" ? 45 : 60);
      if (timerRef.current) clearInterval(timerRef.current);
      timerRef.current = setInterval(() => {
        setTimeLeft((t) => {
          if (t <= 1) {
            clearInterval(timerRef.current);
            handleSubmit();
            return 0;
          }
          return t - 1;
        });
      }, 1000);
    }
  }

  useEffect(() => {
    // Cleanup timer
    return () => {
      if (timerRef.current) clearInterval(timerRef.current);
    };
  }, []);

  // ---- Answer checking ----
  function handleSubmit() {
    if (!question) return;
    const team = teams[currentTeamIndex];
    let isCorrect = false;
    const raw = answerInput.trim();
    if (question.type === "mcq") {
      const chosenIndex = parseInt(raw, 10);
      isCorrect = chosenIndex === question.a;
    } else {
      // short answer check — fuzzy normalized compare
      const norm = normalizeText(raw);
      const target = normalizeText(question.a.toString());
      isCorrect = fuzzyIncludes(target, norm) || fuzzyIncludes(norm, target);
    }

    // Update scoreboard & streak
    setScoreboard((s) => {
      const copy = { ...s };
      if (!copy[team]) copy[team] = { points: 0, correct: 0, wrong: 0 };
      if (isCorrect) {
        copy[team].points += difficulty === "easy" ? 10 : difficulty === "medium" ? 20 : 30;
        copy[team].correct += 1;
      } else {
        copy[team].wrong += 1;
      }
      return copy;
    });

    setHistory((h) => [
      { team, question: question.q, answerGiven: raw, correct: isCorrect, correctAnswer: question.a },
      ...h,
    ]);

    if (isCorrect) {
      setStreak((s) => s + 1);
    } else {
      setStreak(0);
    }

    // adapt difficulty
    adaptDifficulty(isCorrect);

    // next team
    setCurrentTeamIndex((i) => (i + 1) % teams.length);

    // clear question
    setQuestion(null);
    setAnswerInput("");
    setShowHint(false);

    if (timerRef.current) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  }

  function adaptDifficulty(correct) {
    // Simple adaptive rule: streak increases difficulty
    if (correct) {
      if (streak >= 2) {
        setDifficulty((d) => (d === "easy" ? "medium" : d === "medium" ? "hard" : "hard"));
      }
    } else {
      // make it easier after a wrong
      setDifficulty("easy");
    }
  }

  // ---- Hint generator (simple heuristic AI) ----
  function generateHint(q) {
    if (!q) return "No question loaded.";
    // If short question with numeric/keyword answer, give step hints
    if (q.type === "short") {
      return `Hint: Think about the orbital ordering and electron pairing. Key idea - ${extractKeywords(q.q).slice(0,3).join(", ")}`;
    }
    if (q.type === "mcq") {
      // provide process-of-elimination guide
      return `Hint: Eliminate choices that contradict bonding/antibonding concept: ${q.choices.map((c,i) => `${i+1}) ${shorten(c)}`).join("; ")}`;
    }
    return "Try breaking the question into smaller parts: identify atoms, count electrons, then draw MOs.";
  }

  // ---- Small helper AI-chatbot using KB + keyword match ----
  const KNOWLEDGE_BASE = useMemo(() => ({
    "bonding molecular orbital": "Bonding MOs arise from in-phase overlap of AOs and increase electron density between nuclei.",
    "antibonding": "Antibonding MOs have a node between nuclei; occupying them reduces bond order.",
    "bond order": "Bond order = (electrons in bonding MOs - electrons in antibonding MOs)/2.",
    "paramagnetism": "Species with unpaired electrons (e.g., O2) show paramagnetism.",
    "s-p mixing": "s-p mixing affects MO energy ordering in lighter diatomics (B2, C2, N2).",
  }), []);

  function askAI(questionText) {
    // store chat
    setChatLog((c) => [...c, { from: "student", text: questionText }]);
    // simple matching
    const key = bestKBMatch(questionText, Object.keys(KNOWLEDGE_BASE));
    const response = key ? KNOWLEDGE_BASE[key] : fallbackExplain(questionText);
    setChatLog((c) => [...c, { from: "ai", text: response }]);
  }

  // ---- Utility functions ----
  function normalizeText(s) {
    return s.toLowerCase().replace(/[^a-z0-9]/g, "").trim();
  }

  function fuzzyIncludes(a, b) {
    // returns true if Levenshtein distance small or substring inclusion
    if (!a || !b) return false;
    if (a.includes(b) || b.includes(a)) return true;
    const d = levenshtein(a, b);
    return d <= Math.max(1, Math.floor(a.length * 0.2));
  }

  function levenshtein(a, b) {
    // simple DP
    const m = a.length, n = b.length;
    const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));
    for (let i = 0; i <= m; i++) dp[i][0] = i;
    for (let j = 0; j <= n; j++) dp[0][j] = j;
    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        const cost = a[i - 1] === b[j - 1] ? 0 : 1;
        dp[i][j] = Math.min(dp[i - 1][j] + 1, dp[i][j - 1] + 1, dp[i - 1][j - 1] + cost);
      }
    }
    return dp[m][n];
  }

  function extractKeywords(text) {
    // very naive keyword extraction: split and filter
    return (text || "").toLowerCase().split(/[^a-z0-9]+/).filter(w => w.length>2 && !["the","and","which","what","how","why","for"].includes(w));
  }

  function bestKBMatch(text, keys) {
    const words = extractKeywords(text);
    let best = null; let bestScore = 0;
    for (const k of keys) {
      const keyWords = k.split(/[^a-z0-9]+/).filter(Boolean);
      let score = 0;
      for (const w of words) if (keyWords.includes(w)) score++;
      if (score > bestScore) { bestScore = score; best = k; }
    }
    return bestScore>0 ? best : null;
  }

  function fallbackExplain(text) {
    // produce a short step-wise explanation scaffold
    const words = extractKeywords(text);
    return `Try these steps: 1) Identify atoms/orbitals mentioned (${words.slice(0,3).join(", ")}). 2) Count valence electrons. 3) Draw MO order. 4) Assign electrons and compute bond order.`;
  }

  function shorten(s, n=30) {
    return s.length>n? s.slice(0,n-1)+"...":s;
  }

  // ---- Team management UI helpers ----
  function addTeam() {
    setTeams((t) => [...t, `Team ${String.fromCharCode(65 + t.length)}`]);
  }
  function removeTeam(i) {
    setTeams((t) => t.filter((_, idx) => idx !== i));
  }

  // ---- Video script helper (generate short bullet script) ----
  function generateVideoScript() {
    // simple template generation from current question
    if (!question) return ["No current question — start a round to generate script ideas."];
    const k = extractKeywords(question.q).slice(0,5).join(", ");
    return [
      `Opening hook: Show an animation of atomic orbitals combining — mention: ${k}`,
      `Explain: define bonding vs antibonding with a clear visual.`,
      `Example: Walk through ${question.q} and show MO diagram.`,
      `Activity/Game: pause and let students predict outcome. Use poll/game mechanic.`,
      `Conclusion: recap key takeaways and give 1 practice question.`
    ];
  }

  // ---- Render ----
  return (
    <div className="p-6 max-w-4xl mx-auto">
      <h1 className="text-2xl font-bold mb-4">Molecular Orbital Theory — AI Learning Game</h1>

      <section className="mb-4 p-4 bg-white rounded-2xl shadow">
        <h2 className="font-semibold">Game Settings</h2>
        <div className="flex gap-3 mt-3 flex-wrap">
          <label className="flex items-center gap-2">Mode:
            <select value={mode} onChange={(e)=>setMode(e.target.value)} className="ml-2 p-1 rounded">
              <option value="practice">Practice</option>
              <option value="challenge">Challenge (timed)</option>
              <option value="script">Video Script Helper</option>
            </select>
          </label>

          <label className="flex items-center gap-2">Leader Mode:
            <input type="checkbox" checked={leaderMode} onChange={(e)=>setLeaderMode(e.target.checked)} className="ml-2" />
          </label>

          <label className="flex items-center gap-2">Difficulty:
            <select value={difficulty} onChange={(e)=>setDifficulty(e.target.value)} className="ml-2 p-1 rounded">
              <option value="easy">Easy</option>
              <option value="medium">Medium</option>
              <option value="hard">Hard</option>
            </select>
          </label>

          <button onClick={addTeam} className="ml-auto px-3 py-1 rounded bg-slate-100">Add Team</button>
        </div>

        <div className="mt-3">
          <label className="block text-sm font-medium">Teams (editable):</label>
          <div className="flex gap-2 mt-2 flex-wrap">
            {teams.map((t, i) => (
              <div key={i} className="flex items-center gap-2 bg-slate-50 p-2 rounded">
                <input value={t} onChange={(e)=>setTeams(prev => prev.map((x,idx)=> idx===i? e.target.value: x))} className="p-1 rounded" />
                <button onClick={()=>removeTeam(i)} className="text-sm text-red-500">x</button>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section className="mb-4 p-4 bg-white rounded-2xl shadow">
        <h2 className="font-semibold">Current Round</h2>
        <div className="mt-3">
          <div className="flex items-center gap-4">
            <div>Active team: <strong>{teams[currentTeamIndex]}</strong></div>
            {mode === "challenge" && <div>Time left: <strong>{timeLeft}s</strong></div>}
            <div>Difficulty: <strong>{difficulty}</strong></div>
            <div>Streak: <strong>{streak}</strong></div>
          </div>

          <div className="mt-4">
            {!question && (
              <div className="flex gap-2">
                <button onClick={startRound} className="px-3 py-1 rounded bg-indigo-500 text-white">Start Round</button>
                <button onClick={()=>{ const q = pickQuestion(difficulty); setQuestion(q); }} className="px-3 py-1 rounded bg-slate-100">Preview Question</button>
              </div>
            )}

            {question && (
              <div className="mt-3 p-3 border rounded">
                <div className="font-medium">Q: {question.q}</div>
                {question.type === 'mcq' && (
                  <ul className="mt-2 list-decimal list-inside">
                    {question.choices.map((c,idx)=> <li key={idx}><label><input type="radio" name="mcq" value={idx} onChange={(e)=>setAnswerInput(e.target.value)} /> <span className="ml-2">{c}</span></label></li>)}
                  </ul>
                )}

                {question.type === 'short' && (
                  <input className="mt-2 p-2 border rounded w-full" placeholder="Type answer here" value={answerInput} onChange={(e)=>setAnswerInput(e.target.value)} />
                )}

                <div className="mt-3 flex gap-2">
                  <button onClick={handleSubmit} className="px-3 py-1 rounded bg-green-500 text-white">Submit Answer</button>
                  <button onClick={()=>{ setShowHint(!showHint); }} className="px-3 py-1 rounded bg-yellow-100">{showHint? 'Hide' : 'Show'} Hint</button>
                  <button onClick={()=>{ setChatLog([]); askAI(question.q); }} className="px-3 py-1 rounded bg-slate-100">Ask AI about this Q</button>
                </div>

                {showHint && <div className="mt-3 p-2 bg-slate-50 rounded">{generateHint(question)}</div>}
              </div>
            )}

            {mode === 'script' && (
              <div className="mt-3 p-3 border rounded bg-amber-50">
                <h3 className="font-semibold">Video Script Bullets</h3>
                <ol className="list-decimal list-inside mt-2">
                  {generateVideoScript().map((s, i) => <li key={i}>{s}</li>)}
                </ol>
              </div>
            )}
          </div>
        </div>
      </section>

      <section className="mb-4 p-4 bg-white rounded-2xl shadow">
        <h2 className="font-semibold">AI Chatbot (Ask for explanations)</h2>
        <div className="mt-2">
          <ChatBox chatLog={chatLog} onAsk={askAI} />
        </div>
      </section>

      <section className="mb-4 p-4 bg-white rounded-2xl shadow">
        <h2 className="font-semibold">Scoreboard</h2>
        <div className="mt-3 grid grid-cols-2 gap-3">
          {Object.keys(scoreboard).map((t) => (
            <div key={t} className="p-3 border rounded">
              <div className="font-semibold">{t}</div>
              <div>Points: {scoreboard[t].points}</div>
              <div>Correct: {scoreboard[t].correct}</div>
              <div>Wrong: {scoreboard[t].wrong}</div>
            </div>
          ))}
        </div>
      </section>

      <section className="mb-4 p-4 bg-white rounded-2xl shadow">
        <h2 className="font-semibold">History (recent)</h2>
        <div className="mt-2">
          <ul className="list-disc list-inside">
            {history.slice(0,6).map((h, i)=>(
              <li key={i}>{h.team}: {shorten(h.question,60)} — <strong>{h.correct? 'Correct':'Wrong'}</strong></li>
            ))}
          </ul>
        </div>
      </section>

      <footer className="text-sm text-slate-500 mt-4">Tip: Expand QUESTION_BANK with more MO-specific items, diagrams, and image hints for richer gameplay.</footer>
    </div>
  );
}

// ---- Small ChatBox component ----
function ChatBox({ chatLog, onAsk }) {
  const [msg, setMsg] = useState("");
  return (
    <div>
      <div className="max-h-40 overflow-auto p-2 bg-slate-50 rounded">
        {chatLog.length===0 ? <div className="text-sm text-slate-400">No messages yet. Try asking "Why is O2 paramagnetic?"</div> : chatLog.map((c, i) => (
          <div key={i} className={`p-1 ${c.from==='ai' ? 'text-left':'text-right'}`}><strong>{c.from==='ai' ? 'AI:' : 'You:'}</strong> {c.text}</div>
        ))}
      </div>
      <div className="mt-2 flex gap-2">
        <input className="flex-1 p-2 border rounded" value={msg} onChange={(e)=>setMsg(e.target.value)} placeholder="Ask the AI..." />
        <button className="px-3 py-1 rounded bg-indigo-500 text-white" onClick={()=>{ if(msg.trim()){ onAsk(msg); setMsg(''); } }}>Ask</button>
      </div>
    </div>
  );
}
