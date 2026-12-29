# План разработки и обучения: `SecGuard` (DevSecOps & Go)

**Цель проекта:** Написать локальный AI-аудитор кода, `Dockerfile` и IaC-манифестов на Go с интеграцией локальной LLM (`Ollama` / `qwen3:8b`), параллельно закрыв матрицу вопросов для собеседований по **Go**, **DevOps** и **DevSecOps**.

---

## Базовые репозитории и документация

* **Вопросы по Go:** [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions)
* **Вопросы по DevOps / Linux / Сети / Docker / CI/CD:** [Swfuse/devops-interview (interview.md)](https://github.com)
* **Примеры и практика Go:** [Go by Example](https://gobyexample.com) и [Effective Go](https://go.dev)
* **Безопасность (AppSec / Docker / K8s):** [OWASP Docker Security Cheat Sheet](https://owasp.org) и [OWASP Kubernetes Security Cheat Sheet](https://owasp.org)

---

## Спринт 1. Фундамент Go + структура проекта

**Цель:** Заложить базу языка и скелет `SecGuard` (CLI-утилита и парсеры `Dockerfile` и `.yaml`).

### Теория (с точными разделами для поиска)
* **Горутины vs OS-потоки** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Общие вопросы` → *Вопрос 1*)
* **`interface{}` / `any`** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Общие вопросы` → *Вопрос 2*)
* **Слайсы: `len`, `cap`, underlying array** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Slices` → *Вопросы 1, 2, 4, 7*)
* **`append` и реаллокация** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Slices` → *Вопросы 3, 6, 9*)
* **Map: nil map, конкурентная запись** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Maps` → *Вопросы 1–5*)
* **`defer`, `panic`, `recover`** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Указатели` → *Вопрос 7*)
* **`context.Context` и таймауты** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Указатели` → *Вопрос 10*) и [Go by Example: Context](https://gobyexample.com)

### Практика
* Инициализировать репозиторий `secguard` (`go mod init secguard`)
* Структура:
  ```text
  cmd/secguard/
  internal/parser/
  internal/analyzer/
  internal/llm/
  internal/report/
  pkg/rules/
  ```
* CLI на `flag` или `cobra`: команда `scan <path>`
* Парсинг `Dockerfile` (построчно, без внешних зависимостей)
* Парсинг `.yaml` / `.yml` (IaC) через `gopkg.in/yaml.v3`

### Критерий готовности
* `secguard scan ./testdata` выводит список найденных файлов и базовую статистику

---

## Спринт 2. Парсеры, правила анализа и тестирование

**Цель:** Научиться извлекать структуру из `Dockerfile` и K8s-манифестов, проверять их статическими правилами и писать тесты.

### Теория (с точными разделами для поиска)
* **Строки: `len` vs `utf8.RuneCountInString`** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Работа со строками` → *Вопрос 2*)
* **`strings.Builder`** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Работа со строками` → *Вопрос 1*)
* **`strconv` и подстроки** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Работа со строками` → *Вопросы 4, 5*)
* **`errors` / `fmt.Errorf` с `%w`** — [Go by Example: Errors](https://gobyexample.com)
* **Тестирование табличными тестами** — [Go by Example: Testing and Benchmarking](https://gobyexample.com)

### Практика
* Парсер `Dockerfile`:
  * инструкции `FROM`, `RUN`, `COPY`, `USER`, `EXPOSE`
  * вычисление эффективного пользователя (последний `USER`)
* Парсер Kubernetes-манифестов:
  * `securityContext`, `privileged`, `runAsNonRoot`, `readOnlyRootFilesystem`
* Модуль `pkg/rules`:
  * правило `Dockerfile:root-user`
  * правило `K8s:privileged-container`
  * правило `K8s:missing-security-context`
* Вывод: `[]Finding{File, Line, RuleID, Severity, Message}`

### Критерий готовности
* На тестовых манифестах правила срабатывают корректно
* Покрытие тестами парсеров ≥ 70% (`go test -cover ./...`)

---

## Спринт 3. Интеграция с локальной LLM (Ollama) и конкурентность

**Цель:** Добавить AI-анализ поверх эвристик через локальную `qwen3:8b` и распараллелить сканирование.

### Теория (с точными разделами для поиска)
* **HTTP-клиент (`net/http`) и `httptest`** — [Go by Example: HTTP Client](https://gobyexample.com) и раздел *Сети* в [Swfuse/devops-interview (interview.md)](https://github.com)
* **Таймауты и `context.WithTimeout`** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Указатели` → *Вопрос 10*)
* **JSON-сериализация (`encoding/json`)** — [Go by Example: JSON](https://gobyexample.com)
* **Горутины, каналы и Worker Pool** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Goroutines и Channels` → *Вопросы 1–10*) и [Go by Example: Worker Pools](https://gobyexample.com)

### Практика
* Клиент Ollama (`internal/llm`):
  * endpoint `POST http://localhost:11434/api/generate`
  * модель `qwen3:8b` (с `"think": false`, `"format": "json"`)
  * интерфейс `Analyzer`: `Analyze(ctx, codeSnippet) (LLMResponse, error)` + `MockAnalyzer` для тестов
* Обогащение `Finding` полем `AIReason` (опционально)
* Флаг `--ai` для включения LLM-анализа

### Критерий готовности
* `secguard scan ./testdata --ai` возвращает findings с AI-объяснением
* При недоступной Ollama — graceful degradation (работают только эвристики без падения)

---

## Спринт 4. Отчётность и CLI-полировка

**Цель:** Сделать инструмент пригодным для реального использования в терминале и CI-пайплайнах.

### Теория (с точными разделами для поиска)
* **`text/template` / `html/template` и XSS** — [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (раздел `Работа со строками` → *Бонусный вопрос*) и [Go by Example: Text Templates](https://gobyexample.com)
* **`os.Stdout` / `os.Stderr` и файловые дескрипторы** — раздел *Linux* в [Swfuse/devops-interview (interview.md)](https://github.com)
* **Exit codes и сигналы ОС** — [Go by Example: Exit](https://gobyexample.com) и [Go by Example: Signals](https://gobyexample.com)
* **`flag` (субкоманды, флаги)** — [Go by Example: Command-Line Flags](https://gobyexample.com)

### Практика
* Форматы вывода:
  * `--format text` (человекочитаемый)
  * `--format json`
  * `--format sarif` (упрощённый, для интеграции в GitHub Security)
* Фильтрация по severity: `--min-severity high`
* Игнорирование путей: `--ignore "vendor/**,testdata/**"`
* Коды возврата:
  * `0` — findings нет
  * `1` — findings есть (работает как Security Gate)
  * `2` — ошибка выполнения

### Критерий готовности
* `secguard scan . --format json --min-severity medium` выводит валидный JSON
* Интеграция в `Makefile` или простой CI-скрипт

---

## Спринт 5. DevOps / DevSecOps-обвязка

**Цель:** Закрыть инфраструктурную и безопасную часть матрицы собеседований.

### Теория (с точными разделами для поиска)
* **Многоступенчатая сборка `Dockerfile` и слои** — раздел *Docker* в [Swfuse/devops-interview (interview.md)](https://github.com) и [Docker Docs: Multi-stage builds](https://docker.com)
* **`distroless` / `scratch` и запуск от `non-root`** — [OWASP Docker Security Cheat Sheet](https://owasp.org)
* **Сканирование образов (`trivy`) и SAST (`gosec`)** — раздел *CI/CD* в [Swfuse/devops-interview (interview.md)](https://github.com)
* **Безопасность K8s и IaC (`checkov`)** — раздел *Kubernetes* в [Swfuse/devops-interview (interview.md)](https://github.com) и [OWASP Kubernetes Security Cheat Sheet](https://owasp.org)
* **Секреты в коде (`gitleaks`)** — [OWASP Secrets Management Cheat Sheet](https://owasp.org)
* **GitHub Actions: матрица, кэш, артефакты** — [GitHub Docs: Workflows](https://github.com)

### Практика
* `Dockerfile` для `SecGuard`:
  * stage 1: `golang:1.22-alpine` (`CGO_ENABLED=0`) — сборка
  * stage 2: `gcr.io/distroless/static-debian12:nonroot` — runtime от непривилегированного пользователя
  * `COPY --from=builder /secguard /secguard`
* `Makefile`: `build`, `test`, `lint`, `docker-build`, `scan`
* GitHub Actions workflow (`.github/workflows/devsecops.yml`):
  * `gitleaks` (поиск секретов в коммитах)
  * `go test -race ./...` и `golangci-lint run`
  * `gosec ./...` (SAST для Go)
  * `docker build` + `trivy image --exit-code 1 --severity CRITICAL secguard:latest`
* `SECURITY.md` с описанием модели угроз и ограничений

### Критерий готовности
* Образ `secguard` собирается и запускается
* `trivy image` не показывает critical-уязвимостей в runtime-слое
* CI проходит зелёным на push в `main`

---

## Спринт 6. Матрица собеседований + финальный проект

**Цель:** Систематизировать знания и довести `SecGuard` до портфолио-состояния.

### Матрица вопросов (с точными источниками)

| Область | Тема | Где читать (источник и раздел) | Статус |
| :--- | :--- | :--- | :---: |
| Go | Горутины, каналы, context | [yakomisar/golang-questions](https://github.com/yakomisar/golang-questions) (`Goroutines и Channels`, `Указатели` → Вопрос 10) | ☐ |
| Go | Слайсы, map, строки | yakomisar/golang-questions (Slices, Maps, Работа со строками) | ☐ |
| Go | defer/panic/recover, GC | yakomisar/golang-questions (Указатели → Вопрос 7, Общие вопросы → Вопросы 4–6) | ☐ |
| Go | Конкурентность (WaitGroup, Mutex) | yakomisar/golang-questions (Указатели → Вопросы 8–9, Goroutines и Channels → Вопрос 6) | ☐ |
| DevOps | Docker multi-stage и сети | Swfuse/devops-interview (interview.md) (разделы Docker, Сети, Linux) | ☐ |
| DevSecOps | Сканирование образов и SAST | trivy и gosec в CI + OWASP Docker Security Cheat Sheet | ☐ |
| DevSecOps | IaC-правила и K8s Security | pkg/rules + OWASP Kubernetes Security Cheat Sheet | ☐ |
| DevSecOps | Секреты в коде и CI | gitleaks в CI + OWASP Secrets Management Cheat Sheet | ☐ |