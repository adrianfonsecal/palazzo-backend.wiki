
## 🗄️ Database Models

### Wedding (Tenant)
Main tenant model representing a wedding event.

```python
class Wedding(models.Model):
    slug                    # URL identifier (unique)
    couple_names            # "Juan y María"
    event_date              # Date and time of wedding
    location_name           # Venue name
    location_latitude       # GPS coordinates
    location_longitude      # GPS coordinates
    theme_config            # JSON field for UI customization
    owner                   # OneToOne with User
    claim_code              # For claiming unclaimed weddings
```

### Invitation
Represents a family/group invitation with unique UUID.

```python
class Invitation(models.Model):
    wedding                 # ForeignKey to Wedding
    uuid                    # Unique secure access token
    family_name             # "Familia López"
    phone_number            # E.164 format (+5215551234567)
    email                   # Optional email
    status                  # PENDING, SENT, DELIVERED, OPENED, COMPLETED
    whatsapp_message_id     # Meta API message ID
    last_sent_at            # Timestamp of last send
```

### Guest
Individual attendees within an invitation.

```python
class Guest(models.Model):
    invitation              # ForeignKey to Invitation
    full_name               # "Juan López"
    is_child                # Boolean for children's menu
    attendance              # PENDING, ACCEPTED, DECLINED
    dietary_restrictions    # Text field for allergies, preferences
```

### Photo
Collaborative wedding album photos.

```python
class Photo(models.Model):
    wedding                 # ForeignKey to Wedding
    uploaded_by             # ForeignKey to Invitation (tracking)
    image                   # ImageField
    caption                 # Optional description
    is_approved             # Moderation flag
    created_at              # Upload timestamp
```
