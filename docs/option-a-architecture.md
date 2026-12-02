# Архитектура Опции A: Персональный ИИ-тьютор для Antigravity IDE

**Статус:** Проектная документация (текстовая фаза, до написания кода)  
**База решений:** Интервью `/grill-me` от 2026-12-02  
**Целевая среда:** Antigravity IDE (Linux, `RTX 3070 8GB`, `uv` + `python3` + `ffmpeg` + `pdftoppm`)

---

## 1. Обзор и цели системы

Опция A объединяет сильные стороны клонированных решений без тяжёлого протокольного оверхеда:
- **Педагогика из материалов** ([ai-study-tutor](file:///home/viac/Documents/tutor/repos/ai-study-tutor/skills/study-tutor/SKILL.md)): опора на загруженные учебники/лекции как на «истину первой инстанции», объяснение от базовых правил, малые шаги, 1 вопрос за раз.
- **Строгость проверки** ([socratic-tutor](file:///home/viac/Documents/tutor/repos/janestreet-agent_skills/socratic-tutor/SKILL.md)): диагностика старта, шкала мастерства `0–5` по подтемам, защита от случайного запуска при обычном вопросе, продвижение уровня только после 2+ независимых проверок.
- **Интервальное повторение** ([srs-mcp](file:///home/viac/Documents/tutor/repos/srs-mcp/srs_mcp/__init__.py)): оригинальный `srs-mcp` с алгоритмом FSRS (`srs.db`), без запуска Anki GUI.
- **Персистентная память о предметах, прогрессе и предпочтениях**: новый лёгкий MCP-сервер `tutor-state-mcp` на Python (`FastMCP` + `sqlite3` + `FTS5`) над локальной БД `data/tutor.db`.
- **Мультимодальный импорт материалов (`ingest`)**: поддержка сканов учебников (например, `DaF kompakt`, 307 стр.), PDF-презентаций с картинками, видео/аудио лекций (расширение `lecture-to-notes`) и текстовых/офисных документов.

---

## 2. Целевая структура рабочего пространства (`/home/viac/Documents/tutor`)

```text
/home/viac/Documents/tutor/
├── GEMINI.md                        # Всегда активные правила поведения тьютора в проекте
├── .agents/
│   ├── skills/
│   │   ├── personal-tutor/
│   │   │   └── SKILL.md             # Основной навык тьютора (адаптивные режимы + протокол БД)
│   │   └── ingest-materials/
│   │       ├── SKILL.md             # Инструкции по конвертации PDF/презентаций/видео/аудио
│   │       └── scripts/             # Python-пайплайны импорта (запускаются через uv)
│   └── workflows/                   # Быстрые сценарии /tutor, /ingest, /review (если нужно)
├── tutor_mcp_server/                # Новый MCP-сервер tutor-state-mcp (Python FastMCP)
│   ├── pyproject.toml
│   └── src/tutor_state_mcp/
├── data/
│   ├── tutor.db                     # SQLite: предметы, предпочтения, темы, сессии, FTS5-чанки
│   └── srs.db                       # SQLite: FSRS-карточки оригинального srs-mcp
├── materials/                       # Пользовательские материалы по предметам
│   └── <subject-slug>/              # например: german-daf/, molecular-biology/, rust/
│       ├── raw/                     # Оригиналы (PDF, MP4, MP3, PPTX, DOCX) — не изменяются
│       ├── parsed/                  # Чистые .md, разбитые по главам/модулям + index.json
│       └── assets/                  # PNG-слайды презентаций и ключевые кадры видеолекций
├── docs/
│   ├── option-a-architecture.md     # Этот документ
│   └── option-b-tutor-mcp.md        # Документация резервной Опции B
└── repos/                           # Клонированные референсные репозитории
```

Глобальный конфиг MCP в Antigravity IDE: `~/.gemini/config/mcp_config.json`.

---

## 3. Слой локальных баз данных и MCP-серверов

### 3.1. Сервер 1: `srs-mcp` (оригинальный репозиторий, без изменений кода)
- **Расположение кода:** `repos/srs-mcp/`
- **База:** `data/srs.db` (передаётся через `SRS_DB=/home/viac/Documents/tutor/data/srs.db`, `MCP_TRANSPORT=stdio`)
- **Как разделять предметы:** Поскольку в `srs-mcp` поле `deck` убрано из `add_card` ([002-decks.md](file:///home/viac/Documents/tutor/repos/srs-mcp/plans/002-decks.md)), тьютор обязан начинать текст `front` с единого префикса предмета из таблицы `subjects.slug`, например:
  - `[german-daf] Как образуется Perfekt от глагола fahren?`
  - `[molecular-biology] Какой фермент синтезирует РНК-праймер при репликации ДНК?`
- **Выборка по предмету:** `due_cards(q="[german-daf]", limit=20)`.

### 3.2. Сервер 2: `tutor-state-mcp` (новый сервер на Python `FastMCP` + `sqlite3` + `FTS5`)

#### Схема базы `data/tutor.db`

1. **`subjects`** — изолированные записи для каждого предмета:
   - `id` (INTEGER PK)
   - `slug` (TEXT UNIQUE — например `german-daf`, `molecular-biology`)
   - `name` (TEXT — отображаемое название)
   - `pedagogy_mode` (TEXT — `immersive_drill` | `socratic` | `guided_notes` | `mixed`)
   - `material_language` (TEXT — язык исходников, например `de`, `en`, `ru`)
   - `instruction_language` (TEXT — язык общения с тьютором, например `ru`)
   - `goal` (TEXT — текущая цель обучения, например *«Пройти A1–B1 по DaF kompakt»*)
   - `materials_dir` (TEXT)
   - `created_at`, `last_active_at` (TEXT ISO-8601)

2. **`preferences`** — актуальные глобальные и предметные предпочтения:
   - `id` (INTEGER PK)
   - `subject_id` (INTEGER NULLABLE FK -> `subjects.id`; `NULL` = глобальное предпочтение)
   - `key` (TEXT — `pace`, `chunk_size`, `explanation_style`, `strictness`, `error_correction_timing`, `math_format`, `use_mnemonics`)
   - `value` (TEXT)
   - `source` (TEXT — `explicit` | `inferred`)
   - `updated_at` (TEXT)
   - `UNIQUE(subject_id, key)` — при изменении пользователем стиля прямо в диалоге запись обновляется немедленно.

3. **`topics`** — карта подтем и прогресс внутри предмета:
   - `id` (INTEGER PK)
   - `subject_id` (INTEGER FK)
   - `parent_id` (INTEGER NULLABLE — для иерархии «Глава → Подтема»)
   - `title` (TEXT)
   - `mastery_level` (INTEGER `0..5` по шкале: 0 не знаком … 5 может объяснить/краевые случаи)
   - `verified_checks` (INTEGER — число независимых проверок на текущем уровне)
   - `status` (TEXT — `locked` | `active` | `shaky` | `mastered` | `skipped`)
   - `stumbling_blocks` (TEXT JSON/Markdown — конкретные ошибки и «узкие места»)
   - `source_refs` (TEXT — привязка к файлам/страницам/таймкодам в `materials`)
   - `last_reviewed_at` (TEXT)

4. **`materials`** — реестр добавленных пользовательских материалов:
   - `id` (INTEGER PK)
   - `subject_id` (INTEGER FK)
   - `title` (TEXT)
   - `media_type` (TEXT — `scan_pdf` | `slides_pdf` | `text_pdf` | `video` | `audio` | `markdown` | `code` | `office`)
   - `raw_path` (TEXT)
   - `parsed_md_path` (TEXT)
   - `assets_dir` (TEXT NULLABLE — папка с PNG слайдов/кадров)
   - `total_pages_or_duration` (TEXT)
   - `visual_enriched` (INTEGER `0/1` — расшифрованы ли картинки/схемы в Markdown)
   - `ingested_at` (TEXT)

5. **`material_chunks` + `material_chunks_fts` (SQLite FTS5)** — чтобы не загружать 307-страничный учебник в контекст целиком:
   - `id` (INTEGER PK)
   - `material_id` (INTEGER FK)
   - `subject_id` (INTEGER FK)
   - `section_title` (TEXT — например `Lektion 1: Hallo! Wie geht's?`)
   - `page_or_timestamp` (TEXT — например `pp. 12-15` или `14:20-18:45`)
   - `chunk_text` (TEXT)
   - `asset_paths` (TEXT JSON — список PNG страниц/слайдов для этого фрагмента)
   - Виртуальная таблица `FTS5` для мгновенного полнотекстового поиска по всем материалам конкретного предмета.

6. **`sessions`** — журнал учебных сессий (непрерывность между чатами):
   - `id` (INTEGER PK)
   - `subject_id` (INTEGER FK)
   - `started_at`, `ended_at` (TEXT)
   - `topics_covered` (TEXT JSON)
   - `summary` (TEXT — что усвоено, что осталось шатким)
   - `next_focus` (TEXT — с чего начать в следующий раз)

#### Набор инструментов MCP `tutor-state-mcp`
- **Предметы и предпочтения:**
  - `list_subjects()` / `create_subject(...)` / `get_subject_context(subject_slug)` (одним вызовом возвращает предмет, эффективные предпочтения `global + subject`, активные/шаткие темы, последний `next_focus` и список материалов)
  - `set_preference(key, value, subject_slug=None)`
- **Темы и прогресс:**
  - `upsert_topics(subject_slug, topics_list)`
  - `update_topic_progress(topic_id, mastery_level, verified_checks, status, stumbling_blocks)`
  - `get_skill_map(subject_slug)` (отдаёт данные для ASCII-карты прогресса)
  - `start_session(subject_slug)` / `close_session(session_id, summary, next_focus)`
- **Материалы и поиск:**
  - `register_material(...)` / `index_material_chunks(...)`
  - `search_materials(subject_slug, query, limit=5)` (поиск через FTS5 строго внутри указанного предмета)
  - `get_material_section(chunk_id)` / `save_visual_annotation(chunk_id, annotation_md)` (сохранение расшифровки картинок/слайдов, чтобы не перечитывать PNG повторно).

---

## 4. Мультиформатный пайплайн импорта материалов (`ingest`)

Пайплайн делится на 4 специализированные ветки в зависимости от типа источника. Оригиналы в `materials/<subject>/raw/` **никогда не изменяются**.

### 4.1. Сканы учебников и книг без текстового слоя (напр. `DaF kompakt`, 307 стр.)
**Проблема:** Текстовый слой отсутствует (`15` символов на `15` страниц), сложная вёрстка (диалоги в 2 колонки, таблицы спряжения, вставки, иллюстрации к заданиям).

**Решение (гибридный пайплайн):**
1. **Выбор локального Layout-OCR движка (на RTX 3070 8GB):**
   - **Основной вариант: `marker-pdf` (на базе `surya-ocr`)** или **`docling`** — понимают многоколоночность, таблицы, заголовки и автоматически экспортируют чистый Markdown + вырезанные иллюстрации/диаграммы в `assets/`.
   - **Резервный лёгкий вариант:** `tesseract` с языковыми пакетами (`deu`, `rus`, `eng`) + постобработка для простых одноколоночных сканов.
2. **Рендер страниц в PNG (`pdftoppm -r 150 -png`)** в `assets/pages/` (или ленивый рендер нужных страниц по запросу).
3. **Разбивка по главам / юнитам (`Lektion 1`, `Глава 2`)** в `parsed/` и индексация в `material_chunks_fts`.
4. **Работа с визуальными заданиями учебника:** Если в тексте задания есть отсылка к рисунку/комиксу/таблице, агент читает соответствующую страницу `assets/pages/page_XXX.png` своим мультимодальным зрением и записывает краткое текстовое описание картинки в `save_visual_annotation(...)`.

### 4.2. PDF-презентации с преобладанием изображений (мало текста, много схем)
**Проблема:** Простой OCR даёт лишь обрывки заголовков; вся суть лекции заложена в графиках, блок-схемах, формулах на картинках.

**Решение (рендер + инкрементальное визуальное обогащение):**
1. При импорте скрипт на базе `PyMuPDF` (`fitz`) + `pymupdf4llm`:
   - Рендерит **каждый слайд** целиком в PNG (`assets/slides/slide_001.png`, ...).
   - Извлекает имеющийся текст слайда (и заметки докладчика, если исходник `.pptx`) в `parsed/<deck>_slides.md` с якорями `![Слайд 1](../assets/slides/slide_001.png)`.
2. Индексирует слайды в `tutor.db` (`visual_enriched = 0`).
3. **Во время подготовки к уроку (или по команде `/ingest enrich <deck>`):**
   - Агент Antigravity батчами (по 5–10 слайдов за шаг) просматривает PNG-файлы слайдов, формулирует связное текстовое объяснение схем/графиков/связей, при необходимости сопоставляет их с другими материалами предмета (учебником/конспектом) и сохраняет результат прямо в `parsed/<deck>_slides.md` + `save_visual_annotation(...)` (`visual_enriched = 1`).
   - В дальнейших сессиях повторения тьютор уже опирается на обогащённый Markdown и обращается к PNG только при необходимости показать конкретную схему.

### 4.3. Видео- и аудиозаписи лекций и семинаров
**Проблема:** Имеющийся навык `lecture-to-notes` отлично транскрибирует речь через Whisper (CUDA), но теряет визуальную часть видео (новые слайды, формулы на доске, код на экране).

**Решение (расширение поверх `lecture-to-notes`):**
1. **Аудиодорожка → Whisper CUDA (`lecture-to-notes/scripts/transcribe.py`):** даёт таймкодированный `.transcript.md` с точными интервалами `[HH:MM:SS]`.
2. **Видеопоток → Детекция смены слайдов и дедупликация:**
   - Инструмент **`PySceneDetect`** (детектор `AdaptiveDetector` / `ContentDetector`) или `ffmpeg` фильтр смены сцен находит моменты переключения слайдов/доски.
   - Для отсечения дублей (например, лектор вернулся на слайд или шевелился курсор) используется перцептуальное хэширование (**`imagehash` / `pHash`** + порог расстояния Хэмминга) и/или структурное сходство (**SSIM** через `scikit-image`/`opencv-python-headless`).
   - Уникальные кадры сохраняются в `assets/frames/frame_00123s.png` с точным таймкодом.
3. **Временна́я склейка:** Python-скрипт объединяет транскрипт и кадры по таймкодам в единый `parsed/<lecture>.md`: в нужных местах текста вставляются ссылки вида `![Кадр 14:22](../assets/frames/frame_00862s.png)`.
4. Далее агент либо использует конспект как есть, либо дополнительно просматривает уникальные кадры для расшифровки формул/схем на доске (как в п. 4.2).

### 4.4. Текстовые документы, код, DOCX, PPTX, EPUB, HTML
- Конвертация через **`markitdown`** (или `pandoc` / `pymupdf4llm` для текстовых научных PDF — уже есть в `scientific-pdf-to-markdown`), прямая разбивка по заголовкам Markdown (`#`, `##`) и индексация в `material_chunks_fts`.

---

## 5. Педагогические режимы в `.agents/skills/personal-tutor/SKILL.md`

При старте сессии агент вызывает `get_subject_context(subject_slug)` и автоматически настраивает поведение под `pedagogy_mode` и `preferences`:

1. **`immersive_drill` (Иностранные языки — например, немецкий по *DaF kompakt*):**
   - Опора на лексику и грамматику конкретного юнита (`Lektion`) из `tutor.db`.
   - Практические диалоги, подстановки, перевод, разбор ошибок с объяснением правила из учебника, автоматическое добавление сложных слов/конструкций в `srs-mcp` (`add_card`).
2. **`socratic` (Программирование, алгоритмы, математика):**
   - Логика `janestreet/socratic-tutor`: минимум прямых лекций, максимум задач на предсказание вывода, поиск бага в примере, проектирование, «адвокат дьявола».
3. **`guided_notes` (Естественные науки, биология, лекции, презентации с картинками):**
   - Логика `blackpaired/ai-study-tutor`: выделение 3–5 базовых принципов темы → короткий чанк «почему так работает» + аналогия + опора на PNG слайда → 1 проверочный вопрос на применение → переформулировка при непонимании → добавление ключевых фактов в `srs-mcp`.
4. **`mixed`:** Гибкая комбинация, переключаемая по ходу диалога.

**Общие правила (из `GEMINI.md` и `SKILL.md`):**
- **Гарантия актуальности БД:** При любом изменении предпочтений пользователя в диалоге (например: *«давай помедленнее»*, *«меньше теории, больше практики»*, *«объясняй на русском, но термины оставляй на немецком»*) агент **сразу** вызывает `set_preference(...)`. После каждого завершённого юнита или в конце сессии — вызывает `update_topic_progress(...)` и `close_session(...)`.
- **Защита от перехвата быстрых вопросов:** Если пользователь задаёт разовый справочный вопрос, агент уточняет: нужен быстрый ответ или учебная сессия с записью в прогресс.

---

## 6. Что потребуется установить (по шагам перед запуском)

На машине уже есть: `uv`, `python3`, `ffmpeg`, `ffprobe`, `pdftoppm`, NVIDIA RTX 3070 (8 ГБ VRAM), а также CUDA Whisper (`lecture-to-notes`) и `pymupdf4llm` (`scientific-pdf-to-markdown`).

Дополнительно для полного пайплайна понадобится установить (через `uv` в изолированную среду проекта и системные пакеты Arch/Ubuntu — под ваш дистрибутив):

1. **Для `tutor-state-mcp` и `srs-mcp`:**
   - Ничего системного дополнительно не нужно — всё работает через `uv` (`fastmcp`, `fsrs`, встроенный `sqlite3` с поддержкой `FTS5`).
2. **Для сканов учебников (PDF без текста):**
   - `marker-pdf` (и/или `docling`) в отдельном Python-окружении для импорта (`uv tool install` или отдельная `.venv` для `ingest`, чтобы не утяжелять лёгкий MCP-сервер зависимостями PyTorch).
   - Опционально (как быстрый фолбэк для простого OCR): системный `tesseract` + языковые пакеты (`tesseract-data-deu`, `tesseract-data-rus`, `tesseract-data-eng`).
3. **Для видео-раскадровки и дедупликации слайдов:**
   - Python-пакеты в окружении `ingest`: `scenedetect[opencv]`, `imagehash`, `pillow`, `pymupdf`, `pymupdf4llm`, `markitdown[all]`.
4. **Для офисных форматов (фолбэк к `markitdown`):**
   - Опционально системный `pandoc`.
