## 🔐 Security

### Authentication Layers

1. **Admin Layer (JWT)**
   - Wedding owners authenticate with username/password
   - JWT tokens for API access
   - Token expires after 60 minutes
   - Refresh tokens for extended sessions

2. **Guest Layer (UUID)**
   - No traditional authentication
   - UUID serves as secure access token
   - Public URLs: `/invitacion/{uuid}`

### Multi-Tenant Isolation

All admin queries are automatically filtered by wedding:

```python
def get_queryset(self):
    user = self.request.user
    if hasattr(user, 'wedding'):
        return Invitation.objects.filter(wedding=user.wedding)
    return Invitation.objects.none()
```

### CORS Configuration

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "https://palazzoinvites.com",
]
CORS_ALLOW_CREDENTIALS = True
```
