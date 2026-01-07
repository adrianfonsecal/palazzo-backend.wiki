## ⚙️ Celery Tasks

### import_guests_task
Processes CSV/Excel files asynchronously to create invitations and guests.

```python
@shared_task
def import_guests_task(wedding_id, file_path)
```

**Features:**
- Reads CSV or Excel files using pandas
- Groups guests by phone number (family)
- Creates/updates Invitation records
- Creates individual Guest records
- Uses transaction.atomic() for data integrity
- Automatically cleans up temporary files

**Error Handling:**
- Validates required columns
- Rolls back on errors
- Logs detailed error messages

### send_whatsapp_blast_task
Sends WhatsApp invitations via Meta Business API.

```python
@shared_task
def send_whatsapp_blast_task(invitation_uuids)
```

**Features:**
- Iterates through invitation list
- Calls Meta WhatsApp Cloud API
- Uses pre-approved message templates
- Updates invitation status
- Stores message IDs for webhook tracking
- Handles API rate limits

**Configuration:**
- Template name: Configure in task (default: "hello_world")
- Template language: "en_US" or "es_MX"
- Dynamic parameters: family_name, invitation URL
