# Gender Classification API

A single GET endpoint that integrates with the [Genderize.io](https://genderize.io) API to classify names by gender.

## Endpoint

### `GET /api/classify?name={name}`

Classifies a name and returns gender prediction with confidence scoring.

**Example request:**
```
GET /api/classify?name=john
```

**Success response (200):**
```json
{
  "status": "success",
  "data": {
    "name": "john",
    "gender": "male",
    "probability": 0.99,
    "sample_size": 1234,
    "is_confident": true,
    "processed_at": "2026-04-01T12:00:00.000Z"
  }
}
```

**Error responses:**

| Status | Reason |
|--------|--------|
| 400 | Missing or empty `name` parameter |
| 422 | `name` is not a string |
| 500 | Internal server error |
| 502 | Upstream API unreachable |

**Error format:**
```json
{ "status": "error", "message": "<error message>" }
```

## Logic

- `sample_size` is renamed from `count` in the raw Genderize response
- `is_confident` is `true` only when `probability >= 0.7` AND `sample_size >= 100`
- `processed_at` is generated fresh on every request in UTC ISO 8601 format
- If Genderize returns `gender: null` or `count: 0`, a descriptive error is returned

## Running locally

```bash
npm install
npm start
```

Server runs on `http://localhost:3000`

## Deploy

Configured for Vercel out of the box via `vercel.json`.

```bash
vercel
```
