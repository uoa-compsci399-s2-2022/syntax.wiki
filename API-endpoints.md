# Protecting API endpoints
All API endpoints require authorization to protect data.

Without authorization, requests will return a 401 response:

```
{
    "message": "Unauthorized access"
}
```

## Rate Limiting
Rate limiting has been implemented by using `lru-cache` provided by [vercel](https://github.com/vercel/next.js/tree/canary/examples/api-routes-rate-limit). All endpoints allow two requests per second for 500 unique users, excluding the search endpoint. `POST /api/search` allows 5 requests per second.

When there have been too many requests, the endpoint will return a 429 response:

```
{
    "error": "Rate limit exceeded
}
```

