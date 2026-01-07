## 🔧 Configuration

### Django Settings (`restapi/settings.py`)

**Key Settings:**

```python
# JWT Settings (default - customize in settings)
from datetime import timedelta
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=60),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
}

# Celery Settings
CELERY_BROKER_URL = 'redis://127.0.0.1:6379/0'
CELERY_TASK_ALWAYS_EAGER = False  # Set True for synchronous testing

# Meta WhatsApp API
META_ACCESS_TOKEN = "your-access-token"
META_PHONE_ID = "your-phone-number-id"
META_API_VERSION = "v22.0"

# File Upload Settings
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```
