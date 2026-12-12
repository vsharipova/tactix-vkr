# Лабораторная работа №3. Принципы проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Шарипова Виктория Олеговна |
| **Группа** | РИС-23-3 |
| **Вариант** | ВКР — «Разработка интеллектуальной системы поддержки тренировочного процесса спортсмена-стрелка» |
| **Ссылка на работу №1** | https://github.com/vsharipova/tactix-vkr/blob/lab-1/Lab%20Work%20№1/docs/LAB_1_REPORT.md |
| **Ссылка на работу №2** | https://github.com/vsharipova/tactix-vkr/blob/lab-2/Lab%20Work%20№2/docs/LAB_2_REPORT.md |
| **Хранилище** | https://github.com/vsharipova/tactix-vkr |
| **Выбранный вариант использования** | ВИ-06 [ФТ-06] Персональные рекомендации |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

---

## Краткое описание выбранного варианта использования

Выбран ВИ-06 [ФТ-06] «Персональные рекомендации» - это самый насыщенный деловой логикой сценарий системы «TactiX»: он собирает данные из учета матчей/тренировок (ФТ-02, ФТ-03), аналитики (ФТ-05), брифингов (ФТ-04), обращается к ИИ-модулю рекомендаций (ФТ-06, ФТ-08) и сохраняет результат в план тренировочного цикла (ФТ-09). В сценарии участвуют компоненты `RecommendationController`, `RecommendationService`, `AnalyticsService`, `RecommendationRepository`, `RecommendationEngine` (предметная область) и внешний `AI Inference Service`. Именно здесь проще всего показать сквозной срез через все слои (контроллер - служба - домен - хранилище - БД) и продемонстрировать принципы проектирования.

---

## 1. Диаграмма контейнеров

Использована диаграмма контейнеров из ЛР №2. Для детализации выбран контейнер **API Backend** (ASP.NET Core 8) - он реализует ВИ-06 и оркестрирует вызов AI Inference Service.

![Диаграмма контейнеров](./02-containers.png)

