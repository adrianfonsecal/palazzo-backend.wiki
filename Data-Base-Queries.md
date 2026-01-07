## 📊 Database Queries

### Common Query Patterns

**Get all invitations for a wedding:**
```python
invitations = Invitation.objects.filter(wedding=request.user.wedding)
```

**Get invitation with guests (optimized):**
```python
invitation = Invitation.objects.prefetch_related('guests').get(uuid=uuid)
```

**Get RSVP statistics:**
```python
from django.db.models import Count, Q

stats = Guest.objects.filter(
    invitation__wedding=wedding
).aggregate(
    total=Count('id'),
    confirmed=Count('id', filter=Q(attendance='ACCEPTED')),
    declined=Count('id', filter=Q(attendance='DECLINED')),
    pending=Count('id', filter=Q(attendance='PENDING'))
)
```

**Get photos pending moderation:**
```python
pending = Photo.objects.filter(
    wedding=wedding,
    is_approved=False
).order_by('-created_at')
```
