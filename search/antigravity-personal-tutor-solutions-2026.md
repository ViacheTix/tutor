---
query: "GitHub repos, codebases, or solutions easily implemented for Antigravity IDE (skills, workflows, MCP) as a personal tutor with local DB, up-to-date progress/preferences, multi-subject support, and custom user materials"
date: 2026-11-26
temporal_context: 2026
status: completed
languages_searched:
  - en
  - ru
sources_retrieved_count: 22
---

# Deep Research Report: Personal AI Tutor Solutions for Antigravity IDE (November 2026)

## 1. Verbatim Quotes / Цитаты первоисточников

- **ArnaudGuiovanna/tutor-mcp (`github.com` / `tutor-mcp.dev`)**: "Tutor MCP (`tutor-mcp` / `tutor-mcp.dev`) is an open-source Model Context Protocol (MCP) server created by Arnaud Guiovanna that turns any LLM into an Intelligent Tutoring System (ITS) based on cognitive science... SQLite is used locally by the MCP client/server setup to store your learning history, course states, user progress, and session context without requiring an external database setup or separate account."
- **janestreet/agent_skills (`github.com`)**: "Implements a personal Socratic tutor that shifts an AI agent away from direct lecturing and toward the maieutic (question-and-answer) method. It builds a 0–5 skill map across 4–10 subskills, runs an initial diagnostic, and drives true conceptual mastery through guided reasoning."
- **blackpaired/ai-study-tutor (`github.com`)**: "Transforms local lecture notes, PDFs, or text documents into step-by-step interactive lessons. It parses materials into core rules, breaks content into small logical chunks ('why' -> derive -> check understanding), and saves progress locally."
- **bevibing/tutor-skills (`github.com`)**: "Designed to ingest codebases or document libraries via a quick install (`npx skills add`) to generate structured Obsidian-compatible study vaults, concept-level progress tracking, and active recall quizzes."
- **klutometis/srs-mcp (`github.com`)**: "An agent-agnostic, headless MCP server for spaced-repetition learning built entirely around FSRS and a lightweight SQLite backend. It bypasses the need for an Anki GUI, Xvfb, or AnkiConnect. It allows any AI agent to author cards, check what's due (`due_cards`), grade recall using standard FSRS ratings (`grade_card`), and track stats directly via tools."
- **pavlenkovit/vibeling-tutor (`github.com`)**: "ИИ-репетитор иностранных языков, который работает прямо внутри интерфейсов с поддержкой MCP (например, Claude Code, Cursor, VS Code, ChatGPT)... Настройки лежат в локальных Markdown-файлах (`profile.md`, `progress.md`), а данные синхронизируются через MCP-сервер."
- **helixnow/deep-student (`github.com`)**: "An open-source, local-first AI learning workbench designed for deep study, exam prep, and customized tutoring. It relies heavily on local storage, utilizing SQLite, LanceDB, and local flat files to securely manage your materials, notes, chats, and indexes right on your machine."
- **lynote-ai/ai-tutor (`github.com`)**: "Operates locally via Docker/SQLite configurations, parsing various materials (PDFs, Markdown files, Word docs, transcripts, etc.) into text-based learning segments while keeping user files secure and private. Enforces strict grounding—the AI tutor is structured to only teach and quiz based on exact sentences it can quote directly from your source material."
- **basic-memory (`basicmemory.com`)**: "An open-source, local-first memory tool that stores information as plain Markdown files (`~/basic-memory`) which double as an Obsidian-compatible vault. It indexes your notes using local embeddings and leverages wikilinks/observations to form a traversable semantic knowledge graph."

## 2. Synthesized Summary / Синтезированный итог

There is no single official "Antigravity Tutor" plugin out of the box, **but** Antigravity IDE natively supports `SKILL.md` agent skills (`~/.gemini/antigravity/skills/`), `.agent/rules/`, workflows, and **MCP (Model Context Protocol)** servers. By combining an open-source **`SKILL.md` tutor skill** (such as `janestreet/agent_skills`, `blackpaired/ai-study-tutor`, or `bevibing/tutor-skills`) with a **local SQLite-backed MCP server** (such as `ArnaudGuiovanna/tutor-mcp`, `klutometis/srs-mcp`, or `basic-memory`), you can build a multi-subject personal tutor inside Antigravity IDE that tracks per-subject progress in a local database and references your own local materials (PDFs, Markdown, codebases). For standalone local-first apps outside the IDE, projects like `helixnow/deep-student` and `lynote-ai/ai-tutor` provide full-featured SQLite + custom-material workbenches.

## 3. Selected Solutions & Sources / Отобранные решения и источники

### Category A: Drop-in `SKILL.md` Tutor Skills (Easiest to Implement in Antigravity IDE)
1. **Jane Street Socratic Tutor (`janestreet/agent_skills` — `socratic-tutor/SKILL.md`)**
   - **Core Solution**: Maieutic Socratic tutoring skill; builds a 0–5 skill map across 4–10 subskills, runs diagnostics, asks one question at a time, and performs spaced review.
   - **Source Link**: `https://github.com/janestreet/agent_skills` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Pure `SKILL.md` prompt logic; does not include a built-in SQLite database unless paired with an MCP server or local file persistence.
