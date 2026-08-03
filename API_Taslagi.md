# API Taslağı

## Authentication

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
```

## Users

```http
GET /api/users/me
PUT /api/users/me
GET /api/users/{id}
```

## Cases

```http
POST /api/cases
GET /api/cases
GET /api/cases/{id}
GET /api/cases/share/{shareCode}
PUT /api/cases/{id}
DELETE /api/cases/{id}
POST /api/cases/{id}/publish
```

## AI

```http
POST /api/cases/{id}/ai/prepare
POST /api/cases/{id}/ai/questions
POST /api/cases/{id}/ai/decision
```

## Defense

```http
POST /api/cases/{id}/defenses
GET /api/cases/{id}/defenses
```

## Votes

```http
POST /api/cases/{id}/votes
GET /api/cases/{id}/votes/result
```

## Share

```http
POST /api/cases/{id}/share-card
POST /api/cases/{id}/share-video
```
