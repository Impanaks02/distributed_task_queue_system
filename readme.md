# Distributed Task Queue System

A production-ready distributed task queue system built with FastAPI, Redis, PostgreSQL, and Celery/Bull. This system enables scalable background job processing with advanced features like priority queues, scheduled tasks, and comprehensive monitoring.

## Features

### Core Functionality
- **Distributed Task Processing**: Horizontally scalable worker architecture for handling high-volume background jobs
- **Priority Queues**: Multiple priority levels to ensure critical tasks are processed first
- **Scheduled Tasks**: Support for delayed execution and recurring job patterns
- **Dead Letter Queue (DLQ)**: Automatic handling of failed tasks with configurable retry policies

### Reliability & Monitoring
- **Automatic Retries**: Configurable retry mechanisms with exponential backoff
- **Task Timeouts**: Prevent long-running tasks from blocking the queue
- **Distributed Locking**: Redis-based locking to prevent duplicate task execution
- **Metrics & Monitoring**: Real-time queue depth, latency tracking, and worker health metrics

## Tech Stack

- **FastAPI**: High-performance REST API framework for task submission and monitoring
- **Redis**: Message broker and distributed cache for task queues
- **PostgreSQL**: Persistent storage for task history and results
- **Celery/Bull**: Task queue workers for distributed job processing
- **Docker**: Containerized deployment for consistency across environments

## Architecture

```
Client → FastAPI → Redis (Queue) → Celery/Bull Workers → PostgreSQL (Results)
                      ↓
                  DLQ Handler
```

## Installation

### Prerequisites
- Docker & Docker Compose
- Python 3.9+
- Node.js 16+ (if using Bull)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd distributed-task-queue
```

2. Create environment file:
```bash
cp .env.example .env
```

3. Configure environment variables:
```env
# Redis Configuration
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=your_secure_password

# PostgreSQL Configuration
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=taskqueue
POSTGRES_USER=taskuser
POSTGRES_PASSWORD=your_secure_password

# Celery Configuration
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=postgresql://taskuser:password@postgres:5432/taskqueue

# API Configuration
API_PORT=8000
SECRET_KEY=your_secret_key
```

4. Start services with Docker Compose:
```bash
docker-compose up -d
```

5. Run database migrations:
```bash
docker-compose exec api alembic upgrade head
```

## Usage

### Starting the Services

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Scale workers
docker-compose up -d --scale worker=5
```

### API Endpoints

#### Submit a Task
```bash
POST /api/v1/tasks
Content-Type: application/json

{
  "task_name": "process_data",
  "payload": {"data": "example"},
  "priority": "high",
  "schedule_at": "2025-11-17T15:00:00Z"
}
```

#### Get Task Status
```bash
GET /api/v1/tasks/{task_id}
```

#### List Tasks
```bash
GET /api/v1/tasks?status=pending&priority=high&limit=50
```

#### Cancel Task
```bash
DELETE /api/v1/tasks/{task_id}
```

#### Queue Metrics
```bash
GET /api/v1/metrics
```

### Python Client Example

```python
import requests

# Submit a task
response = requests.post(
    "http://localhost:8000/api/v1/tasks",
    json={
        "task_name": "send_email",
        "payload": {
            "to": "user@example.com",
            "subject": "Welcome",
            "body": "Hello World"
        },
        "priority": "high"
    }
)

task_id = response.json()["task_id"]

# Check status
status = requests.get(f"http://localhost:8000/api/v1/tasks/{task_id}")
print(status.json())
```

## Configuration

### Priority Levels
- `critical`: Highest priority, processed immediately
- `high`: High priority tasks
- `normal`: Default priority
- `low`: Background tasks

### Retry Configuration

Edit `worker/config.py`:
```python
RETRY_CONFIG = {
    "max_retries": 3,
    "retry_backoff": True,
    "retry_backoff_max": 600,
    "retry_jitter": True
}
```

### Task Timeout

```python
TASK_TIMEOUTS = {
    "send_email": 60,
    "process_data": 300,
    "generate_report": 600
}
```

## Monitoring

### Metrics Available
- Queue depth by priority
- Average task latency
- Worker utilization
- Failed task rate
- Dead letter queue size

### Access Metrics
```bash
# Prometheus format
GET /metrics

# JSON format
GET /api/v1/metrics
```

## Development

### Running Locally (without Docker)

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Start Redis and PostgreSQL locally

3. Run migrations:
```bash
alembic upgrade head
```

4. Start FastAPI:
```bash
uvicorn app.main:app --reload --port 8000
```

5. Start Celery worker:
```bash
celery -A app.worker worker --loglevel=info
```

### Running Tests

```bash
# Unit tests
pytest tests/unit

# Integration tests
pytest tests/integration

# All tests with coverage
pytest --cov=app tests/
```

## Production Deployment

### Docker Compose Production

```bash
docker-compose -f docker-compose.prod.yml up -d
```

### Environment Variables for Production

```env
DEBUG=false
LOG_LEVEL=INFO
WORKERS_PER_CORE=2
MAX_WORKERS=8
REDIS_MAX_CONNECTIONS=50
DB_POOL_SIZE=20
```

### Scaling Workers

```bash
# Scale to 10 workers
docker-compose up -d --scale worker=10
```

## Troubleshooting

### Tasks Not Processing
- Check Redis connection: `docker-compose exec redis redis-cli ping`
- Verify workers are running: `docker-compose ps worker`
- Check worker logs: `docker-compose logs worker`

### High Latency
- Scale workers: `docker-compose up -d --scale worker=N`
- Check Redis memory usage
- Review task timeout configurations

### Dead Letter Queue Growing
- Review failed task logs
- Adjust retry configurations
- Check for external service failures

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Contact

For questions or support, please open an issue in the GitHub repository.