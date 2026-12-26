![Liah1m · Fullstack development & systems analysis](header.svg)

Разрабатываю веб-приложения и Telegram-ботов. Начинаю с пользовательского сценария, описываю правила и модель данных, затем связываю интерфейс с API и проверяю граничные случаи автотестами. В разработке использую Codex и Claude Code.

Изучаю прикладную информатику в РТУ МИРЭА. Ищу стажировку в системном анализе или fullstack-разработке. [Написать в Telegram ↗](https://t.me/Liah1m)

## Избранные проекты

| Проект | Разработка | Разбор решения |
|---|---|---|
| **[Event CRM](https://github.com/Liah1m/telegram-event-crm)** | Запись в Telegram и календарь команды на FastAPI, Jinja2 и PostgreSQL | [Как отдать последнее место только одному клиенту](https://github.com/Liah1m/telegram-event-crm/blob/main/docs/last-seat.md) |
| **[Азбука ИИ](https://github.com/Liah1m/azbuka-ai)** | Платформа онлайн-курса с оплатой, личным кабинетом и отчётами на FastAPI, HTMX и Redis | [Что делать с повторным уведомлением об оплате](https://github.com/Liah1m/azbuka-ai/blob/main/docs/payment-flow.md) |
| **[TaskTracker](https://github.com/Liah1m/TaskTracker)** | Мобильный трекер задач и привычек на Flutter с локальной базой данных | [Как повторно загрузить копию без дублей](https://github.com/Liah1m/TaskTracker/blob/main/docs/10-backup.md) |
| **[Voice Note Bot](https://github.com/Liah1m/telegram-voice-notes)** | Расшифровка аудио и видеокружков с помощью Whisper и Ollama | [Когда показывать краткий пересказ](https://github.com/Liah1m/telegram-voice-notes/blob/main/specs/summary/spec.md) |

## Как устроена работа

- **Интерфейс и API** · [Форма оплаты](https://github.com/Liah1m/azbuka-ai/blob/main/app/templates/checkout/form.html) → [JavaScript](https://github.com/Liah1m/azbuka-ai/blob/main/app/static/js/checkout.js) → [маршруты FastAPI](https://github.com/Liah1m/azbuka-ai/blob/main/app/web/checkout.py)
- **Требования и тесты** · [Сценарии записи](https://github.com/Liah1m/telegram-event-crm/blob/main/specs/booking/spec.md) → [логика бронирования](https://github.com/Liah1m/telegram-event-crm/blob/main/apps/backend/booking.py) → [тест двух одновременных запросов](https://github.com/Liah1m/telegram-event-crm/blob/main/tests/integration/test_booking.py)
- **Проектирование** · [Шаблон Spec-Driven Development](https://github.com/Liah1m/sdd-starter) → [пример спецификации с API и критериями приёмки](https://github.com/Liah1m/sdd-starter/blob/main/docs/meeting-room.md)
