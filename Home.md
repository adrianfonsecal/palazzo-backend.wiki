# Palazzo Invites - Backend

Django REST Framework API for managing wedding invitations, guest lists, and WhatsApp integrations.

## 🏗️ Architecture

This backend follows a **multi-tenant architecture** where each wedding operates as an isolated tenant. All data is filtered by the `Wedding` model through foreign key relationships.

### Tech Stack

- **Django 6.0** - Web framework and ORM
- **Django REST Framework** - RESTful API framework
- **djangorestframework-simplejwt** - JWT authentication
- **Celery** - Asynchronous task processing
- **Redis** - Message broker for Celery
- **Pandas** - CSV/Excel data processing
- **Pillow** - Image processing for photo uploads
- **SQLite** (development) / **PostgreSQL** (recommended for production)

## 📦 Dependencies

### Core Dependencies
```
django>=6.0
djangorestframework
djangorestframework-simplejwt
django-cors-headers
celery
redis
pandas
openpyxl
pillow
requests
```
