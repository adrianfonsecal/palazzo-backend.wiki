## 📁 Project Structure

```
backend/
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database (dev)
├── dump.rdb                 # Redis dump file
│
├── core/                    # Main application
│   ├── models.py           # Data models (Wedding, Invitation, Guest, Photo)
│   ├── serializers.py      # DRF serializers
│   ├── views.py            # API viewsets
│   ├── tasks.py            # Celery async tasks
│   ├── urls.py             # App-level URL routing
│   ├── webhooks.py         # WhatsApp webhook handlers
│   ├── admin.py            # Django admin configuration
│   └── migrations/         # Database migrations
│
└── restapi/                # Project configuration
    ├── settings.py         # Django settings
    ├── urls.py             # Root URL configuration
    ├── celery.py           # Celery configuration
    ├── asgi.py             # ASGI application
    └── wsgi.py             # WSGI application
```
