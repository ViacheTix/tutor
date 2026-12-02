# Архитектура Опции B (Резервная): Интеграция с `ArnaudGuiovanna/tutor-mcp`

**Статус:** Архитектурная заметка на будущее (для возможного перехода или сравнения с Опцией A)  
**Базовый репозиторий:** [repos/tutor-mcp](file:///home/viac/Documents/tutor/repos/tutor-mcp/README.md) (Go, лицензия MIT)

---

## 1. Зачем может понадобиться Опция B

Опция A оптимизирована под скорость, полный контроль над схемой SQLite и работу с пользовательскими материалами.  
**Опция B (`tutor-mcp`)** имеет смысл, если в будущем вам понадобится формальный математический движок когнитивного моделирования «из коробки»:
- **BKT (Bayesian Knowledge Tracing)** — вероятностная оценка владения каждым концептом с калибровкой уверенности.
- **Встроенный FSRS-5** — интервальное повторение на уровне концептов, интегрированное в общий выбор следующего задания (`prepare_pedagogical_turn`).
- **Версионируемый граф пререквизитов** — система не пустит к сложной теме, пока не закрыты базовые (или не пройдена диагностика переноса знаний).
- **Замороженные рубрики оценивания (`frozen rubrics`)** — протокол `prepare_assessment_attempt` → `submit_assessment_attempt` → `record_interaction`, не позволяющий LLM задним числом подгонять критерии оценки.
- **Нарративная память и метакогниция** — учёт эмоционального состояния/энергии (`record_affect`), самооценки калибровки (`calibration_check`), зон риска (`get_misconceptions`) и алертов готовности к экзамену (`MASTERY_READY`).

---

## 2. Как устроен `tutor-mcp` (по результатам анализа исходного кода)

1. **Профиль `--local` ([local.go](file:///home/viac/Documents/tutor/repos/tutor-mcp/local.go)):**
   - Работает по протоколу `stdio`.
   - Создаёт локальную SQLite БД и защищённое хранилище памяти в `~/.tutor-mcp/local/` (или в папке, переданной через `--data-dir`).
   - В локальном режиме открывает **57 MCP-инструментов** (41 учебный + 16 для управления программами/тренингами, см. [docs/mcp-tools.md](file:///home/viac/Documents/tutor/repos/tutor-mcp/docs/mcp-tools.md)).
2. **Изоляция по предметам:**
   - Каждый предмет оформляется как отдельный `domain` (`init_domain`, `manage_domain`, `set_domain_priority`).
   - Профиль и предпочтения хранятся через `update_learner_profile` (`language`, `objective`, `device`, `affect_baseline`) и `update_availability_model` (доступность, часовой пояс, предпочтения доступности).
3. **Чего в `tutor-mcp` НЕТ ([docs/architecture.md](file:///home/viac/Documents/tutor/repos/tutor-mcp/docs/architecture.md)):**
   - **Нет собственного хранилища/парсера пользовательских материалов** (PDF, презентаций, видеолекций). В документации прямо указано, что `tutor-mcp` хранит состояние ученика, а контент уроков и заданий генерирует сам ИИ-клиент.

---

## 3. Как реализовать Опцию B в Antigravity IDE

### Шаг 1. Установка бинарника `tutor-mcp` (без компилятора Go)
Поскольку `go` сейчас не установлен в `PATH`, проще всего поставить готовый релизный бинарник (например, `v0.7.3` / `v0.7.4`, описано в [docs/installation.md](file:///home/viac/Documents/tutor/repos/tutor-mcp/docs/installation.md#L16-L36)):

```bash
curl -fsSL https://raw.githubusercontent.com/ArnaudGuiovanna/tutor-mcp/main/scripts/install.sh -o /tmp/install-tutor.sh
TUTOR_MCP_VERSION=v0.7.4 TUTOR_MCP_INSTALL_DIR="$HOME/.local/bin" sh /tmp/install-tutor.sh
```
*(Либо установить `go >= 1.26.11` и собрать из `repos/tutor-mcp` командой `go build -o ~/.local/bin/tutor-mcp .`).*

### Шаг 2. Подключение в `~/.gemini/config/mcp_config.json`

```json
{
  "mcpServers": {
    "tutor": {
      "command": "/home/viac/.local/bin/tutor-mcp",
      "args": ["--local", "--data-dir", "/home/viac/Documents/tutor/data/tutor-mcp-local"]
    }
  }
}
```

### Шаг 3. Связка с пользовательскими материалами (из Опции A)
Чтобы `tutor-mcp` учил **строго по вашим учебникам, презентациям и лекциям**, нужно сохранить из Опции A:
1. Папку `materials/<subject-slug>/` и пайплайн `ingest-materials` (конвертация сканов/слайдов/видео в `parsed/*.md` + `assets/`).
2. Лёгкий FTS5-индексер (или встроенный поиск по `parsed/*.md` в рабочей директории средствами агента).
3. Скилл `.agents/skills/tutor-mcp-grounded/SKILL.md`, который:
   - при создании нового предмета читает оглавление `materials/<subject>/parsed/` и передаёт структуру тем и пререквизитов в `init_domain`;
   - на каждом ходу после вызова `prepare_pedagogical_turn(mode="activity")` обязывает агента сначала найти релевантный фрагмент в `materials/<subject>/parsed/` (и при необходимости открыть PNG слайда/страницы), и только потом формулировать объяснение, задание и замороженную рубрику для `prepare_assessment_attempt`.

---

## 4. Ограничения и компромиссы Опции B

1. **Высокие накладные расходы на контекст и вызовы инструментов:** протокол в [tools/prompt.go](file:///home/viac/Documents/tutor/repos/tutor-mcp/tools/prompt.go) требует последовательной цепочки на каждый шаг (`prepare_pedagogical_turn` → `prepare_assessment_attempt` → ответ пользователя → `submit_assessment_attempt` → `record_interaction` → `record_learning_event`), а также `idempotency_key` и `expected_revision`.
2. **Меньшая гибкость схемы предпочтений:** `update_learner_profile` хранит ограниченный набор полей (`device`, `objective`, `language`, `affect_baseline`); тонкие педагогические предпочтения придётся записывать в нарративную память (`update_learner_memory`), что менее детерминировано, чем явная таблица `preferences` в Опции A.
3. **Зато идеально для строгих экзаменов:** если потребуется формальная оценка прогресса, выявление заблуждений и строгая проверка переноса знаний (`transfer_challenge`), Опцию B можно подключить параллельно или вместо `tutor-state-mcp`.
