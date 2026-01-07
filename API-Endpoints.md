## 🔌 API Endpoints

### Authentication
 
**Obtain JWT Token:**
```http
POST /api/token/
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}

Response:
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Refresh Token:**
```http
POST /api/token/refresh/
Content-Type: application/json

{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Register Wedding Owner:**
```http
POST /api/register/
Content-Type: application/json

{
  "username": "novios@email.com",
  "password": "securepass123",
  "email": "novios@email.com",
  "wedding_name": "Juan y María"
}
```

### Public Endpoints (No Auth Required)

**Get Wedding Information:**
```http
GET /api/wedding/{slug}/

Response:
{
  "id": 1,
  "slug": "juan-y-maria",
  "couple_names": "Juan y María",
  "event_date": "2026-06-15T18:00:00Z",
  "location_name": "Salón Palazzo",
  "location_latitude": "19.432608",
  "location_longitude": "-99.133209",
  "theme_config": {
    "primary_color": "#FF6B9D",
    "font": "Playfair Display"
  }
}
```

**Get Invitation Details:**
```http
GET /api/invitation/{uuid}/

Response:
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "family_name": "Familia López",
  "phone_number": "+5215551234567",
  "email": "lopez@email.com",
  "status": "OPENED",
  "wedding": {
    "slug": "juan-y-maria",
    "couple_names": "Juan y María",
    "event_date": "2026-06-15T18:00:00Z",
    ...
  },
  "guests": [
    {
      "id": 1,
      "full_name": "Juan López",
      "is_child": false,
      "attendance": "ACCEPTED",
      "dietary_restrictions": "Vegetariano"
    },
    {
      "id": 2,
      "full_name": "María López",
      "is_child": false,
      "attendance": "ACCEPTED",
      "dietary_restrictions": ""
    }
  ]
}
```

**Update RSVP:**
```http
PATCH /api/invitation/{uuid}/
Content-Type: application/json

{
  "guests": [
    {
      "id": 1,
      "attendance": "ACCEPTED",
      "dietary_restrictions": "Vegetariano"
    },
    {
      "id": 2,
      "attendance": "DECLINED",
      "dietary_restrictions": ""
    }
  ]
}
```

**Upload Photo:**
```http
POST /api/photos/
Content-Type: multipart/form-data

invitation_uuid: 550e8400-e29b-41d4-a716-446655440000
image: [file]
caption: "¡Qué bonita celebración!"
```

**Get Wedding Photos:**
```http
GET /api/photos/?wedding_slug=juan-y-maria

Response:
{
  "results": [
    {
      "id": 1,
      "image": "https://example.com/media/wedding_photos/2026/01/07/photo.jpg",
      "caption": "¡Qué bonita celebración!",
      "created_at": "2026-01-07T12:00:00Z"
    }
  ]
}
```

### Admin Endpoints (JWT Required)

**List Invitations:**
```http
GET /api/admin/invitations/
Authorization: Bearer {access_token}

Response:
{
  "count": 50,
  "results": [
    {
      "id": 1,
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "family_name": "Familia López",
      "phone_number": "+5215551234567",
      "status": "SENT",
      "guest_count": 2,
      "confirmed_count": 2
    }
  ]
}
```

**Create Invitation:**
```http
POST /api/admin/invitations/
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "family_name": "Familia García",
  "phone_number": "+5215559876543",
  "email": "garcia@email.com",
  "guests": [
    {
      "full_name": "Pedro García",
      "is_child": false
    },
    {
      "full_name": "Ana García",
      "is_child": false
    }
  ]
}
```

**Import CSV/Excel:**
```http
POST /api/admin/invitations/import_csv/
Authorization: Bearer {access_token}
Content-Type: multipart/form-data

file: [CSV/Excel file]

Response:
{
  "status": "El archivo se está procesando en segundo plano."
}
```

**CSV Format:**
```csv
telefono,nombre_familia,nombre_invitado,email,es_nino
+5215551234567,Familia López,"Juan López, María López",lopez@email.com,False
+5215559876543,Familia García,Pedro García,garcia@email.com,False
```

**Send WhatsApp Blast:**
```http
POST /api/admin/invitations/send_blast/
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "invitation_ids": [
    "550e8400-e29b-41d4-a716-446655440000",
    "660e8400-e29b-41d4-a716-446655440001"
  ]
}

Response:
{
  "status": "Enviando mensajes...",
  "count": 2
}
```

**Manage Guests:**
```http
# List guests
GET /api/admin/guests/
Authorization: Bearer {access_token}

# Create guest
POST /api/admin/guests/
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "invitation": 1,
  "full_name": "Carlos López",
  "is_child": true,
  "attendance": "PENDING"
}

# Update guest
PATCH /api/admin/guests/{id}/
Authorization: Bearer {access_token}

# Delete guest
DELETE /api/admin/guests/{id}/
Authorization: Bearer {access_token}
```
