## 🐛 Troubleshooting

**Celery tasks not executing:**
```bash
# Check Redis connection
redis-cli ping  # Should return PONG

# Check Celery worker logs
celery -A restapi worker --loglevel=debug

# Verify broker URL
python manage.py shell
>>> from django.conf import settings
>>> print(settings.CELERY_BROKER_URL)
```

**WhatsApp messages not sending:**
- Verify Meta API credentials in settings
- Check message template is approved in Meta Business Manager
- Review Celery worker logs for API errors
- Ensure phone numbers are in E.164 format (+country_code)

**Database migration errors:**
```bash
# Show migration status
python manage.py showmigrations

# Fake a migration if needed
python manage.py migrate --fake core 0001

# Create new migration
python manage.py makemigrations
```

**CORS errors:**
- Ensure frontend URL is in `CORS_ALLOWED_ORIGINS`
- Check middleware order (CorsMiddleware before CommonMiddleware)
- Verify `CORS_ALLOW_CREDENTIALS = True` if using cookies
