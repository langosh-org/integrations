# API reference

Base URL: `https://api.lango.sh/api/integrations/v1`

| Method | Purpose |
|---|---|
| [`POST /device/code`](#post-devicecode) | Start connecting |
| [`POST /device/token`](#post-devicetoken) | Get the key |
| [`POST /words`](#post-words) | Add words |
| [`POST /keys/current/revoke`](#post-keyscurrentrevoke) | Sign out |

Fields, statuses and error codes may be added to `v1`: ignore those you do not know.

Web pages cannot call the API: it does not allow cross-origin requests. A browser extension can, from its background script with a host permission for `https://api.lango.sh/*`.

## Connecting

This is the OAuth 2.0 device flow ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)):

1. The app gets a pair of codes and shows the user a link.
2. The user opens the link, signs in and approves the app.
3. The app, which keeps asking meanwhile, receives the key.

Both `/device` methods take `application/x-www-form-urlencoded`. Their errors look like this, `error_description` is optional:

```json
{"error": "invalid_scope", "error_description": "The only scope is vocabulary:write"}
```

### POST /device/code

| Field | |
|---|---|
| `client_id` | Required. The name of your app, shown to the user. 1 to 50 characters: letters A to Z in either case, digits, single spaces and `. _ + & ' ( ) -`. Starts with a letter or a digit, does not end with a space. |
| `scope` | Optional. The only scope is `vocabulary:write`: it lets the app add words, not read or change them. |

```sh
curl https://api.lango.sh/api/integrations/v1/device/code \
  --data-urlencode "client_id=Word Notes" \
  -d scope=vocabulary:write
```

```json
{
  "device_code": "EQLpoUQE2fmCgkV-HlhQhahvrGNxVJjbePIJFqPuzGE",
  "user_code": "BCDF-GHJK",
  "verification_uri": "https://lango.sh/link/",
  "verification_uri_complete": "https://lango.sh/link/?code=BCDF-GHJK",
  "expires_in": 600,
  "interval": 5
}
```

Show the user:

- a QR code of `verification_uri_complete`, or a button that opens it if the device has a browser;
- `verification_uri` and `user_code` as text, for typing on another device. If you cannot draw a QR code, this is enough.

Keep `device_code` to yourself.

| Status | `error` | |
|---|---|---|
| 400 | `invalid_request` | `client_id` is missing or not allowed, or the form is malformed |
| 400 | `invalid_scope` | Unknown scope |
| 413 | `invalid_request` | The form is over 4096 bytes |
| 429 | `temporarily_unavailable` | [Too many requests](#rate-limits) |

### POST /device/token

| Field | |
|---|---|
| `grant_type` | `urn:ietf:params:oauth:grant-type:device_code` |
| `device_code` | From `/device/code` |
| `client_id` | The same as in `/device/code` |

```sh
curl https://api.lango.sh/api/integrations/v1/device/token \
  -d grant_type=urn:ietf:params:oauth:grant-type:device_code \
  -d device_code=EQLpoUQE2fmCgkV-HlhQhahvrGNxVJjbePIJFqPuzGE \
  --data-urlencode "client_id=Word Notes"
```

Once the user has approved:

```json
{
  "access_token": "langosh_...",
  "token_type": "Bearer",
  "scope": "vocabulary:write"
}
```

Until then the status is 400, and `error` tells what to do:

| `error` | |
|---|---|
| `authorization_pending` | No decision yet. Ask again in `interval` seconds. |
| `slow_down` | You asked too early. Add 5 seconds to `interval` for all further requests. |
| `access_denied` | The user declined. Stop. |
| `expired_token` | The codes have expired. Start again with new ones. |
| `invalid_grant` | `device_code` is unknown or already used, or `client_id` is different. Start again. |
| `invalid_request`, `unsupported_grant_type` | A mistake in the request |

Let the API tell you that the codes have expired: an approval at the last moment extends them a little.

After a network error or a 5xx status keep asking. The key is given once: if that response was lost, the next answer is `invalid_grant`, so start again.

### Ready-made OAuth clients

- Go, `golang.org/x/oauth2`: `DeviceAuth` and `DeviceAccessToken` do everything. Set `AuthStyle: oauth2.AuthStyleInParams` in the `Endpoint`, otherwise every poll is sent twice and gets `slow_down`.
- Python, `requests-oauthlib`: request the codes yourself, then poll with `OAuth2Session(client=DeviceClient(client_id))`, where `DeviceClient` is from `oauthlib.oauth2`, and `fetch_token(url, device_code=device_code, include_client_id=True)`. While there is no key it raises an exception with the code in `.error`.

## Using the key

Send it with every request:

```
Authorization: Bearer langosh_...
```

It does not expire, but the user can disconnect the app at any time. After that the API answers 401 `invalid_key`: delete the key and offer to connect again.

Errors of the methods below look like this. Rely on `code`, `message` is for you to read.

```json
{"detail": {"code": "invalid_key", "message": "The key is missing, wrong or revoked"}}
```

### POST /words

```sh
curl https://api.lango.sh/api/integrations/v1/words \
  -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "target_language": "ja",
    "native_language": "de",
    "words": [
      {"term": "猫", "translation": "Katze"},
      {"term": "犬", "translation": ""}
    ]
  }'
```

| Field | |
|---|---|
| `target_language` | The [language](#languages) the user learns |
| `native_language` | The language of the translations, a different one |
| `words` | Up to 500 words |
| `words[].term` | A word or an expression, up to 200 characters |
| `words[].translation` | Its translation, up to 300 characters |

Length is counted in Unicode code points, not bytes.

Each language pair has its own dictionary, so let the user choose both languages.

The response is 200 with a result for each word, in the order of the request. A bad word does not affect the others.

```json
{
  "items": [
    {"status": "created"},
    {"status": "error", "code": "invalid_word", "field": "translation", "reason": "required"}
  ]
}
```

| `status` | |
|---|---|
| `created` | Added |
| `exists` | Already in the dictionary, nothing changed |
| `known` | Already in the dictionary and marked by the user as known, nothing changed |
| `error` | Not added, see `code` |

| `code` | |
|---|---|
| `invalid_word` | `field` is `term` or `translation`, `reason` is `required` (missing, empty or not a string), `too_long` or `bad_characters` (control characters) |
| `dictionary_full` | A dictionary holds 500 words, not counting the known ones. Tell the user, and try the word again at a later sync. |

A word is the same if both the term and the translation match. Letter case, extra spaces and straight or curly apostrophes do not matter. The same term with another translation is a new word.

Errors of the whole request, nothing is added:

| Status | `code` | |
|---|---|---|
| 400 | `invalid_request` | Not JSON, no `Content-Type: application/json`, or `target_language`, `native_language` or `words` is missing or has a wrong type |
| 400 | `too_many_words` | Over 500 words |
| 400 | `unsupported_language` | Not one of the [languages](#languages) |
| 400 | `invalid_language_pair` | The two languages are the same |
| 401 | `invalid_key` | The key is missing, wrong or revoked |
| 413 | `body_too_large` | The body is over 4 MiB (4194304 bytes) |
| 429 | `too_many_requests` | [Too many requests](#rate-limits) |

### POST /keys/current/revoke

Call it when the user signs out in your app. The key stops working. The body is empty, but `Content-Length: 0` is needed over HTTP/1.1, or the answer is 411: add it if your HTTP client does not.

```sh
curl -d '' https://api.lango.sh/api/integrations/v1/keys/current/revoke \
  -H "Authorization: Bearer $KEY"
```

The response is 204 without a body, or 401 `invalid_key` if the key no longer works.

## Rate limits

| Method | Limit |
|---|---|
| `/device/code` | 20 requests in 10 minutes from one network |
| `/words` | 60 requests a minute for each key |

Over the limit the status is 429. Wait as many seconds as the `Retry-After` header says.

## Languages

| Code | Language |
|---|---|
| `ar` | Arabic |
| `cs` | Czech |
| `da` | Danish |
| `de` | German |
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `hi` | Hindi |
| `hu` | Hungarian |
| `it` | Italian |
| `ja` | Japanese |
| `ko` | Korean |
| `nb` | Norwegian (Bokmål), also `no` |
| `nl` | Dutch |
| `pl` | Polish |
| `pt` | Portuguese |
| `ru` | Russian |
| `sv` | Swedish |
| `tr` | Turkish |
| `zh` | Chinese |

Any two can be paired. Letter case does not matter, and what follows the language is ignored: `pt-BR` is `pt`.

## Advice

- Send only new words. If the user deletes a word and you send it again, it comes back.
- After a network error or a 5xx status (its body may not be JSON), send the same words again: those already added come back as `exists`.
- Send words in batches, not one request for each.
- Store the key like a password: not in logs, URLs or synced settings.
- Choose a name the user will recognise in the list of connected apps, and keep it the same.
