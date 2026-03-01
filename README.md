# JWT Authentication Documentation

## Project Overview

This is a Django REST Framework project with JWT (JSON Web Token) authentication implemented using `djangorestframework-simplejwt`.

## Features

- JWT-based authentication
- User registration and login
- Protected API endpoints
- Token refresh functionality

## Installation

1. Install required packages:
```
bash
pip install djangorestframework djangorestframework-simplejwt
```

2. Add to `INSTALLED_APPS` in `settings.py`:
```python
INSTALLED_APPS = [
    ...
    'rest_framework',
    'rest_framework_simplejwt',
]
```

3. Configure JWT in `settings.py`:

```
python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    )
}

from datetime import timedelta

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=60),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=1),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
    'ALGORITHM': 'HS256',
    'SIGNING_KEY': SECRET_KEY,
    'VERIFYING_KEY': None,
    'AUTH_HEADER_TYPES': ('Bearer',),
    'USER_ID_FIELD': 'id',
    'USER_ID_CLAIM': 'user_id',
    'AUTH_TOKEN_CLASSES': ('rest_framework_simplejwt.tokens.AccessToken',),
    'TOKEN_TYPE_CLAIM': 'token_type',
}
```

## API Endpoints

### 1. User Registration
```
POST /api/register/
Content-Type: application/json

Request:
{
    "username": "your_username",
    "email": "your_email@example.com",
    "password": "your_password",
    "first_name": "FirstName",
    "last_name": "LastName"
}

Response (201 Created):
{
    "message": "User created successfully",
    "user": {
        "id": 1,
        "username": "your_username",
        "email": "your_email@example.com"
    }
}
```

### 2. User Login (Obtain Token)
```
POST /api/token/
Content-Type: application/json

Request:
{
    "username": "your_username",
    "password": "your_password"
}

Response (200 OK):
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "user_id": 1,
    "username": "your_username"
}
```

### 3. Refresh Token
```
POST /api/token/refresh/
Content-Type: application/json

Request:
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}

Response (200 OK):
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

### 4. Protected Endpoint Example (Post List)
```
GET /api/posts/
Authorization: Bearer <your_access_token>

Response (200 OK):
[
    {
        "id": 1,
        "user": 1,
        "title": "Post Title",
        "content": "Post Content",
        "created_at": "2024-01-01T00:00:00Z"
    }
]
```

## URL Configuration

Add the following to your `myproject/urls.py`:

```
python
from django.contrib import admin
from django.urls import path, include
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
    path('api/', include('myapp.urls')),
]
```

## Using JWT in Frontend

### JavaScript/Axios Example

```
javascript
// Login
const login = async (username, password) => {
    const response = await fetch('/api/token/', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ username, password }),
    });
    const data = await response.json();
    localStorage.setItem('access_token', data.access);
    localStorage.setItem('refresh_token', data.refresh);
    return data;
};

// Make authenticated request
const getPosts = async () => {
    const accessToken = localStorage.getItem('access_token');
    const response = await fetch('/api/posts/', {
        headers: {
            'Authorization': `Bearer ${accessToken}`,
        },
    });
    return response.json();
};

// Refresh token
const refreshToken = async () => {
    const refresh = localStorage.getItem('refresh_token');
    const response = await fetch('/api/token/refresh/', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ refresh }),
    });
    const data = await response.json();
    localStorage.setItem('access_token', data.access);
    return data.access;
};
```

## Token Structure

### Access Token Payload
```
json
{
    "token_type": "access",
    "exp": 1704067200,
    "jti": "token_id",
    "user_id": 1
}
```

### Refresh Token Payload
```
json
{
    "token_type": "refresh",
    "exp": 1704153600,
    "jti": "token_id",
    "user_id": 1
}
```

## Security Best Practices

1. **Store tokens securely**: Use httpOnly cookies or secure storage
2. **Use HTTPS**: Always use HTTPS in production
3. **Set appropriate token lifetimes**: Shorter access tokens, longer refresh tokens
4. **Implement token blacklist**: For logout functionality
5. **Rotate tokens**: Enable token rotation for better security

## Troubleshooting

### Invalid Token Error
- Check if token is expired
- Verify token format (Bearer <token>)
- Ensure correct signing key

### 401 Unauthorized
- Token not provided or expired
- Invalid authentication header
- User no longer exists

## Project Structure

```
myproject/
├── manage.py
├── myproject/
│   ├── settings.py      # Django settings
│   ├── urls.py          # URL configuration
│   └── wsgi.py
├── myapp/
│   ├── models.py        # Post model
│   ├── views.py         # API views
│   ├── serializers.py   # DRF serializers
│   └── urls.py          # App URLs
└── db.sqlite3           # SQLite database
```

## License

MIT License