2. **AI Study Tutor (`blackpaired/ai-study-tutor` — `skills/study-tutor/SKILL.md`)**
   - **Core Solution**: Ingests local lecture notes, PDFs, or text documents into step-by-step interactive lessons and saves progress locally.
   - **Source Link**: `https://github.com/blackpaired/ai-study-tutor` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: File-based local progress rather than a relational SQLite DB.
3. **Tutor Skills & StudyVault (`bevibing/tutor-skills`)**
   - **Core Solution**: Installable via `npx skills add`; ingests codebases, PDFs, or document libraries into an Obsidian-compatible StudyVault with concept-level progress tracking and active recall quizzes.
   - **Source Link**: `https://github.com/bevibing/tutor-skills` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Uses Obsidian-compatible Markdown vaults rather than SQLite.
4. **Guided Learning (`static-var/guided-learning` — `skills/guided-learning/SKILL.md`)**
   - **Core Solution**: Turn-by-turn guided tutor that compiles a lesson checklist, presents small explanations with visual aids (ASCII/Mermaid/tables), and tests understanding with edge-case prompts.
   - **Source Link**: `https://github.com/static-var/guided-learning` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Designed primarily for technical/coding concepts; no built-in DB.
5. **Faculty Curriculum Skills (`lonlydwolf/skills` — `skills/faculty/`)**
   - **Core Solution**: Multi-role educational framework with separate `SKILL.md` files for advisor, teacher, tutor, librarian, and conceptual explainer.
   - **Source Link**: `https://github.com/lonlydwolf/skills` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Requires coordinating multiple skill roles.

