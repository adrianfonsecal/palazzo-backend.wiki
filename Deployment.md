## 🚀 Deployment

### Production Checklist

- [ ] Set `DEBUG = False`
- [ ] Configure strong `SECRET_KEY`
- [ ] Use PostgreSQL database
- [ ] Configure Redis server (persistent)
- [ ] Set up proper `ALLOWED_HOSTS`
- [ ] Configure static files (collectstatic)
- [ ] Set up media file storage (S3/Cloud Storage)
- [ ] Configure SSL certificates
- [ ] Set up Celery with supervisor/systemd
- [ ] Configure error logging (Sentry)
- [ ] Set up database backups
- [ ] Configure rate limiting
- [ ] Set proper CORS origins
- [ ] Use environment variables for secrets

### Celery in Production

Use supervisor or systemd to manage Celery workers:

```bash
# Example supervisor config
[program:celery-worker]
command=/path/to/venv/bin/celery -A restapi worker --loglevel=info
directory=/path/to/backend
user=webapp
autostart=true
autorestart=true
stdout_logfile=/var/log/celery/worker.log
stderr_logfile=/var/log/celery/worker_error.log
```

### Database Migration

For PostgreSQL:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'palazzo_invites',
        'USER': 'postgres',
        'PASSWORD': 'your-password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```