**Детализируемый контейнер:** `API Backend` (ASP.NET Core 8, C#). Внутри него далее выделяются компоненты, участвующие в ВИ-06: `RecommendationController`, `RecommendationService`, `RecommendationEngine`, `AnalyticsService`, `RecommendationRepository`, `AIClient`. Связь с контейнером `AI Inference Service` идёт через `AIClient` (gRPC), связь с `Database` - через `RecommendationRepository` (EF Core).

---

## 2. Диаграмма компонентов

![Диаграмма компонентов](./03-components-api.png)

| № | Компонент | Роль | Функциональное требование | Файл с кодом |
|---|---|---|---|---|
| [1] | `RecommendationController` | Controller | ФТ-06 | `RecommendationController.cs` |
| [2] | `RecommendationService` | Application Service | ФТ-06, ФТ-08 | `RecommendationService.cs` |
| [3] | `RecommendationEngine` | Domain Service (предметная область) | ФТ-06 | `RecommendationEngine.cs` |
| [4] | `AnalyticsService` | Domain Service | ФТ-05 | `AnalyticsService.cs` |
| [5] | `RecommendationRepository` | Repository | - | `RecommendationRepository.cs` |
| [6] | `AIClient` | Integration (внешний адаптер) | ФТ-06, ФТ-08 | `Integrations/AIClient.cs` |
| [7] | `IRecommendationRepository` | Repository Interface (DIP) | - | `IRecommendationRepository.cs` |
| [8] | `IAIRecommendationClient` | Integration Interface (DIP) | - | `IAIRecommendationClient.cs` |

---

## 3. Диаграмма последовательностей

Показан сценарий ВИ-06 «Персональные рекомендации»: от запроса мобильного клиента до возврата списка рекомендаций. Использованы действительные компоненты модели C4 из п.2. Есть альтернативная ветвь `alt` - недостаточно данных для рекомендаций.

![Диаграмма последовательности](./sequence_api.png)

## 4. Модель базы данных

Модель содержит 5 сущностей, покрывающих сценарий ВИ-06 «Персональные рекомендации».

![Базы данных](./docs/db-classes.png)

```mermaid
erDiagram
    USERS ||--o{ MATCHES : "проводит"
    USERS ||--o{ TRAININGS : "проводит"
    USERS ||--o{ BRIEFINGS : "создаёт"
    USERS ||--o{ RECOMMENDATIONS : "получает"
    BRIEFINGS ||--o{ MATCHES : "используется в"
    BRIEFINGS ||--o{ TRAININGS : "используется в"
    RECOMMENDATIONS }o--|| BRIEFINGS : "ссылается на"

    USERS {
        uuid id PK
        string email UK "NOT NULL"
        string password_hash "NOT NULL"
        string role "NOT NULL"
        timestamp created_at "NOT NULL"
    }
    MATCHES {
        uuid id PK
        uuid user_id FK "NOT NULL"
        uuid briefing_id FK "NULL"
        date match_date "NOT NULL"
        float hit_factor "NOT NULL"
        int time_ms "NOT NULL"
        int hits "NOT NULL"
    }
    TRAININGS {
        uuid id PK
        uuid user_id FK "NOT NULL"
        uuid briefing_id FK "NULL"
        date training_date "NOT NULL"
        string type "NOT NULL"
        float hit_factor "NULL"
        int time_ms "NULL"
    }
    BRIEFINGS {
        uuid id PK
        uuid user_id FK "NOT NULL"
        string name "NOT NULL"
        json layout "NOT NULL"
        timestamp created_at "NOT NULL"
    }
    RECOMMENDATIONS {
        uuid id PK
        uuid user_id FK "NOT NULL"
        uuid briefing_id FK "NULL"
        string text "NOT NULL"
        string source "NOT NULL"
        timestamp created_at "NOT NULL"
    }

## 5. Применение основных принципов разработки

## 5. Применение основных принципов разработки

Ниже представлен сквозной срез варианта использования **ВИ-06 [ФТ-06] Персональные рекомендации** через все слои (Controller - Service - Domain - Repository - DB + AI Client). Код написан на C# (ASP.NET Core 8).

| Принцип | Где применён (файл/слой) | Фрагмент кода | Что именно это даёт |
|---|---|---|---|
| **KISS** (делай проще) | `RecommendationEngine.cs` | ```csharp<br>public IReadOnlyList<RecommendationDraft> Generate(ProgressSummary summary, IReadOnlyList<Briefing> briefings)<br>{<br>    var drafts = new List<RecommendationDraft>();<br>    if (summary.HitFactorAvg < summary.TargetHitFactor)<br>        drafts.Add(new RecommendationDraft("Тренировать скорость: Hit Factor ниже цели", RecommendationSource.Rule));<br>    if (summary.TimeAvgMs > summary.TargetTimeMs)<br>        drafts.Add(new RecommendationDraft("Отработать скорость прохождения упражнения", RecommendationSource.Rule));<br>    foreach (var b in briefings.Where(b => b.IsWeakPoint(summary)))<br>        drafts.Add(new RecommendationDraft($"Повторить брифинг «{b.Name}»", RecommendationSource.Rule));<br>    return drafts;<br>}<br>``` | Правила рекомендаций сформулированы прямолинейно, без преждевременных абстракций. Читается за минуту, легко тестируется. Сложная ML-логика вынесена во внешний AI-сервис. |
| **YAGNI** (не понадобится — не делай) | `RecommendationService.cs` | ```csharp<br>// Осознанно НЕ реализовано в текущей итерации:<br>// - ICacheService для рекомендаций (нет NFR на скорость)<br>// - RecommendationVersioning (нет требования аудита)<br>// - A/B-тестирование правил (нет продуктовой гипотезы)<br>// - PDF-экспорт (ФТ-14 — Won't, граница итерации)<br>``` | Не тратим бюджет ВКР на инфраструктуру, которая не подтверждена требованиями. Каждое «не делаем» привязано к конкретному FR/NFR из ЛР №1. |
| **DRY** (не повторяйся) | `AnalyticsService.cs` | ```csharp<br>public async Task<ProgressSummary> GetProgressSummaryAsync(Guid userId, DateOnly since, CancellationToken ct)<br>{<br>    var records = await _results.FetchAsync(userId, since, ct);<br>    if (records.Count == 0) return ProgressSummary.Empty;<br>    return new ProgressSummary(<br>        HitFactorAvg: records.Average(r => r.HitFactor),<br>        TimeAvgMs: (int)records.Average(r => r.TimeMs),<br>        Trend: CalculateTrend(records));<br>}<br>``` | Формула среднего Hit Factor и расчёт тренда живут в одном месте. И `RecommendationService`, и web-аналитика вызывают один и тот же метод. |
| **SRP** (единственная ответственность) | `RecommendationController.cs` | ```csharp<br>[HttpGet]<br>public async Task<ActionResult<IReadOnlyList<RecommendationDto>>> Get(<br>    [FromQuery] Guid userId, [FromQuery] DateOnly? since, CancellationToken ct)<br>{<br>    var result = await _service.GetRecommendationsAsync(userId, since ?? DateOnly.FromDateTime(DateTime.UtcNow.AddMonths(-1)), ct);<br>    return Ok(result.Select(RecommendationDto.FromDomain));<br>}<br>``` | Контроллер не знает про БД, сервис не знает про SQL, движок не знает про HTTP и gRPC, репозиторий не знает про бизнес-правила. |
| **OCP** (открытость/закрытость) | `RecommendationEngine.cs` + `IRecommendationRule` | ```csharp<br>public interface IRecommendationRule<br>{<br>    bool IsApplicable(ProgressSummary summary, Briefing briefing);<br>    RecommendationDraft Create(ProgressSummary summary, Briefing briefing);<br>}<br><br>public sealed class WeakPointRule : IRecommendationRule<br>{<br>    public bool IsApplicable(ProgressSummary s, Briefing b) => b.IsWeakPoint(s);<br>    public RecommendationDraft Create(ProgressSummary s, Briefing b)<br>        => new($"Повторить брифинг «{b.Name}»", RecommendationSource.Rule);<br>}<br>``` | Чтобы добавить новое правило рекомендаций, не нужно править `RecommendationEngine` — достаточно добавить класс. Движок закрыт для модификации, открыт для расширения. |
| **LSP** (подстановка Барбары Лисков) | `IAIRecommendationClient.cs` | ```csharp<br>public interface IAIRecommendationClient<br>{<br>    Task<IReadOnlyList<Recommendation>> EnrichAsync(Guid userId, IReadOnlyList<RecommendationDraft> drafts, CancellationToken ct);<br>}<br><br>public sealed class FakeAIRecommendationClient : IAIRecommendationClient<br>{<br>    public Task<IReadOnlyList<Recommendation>> EnrichAsync(Guid userId, IReadOnlyList<RecommendationDraft> drafts, CancellationToken ct)<br>        => Task.FromResult<IReadOnlyList<Recommendation>>(drafts.Select(d => new Recommendation(d.Text, d.Source, DateTime.UtcNow)).ToList());<br>}<br>``` | `FakeAIRecommendationClient` полностью подставляется вместо `GrpcAIRecommendationClient` без изменения `RecommendationService`. Позволяет тестировать без поднятого AI-сервиса. |
| **ISP** (разделение интерфейсов) | `Repositories/` | ```csharp<br>public interface IRecommendationRepository<br>{<br>    Task<IReadOnlyList<Recommendation>> SaveAsync(Guid userId, IReadOnlyList<Recommendation> items, CancellationToken ct);<br>    Task<IReadOnlyList<Recommendation>> GetByUserAsync(Guid userId, CancellationToken ct);<br>}<br><br>public interface IResultRepository<br>{<br>    Task<IReadOnlyList<ResultRecord>> FetchAsync(Guid userId, DateOnly since, CancellationToken ct);<br>}<br>``` | `RecommendationService` зависит только от `IRecommendationRepository` и не «тащит» за собой методы аналитики. Никто не обязан реализовывать «толстый» интерфейс. |
| **DIP** (инверсия зависимостей) | `RecommendationService.cs` + `Program.cs` | ```csharp<br>public sealed class RecommendationService : IRecommendationService<br>{<br>    private readonly IAnalyticsService _analytics;      // абстракция<br>    private readonly IRecommendationEngine _engine;     // абстракция<br>    private readonly IAIRecommendationClient _ai;       // абстракция<br>    private readonly IRecommendationRepository _repo;   // абстракция<br>    // ... конструктор ...<br>}<br><br>// Program.cs<br>builder.Services.AddScoped<IAIRecommendationClient, GrpcAIRecommendationClient>();<br>builder.Services.AddScoped<IRecommendationRepository, RecommendationRepository>();<br>``` | Модуль рекомендаций не зависит от конкретных реализаций (EF Core, gRPC, PostgreSQL). Конкретика выбирается в `Program.cs` (composition root). |

## 6. Дополнительные принципы разработки

### 6.1 BDUF — масштабное проектирование прежде всего

**Что это:** Подход, при котором система полностью проектируется «сверху вниз» до начала реализации — все диаграммы, все интерфейсы, все схемы БД фиксируются заранее.

**Применимость в проекте:** Для ВКР «TactiX» BDUF частично применим: модель C4 (ЛР №2), ERD (п.4) и контракты ключевых интерфейсов (`IRecommendationService`, `IAIRecommendationClient`, `IRecommendationRepository`) зафиксированы до кода — это оправдано, потому что ВКР защищается по документации, и архитектура должна быть видна заранее.

**Заключение:** Применяем **частично** — на уровне архитектурных контрактов и модели данных, но **отклоняем** для деталей реализации ИИ-модулей (CV-модель, промпты чат-бота), потому что они требуют экспериментов и итераций; жёсткий BDUF там привёл бы к переписыванию.

### 6.2 SoC — разделение ответственности

**Что это:** Принцип, по которому система делится на части, каждая из которых отвечает за свою область (UI, бизнес-логика, доступ к данным, интеграции), и эти части минимально пересекаются.

**Применимость в проекте:** SoC реализован на всех уровнях: C4-контейнеры разделены на клиентов, API, worker, AI-сервис и хранилища (ЛР №2); внутри API — на контроллеры, сервисы, домен, репозитории, интеграции (п.2); в коде — `RecommendationController` (HTTP), `RecommendationService` (оркестрация), `RecommendationEngine` (правила), `RecommendationRepository` (SQL), `AIClient` (gRPC).

**Заключение:** **Применяем** — SoC лежит в основе всей архитектуры и прямо поддерживает SRP на уровне классов и NFR-02 (изоляция ИИ-нагрузки в отдельном контейнере).

### 6.3 MVP — минимально жизнеспособный продукт

**Что это:** Подход, при котором сначала выпускается минимальная версия продукта, решающая ключевую проблему пользователя, а остальные функции добавляются по обратной связи.

**Применимость в проекте:** MVP «TactiX» — это учёт матчей/тренировок (ФТ-02, ФТ-03) + базовая аналитика (ФТ-05) + rule-based рекомендации (ФТ-06). Этот срез уже есть в курсовой и работает. ИИ-модули (ФТ-07…ФТ-10) и мобильный клиент (ФТ-11) добавляются итеративно поверх MVP.

**Заключение:** **Применяем** — MVP зафиксирован в ЛР №1 через MoSCoW (Must — ядро), а ВКР расширяет его Should/Could-функциями. Это снижает риск «широко, но мелко».

### 6.4 PoC — доказательство концепции

**Что это:** Реализация минимального прототипа, который доказывает, что техническое решение осуществимо (например, что CV-модель вообще детектирует попадания на видео), до вложения сил в полноценную реализацию.

**Применимость в проекте:** PoC критичен для CV-модуля (ФТ-07): до проектирования полного пайплайна нужно доказать, что YOLOv8/MediaPipe дают приемлемое качество на реальных видео тренировок. Аналогично — PoC чат-бота (ФТ-10) на выбранной LLM. Rule-based рекомендации (ФТ-06) в PoC не нуждаются — они уже реализованы в MVP.

**Заключение:** **Применяем** для ФТ-07 и ФТ-10 — без PoC риск получить «модуль на словах» слишком высок. Для ФТ-06, ФТ-08, ФТ-09 PoC не требуется — логика прозрачна и покрывается unit-тестами.
