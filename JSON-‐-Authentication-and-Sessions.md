# Authentication

Every request to the Dirigera API is authenticated with an **API key**. You get the key from HNT – Dirigera.

---

## Sending the API key

Send the key in the `X-API-KEY` header on **every** request.

| Header | Value |
|--------|-------|
| `X-API-KEY` | Your API key |

```
X-API-KEY: your-api-key
```

### Example (cURL)

```bash
curl -H "X-API-KEY: your-api-key" \
     -H "Accept: application/json" \
     https://api.hnt.se/OrderStatus/FILTEST2-150656-P01
```

---

## Test and production

Your API key also decides which environment the request works against: a production key works with production data, a test key with the test environment. The address is the same; only the key differs.

---

## Errors

| HTTP Status | When | Body |
|-------------|------|------|
| `401 Unauthorized` | The `X-API-KEY` header is missing | A short HTML page: *Authentication failed: No api key found* |
| `401 Unauthorized` | The key is not valid | Text: `Invalid API key` |
| `500 Internal Server Error` | Dirigera could not check the key, for example because the database did not answer | Text: `Internal server error` |

Check the **status code**, not the text: depending on the server, a `401` can come back with the web server's own error page instead of the texts above.

---

## Good practice

- Always use **HTTPS**, so the key is never sent in clear text.
- Send the key only in the header, never in the URL, and keep it out of logs.
- Keep the key secret. If it has leaked or needs to be replaced, contact HNT – Dirigera.
