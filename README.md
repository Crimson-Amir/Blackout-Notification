# Blackout Notification Bot

A production-oriented Telegram bot for power outage notifications.

This project lets users register one or more electricity bill IDs and receive planned blackout updates automatically. It combines:
- **Telegram Bot API** (user interaction)
- **Celery workers** (background jobs and retries)
- **PostgreSQL + SQLAlchemy** (persistent storage)
- **Alembic** (database migrations)

---

## Features

- User onboarding with `/start`
- Add and name multiple bill IDs per user
- List, inspect, and remove registered bills
- Scheduled polling for new blackout reports
- Automatic user notification when new outage data is available
- Admin command to rotate blackout API token (`/set_token`)
- Structured JSON logging and centralized error reporting to Telegram threads

---

## Project Structure

```text
.
├── main.py           # Telegram bot entrypoint and handlers registration
├── start.py          # User registration flow
├── manage.py         # Bill management handlers and conversation states
├── tasks.py          # Celery tasks, retries, API/notification jobs
├── core.py           # External blackout API client + helper transforms
├── crud.py           # Database CRUD functions
├── models.py         # SQLAlchemy ORM models
├── database.py       # SQLAlchemy engine/session/base
├── dialogue.py       # Bot texts and keyboard labels
├── setting.py        # Runtime configuration (tokens, DB URL, chat/thread IDs)
├── alembic.ini       # Alembic configuration
└── alembic/          # Migration environment/scripts
```

---

## Requirements

- Python **3.11+** (recommended)
- PostgreSQL
- RabbitMQ (Celery broker)
- Network access to Telegram API and blackout provider API
- (Optional) SOCKS5 proxy at `127.0.0.1:50000` for blackout API calls

Install Python dependencies:

```bash
pip install -r req.txt
```

> Note: `req.txt` appears to be encoded with UTF-16 in this repository. If pip fails, convert it to UTF-8 first.

---

## Configuration

All runtime settings are currently stored in `setting.py`.

Update at least:
- `BOT_TOKEN`
- `POSTGRESQL_URL`
- `TELEGRAM_CHAT_ID` and thread IDs used for logging/reporting

### Recommended hardening

For production, move secrets out of source code and load them from environment variables or a secret manager.

---

## Database Setup

Create the PostgreSQL database and then run migrations:

```bash
alembic upgrade head
```

If you need a new migration:

```bash
alembic revision --autogenerate -m "describe change"
alembic upgrade head
```

---

## Running the Application

Start the services in separate terminals.

### 1) Start RabbitMQ

Use your system service manager or Docker, e.g.:

```bash
docker run -d --name rabbitmq -p 5672:5672 rabbitmq:3
```

### 2) Start Celery worker

```bash
celery -A tasks.celery_app worker --loglevel=info
```

### 3) Start Telegram bot

```bash
python main.py
```

The bot uses polling mode and schedules periodic background checks via job queue.

---

## Bot Commands

- `/start` — register user and open main menu
- `/new_bill_id` — add a new bill (conversation flow)
- `/set_token <token>` — admin-only token update for blackout API

---

## Operational Notes

- The bot stores user registrations and bill associations in PostgreSQL.
- Celery tasks include retry logic and report final failures.
- Error, warning, info, and notification events can be routed to different Telegram forum threads.
- `app.log` uses JSON logging format for easier parsing.

---

## Development Tips

- Keep `dialogue.py` as the single source for user-facing messages/buttons.
- Keep business/database logic in `crud.py` and avoid DB writes directly in handlers where possible.
- Test migration generation before applying in production.
- Rotate tokens regularly.

---

## Troubleshooting

### `pip install -r req.txt` fails
- Convert `req.txt` to UTF-8 and retry.

### Celery tasks are not executed
- Confirm RabbitMQ is running on default connection (`pyamqp://guest@localhost//`).
- Confirm worker command targets `tasks.celery_app`.

### No outage data returned
- Verify blackout API token is valid.
- Verify proxy availability if required by your environment.

### Bot does not send messages
- Validate `BOT_TOKEN` and connectivity to Telegram API.
- Check thread/chat IDs and permissions in the target Telegram group.

---

## License

No license file is currently defined in this repository. Add one before public distribution.