### Category B: Local-DB MCP Servers for Tutoring, Memory & Spaced Repetition
6. **Tutor MCP (`ArnaudGuiovanna/tutor-mcp` / `tutor-mcp.dev`)**
   - **Core Solution**: Open-source MCP server turning any LLM into an Intelligent Tutoring System (ITS) using a **local SQLite database** for learning history, course states, user progress, and session context.
   - **Source Link**: `https://github.com/ArnaudGuiovanna/tutor-mcp` (`GitHub`) / `https://tutor-mcp.dev/` (`Docs`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Focused on ITS state and cognitive science; pair with workspace files for custom textbook/PDF ingestion.
7. **SRS MCP (`klutometis/srs-mcp`)**
   - **Core Solution**: Headless, agent-agnostic spaced-repetition MCP server built on **FSRS** and a **lightweight SQLite backend**. Exposes `due_cards`, `grade_card`, and deck/card creation tools.
   - **Source Link**: `https://github.com/klutometis/srs-mcp` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Focuses on spaced repetition flashcards; pair with a `SKILL.md` tutor for full lesson delivery.
8. **Flashcards MCP (`zcsabbagh/flashcards-mcp`)**
   - **Core Solution**: `npx flashcards-mcp` server with **FSRS-5** scheduling, interactive terminal/card UI, image support, and ElevenLabs TTS.
   - **Source Link**: `https://github.com/zcsabbagh/flashcards-mcp` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Node.js/npm based; TTS requires ElevenLabs API key if enabled.
9. **Engram (`bestnite/engram`)**
   - **Core Solution**: Self-hosted Go + Svelte 5 spaced-repetition service with a native **FSRS v6 MCP server**, supporting cloze, multiple choice, and LaTeX/MathJax.
   - **Source Link**: `https://github.com/bestnite/engram` (`GitHub`)
   - **Publication Date**: 2025–2026
   - **Nuances & Limitations**: Full web service + MCP; heavier than a single-file SQLite MCP.
10. **Anka (`meichuanyi/anka`)**
    - **Core Solution**: Rust-core AI-native spaced repetition tool with **FSRS scheduling** and native MCP compatibility, supporting `.apkg` imports.
    - **Source Link**: `https://github.com/meichuanyi/anka` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Newer Rust ecosystem tool.
11. **Anki MCP Server (`ankimcp/anki-mcp-server` / `shivros/ankimcp`)**
    - **Core Solution**: Connects AI agents to desktop Anki (either via Node.js STDIO or Anki Addon `124672614`) to fetch due cards, create cards, and log reviews.
    - **Source Link**: `https://github.com/ankimcp/anki-mcp-server` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Requires Anki desktop app to be installed/running.
12. **Vibeling Tutor (`pavlenkovit/vibeling-tutor`)**
    - **Core Solution**: MCP-enabled language tutor storing user preferences and progress in local Markdown (`profile.md`, `progress.md`) synced via MCP.
    - **Source Link**: `https://github.com/pavlenkovit/vibeling-tutor` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Tailored to language learning, though the pattern generalizes to any subject.
13. **Basic Memory (`basicmemory.com`)**
    - **Core Solution**: Local-first MCP memory tool storing plain Markdown files (`~/basic-memory`) indexed with local embeddings into a traversable semantic knowledge graph.
    - **Source Link**: `https://basicmemory.com` (`Docs`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: General knowledge graph MCP; requires a tutor skill/prompt to enforce pedagogical structure.
14. **SQLite MCP (`mcp-server-sqlite` + `sqlite-vec`)**
    - **Core Solution**: Direct local SQLite database MCP server for custom schemas (e.g., `subjects`, `topics`, `progress`, `user_preferences`, `materials`).
    - **Source Link**: Listed on `mcpmarket.com` (`Docs`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: General-purpose DB MCP; you define the schema or let the agent create it.
15. **Obsidian MCP (`obsidian-mcp`)**
    - **Core Solution**: Exposes local Obsidian vaults to AI agents for reading/writing notes, traversing links, and organizing study materials.
    - **Source Link**: Listed on `mcpmarket.com` / `obsidian.md` (`Docs`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Requires Obsidian vault structure.

### Category C: Standalone Local-First AI Tutor Workbenches (Reference Architectures / Separate Apps)
16. **Deep Student (`helixnow/deep-student`)**
    - **Core Solution**: Open-source, local-first AI learning workbench using **SQLite**, **LanceDB**, and local files. Supports multi-subject study, PDF/textbook ingestion, FSRS-6/7 flashcards, mind maps, and exact-page-citing tutor.
    - **Source Link**: `https://github.com/helixnow/deep-student` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Standalone app rather than an Antigravity IDE skill.
17. **Lynote AI Tutor (`lynote-ai/ai-tutor`)**
    - **Core Solution**: Self-hosted/local tutor (Docker/SQLite) that parses PDFs, Markdown, Word, `.pptx`, and transcripts, enforcing strict grounding to exact quotes from your materials.
    - **Source Link**: `https://github.com/lynote-ai/ai-tutor` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Standalone Docker/web app.
18. **UniHelperProMax (`Nimaj2002/UniHelperProMax`)**
    - **Core Solution**: Local-first desktop workspace (Electron/React/FastAPI/**SQLite**) with per-class Markdown notes, PDF annotations, and local AI chat tutor.
    - **Source Link**: `https://github.com/Nimaj2002/UniHelperProMax` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Standalone desktop app.
19. **OpenTutor (`zijinz456/OpenTutor` / `Open-TutorAi/open-tutor-ai-CE`)**
    - **Core Solution**: Local block-based adaptive learning workspace supporting custom material uploads, quizzes, flashcards, and offline LLMs (Ollama/LM Studio).
    - **Source Link**: `https://github.com/Open-TutorAi/open-tutor-ai-CE` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Standalone app.
20. **TeachMeCoding (`liangxiao777/TeachMeCoding`)**
    - **Core Solution**: Local-first AI coding tutor generating roadmaps, lessons, and code evaluations.
    - **Source Link**: `https://github.com/liangxiao777/TeachMeCoding` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: Focused on programming.

### Category D: Antigravity IDE Skills & Workflows Ecosystem
21. **Antigravity Skills Collections (`rmyndharis/antigravity-skills` & `krishnakanthb13/antigravity_global_skills`)**
    - **Core Solution**: Community `SKILL.md` repositories showing how to package and install global skills into `~/.gemini/antigravity/skills/` and workspace `.agent/rules/`.
    - **Source Link**: `https://github.com/rmyndharis/antigravity-skills` / `https://github.com/krishnakanthb13/antigravity_global_skills` (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: General skill collections, not tutor-specific, but provide the exact packaging pattern for Antigravity IDE.
22. **Antigravity Workflows (`antigravity-workflows`)**
    - **Core Solution**: Stack-agnostic workflow installer (`npx antigravity-workflows install`) for slash-command prompt macros in Antigravity IDE.
    - **Source Link**: `https://github.com` (search result for `antigravity-workflows`) (`GitHub`)
    - **Publication Date**: 2025–2026
    - **Nuances & Limitations**: General workflow framework.

## 4. Search Methodology & Audit Trail
- **Queries executed**:
  1. `"Antigravity" IDE tutor skill OR workflow OR learning github`
  2. `site:github.com "personal tutor" AI local database sqlite OR markdown materials`
  3. `site:github.com "mcp" server tutor OR learning OR flashcards OR "spaced repetition" OR anki`
  4. `site:github.com "SKILL.md" tutor OR learning OR study OR teacher`
  5. `AI personal tutor local-first sqlite custom materials multi-subject github 2025 2026`
  6. `ИИ репетитор локальная база данных обучение github OR mcp`
  7. `"tutor-mcp.dev" OR "tutor-mcp" github sqlite`
  8. `"blackpaired/ai-study-tutor" OR "bevibing/tutor-skills" OR "janestreet/agent_skills" "socratic-tutor"`
  9. `"basic-memory" mcp OR "mcp-server-sqlite" OR "obsidian-mcp" learning tutor knowledge graph`
  10. `"fsrs" mcp server OR "spaced repetition" mcp github 2025 2026`
- **Sources analyzed**: 22 distinct GitHub repositories, MCP servers, and documentation sites across English and Russian search results.
