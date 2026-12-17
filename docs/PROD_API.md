# BONC Modra AI — Production API: how it works and how to call it

**Base URL:** `https://boncaiprodapi.boncnetwork.com`
**Swagger (try every endpoint in the browser):** `https://boncaiprodapi.boncnetwork.com/docs`

This page is the short guide for the teams that call the production moderation service: the
**.NET backend** (customer platform), which sends member content for a decision, and the
**admin frontend**, which manages moderation. Every field and every endpoint is described in full
in [API_REFERENCE.md](API_REFERENCE.md); this page covers what you need to integrate with
production and links there for the rest.

---

## 1. Production and staging are separate

| | Production | Staging |
|---|---|---|
| Base URL | `https://boncaiprodapi.boncnetwork.com` | `https://boncaistageapi.boncnetwork.com` |
| Called by | prod .NET backend, prod admin panel (`https://admin.boncnetwork.com`) | stage .NET backend, stage admin panel, local testing |
| Data | its own database, models, admin settings and moderation log | its own |

**The rule: production systems call the production URL, and staging systems call the staging
URL.** Both offer the same APIs (customer platform and admin) on one domain each. They share no
data: an admin who retrains the image model, changes a moderation level or blocks a member on
staging changes nothing on production, and the reverse. Keep the base URL in configuration
(one value per environment), never hard-coded.

---

## 2. How a request is decided

Every submission goes through the same steps, and the response says which step decided it
(`Data.decided_by`):

1. **Is moderation on for this content type?** Admins can switch moderation off per content
   type. If it is off, nothing is checked: the content is **approved unchecked**,
   `decided_by: "disabled"`, and `Message` says "Published without being checked".
2. **Rule gate** (`gate`): fast word and pattern rules, such as abusive-language lists.
3. **Text model** (`model`, `targeted`, `sentence`, `grievance`): BONC Modra AI scores the
   whole text, then each sentence. One unacceptable sentence rejects the whole submission.
4. **Image check** (images only): the visual model looks at the picture, and OCR reads any
   writing in it, which then goes through the text steps above.

How strict steps 3 and 4 are depends on the **moderation level** the admins set for each content
type. Because admins can change it at any time, the same text can be approved today and
rejected tomorrow.

The current state is public:

```bash
curl -s https://boncaiprodapi.boncnetwork.com/ready
```

`Data.moderation_disabled_for` lists the content types that are currently **not** checked. `[]`
means all are checked.

---

## 3. Calling it from the .NET backend (customer platform)

### Authentication

Production currently accepts `/v1/moderate*` **without a token**. It can be switched on later
without changing the API: you then send

```
Authorization: Bearer <SERVICE_TOKEN>
```

and a call without it gets `401`. **Build the header in now, from a config value that is empty
today**, so switching it on is a configuration change on both sides, not a release.

**Call from the server, not the browser.** The moderation endpoints send no CORS headers, so a
browser on the BONC website cannot call them. Your .NET server calls them and passes the result
on.

### The content types

`content_type` must be one of these, or the call is refused with `400 invalid_content_type`:

`post` · `group_post` · `article` · `network_article` · `product_listing` · `advertisement` ·
`business_profile` · `business_proposal` · `proposal` · `request` · `video` · `job`

It selects that content type's moderation level and the wording of the message shown to the
author. Send the **whole form as one string** (title + body + tags, …): harm split across fields
is still harm. The table in [API_REFERENCE.md §2](API_REFERENCE.md#joining-fields-into-one-content)
lists what to join for each content type.

### Text: `POST /v1/moderate`

```bash
curl -X POST https://boncaiprodapi.boncnetwork.com/v1/moderate \
  -H "Content-Type: application/json" \
  -d '{"content":"Hiring a senior accountant in Delhi. Apply with your CV.",
       "content_type":"job", "content_id":"JOB-10293", "user_id":"48213"}'
```

| Field | Required | Notes |
|---|---|---|
| `content` | yes | the text, up to 25,000 characters |
| `content_type` | yes | one of the values above |
| `content_id` | no | your own ID for the item; returned as a string, and lets admins find and override the decision later |
| `user_id` | no, but **send it** | the member's ID (or the `X-User-Id` header). Needed for blocking a member and for the repeat-offender reports. |

### Image: `POST /v1/moderate/media`

`multipart/form-data`, **one file per call**, up to **15 MB**:

```bash
curl -X POST https://boncaiprodapi.boncnetwork.com/v1/moderate/media \
  -F "file=@photo.jpg" -F "content_type=post" -F "content_id=POST-77" -F "user_id=48213"
```

The file type is detected from its bytes, not its name. **Only images are checked.** PDFs and
videos are accepted and approved **without being checked** (the response says so).

### Text and image together: `POST /v1/moderate/unified`

One call for a post that has text, an image, or both. It runs only the checks it has input
for, and rejects if either check rejects:

```bash
curl -X POST https://boncaiprodapi.boncnetwork.com/v1/moderate/unified \
  -F "content=Our new showroom is open" -F "file=@showroom.jpg" \
  -F "content_type=post" -F "content_id=POST-78" -F "user_id=48213"
```

JSON works too when there is no file. `Data.checks.text.executed` and
`Data.checks.image.executed` say which checks ran.

### Reading the response

Every moderation response uses the BONC `ApiResponse` envelope: `Success`, `Message`, `Data`.

```json
{
  "Success": true,
  "Message": "Content approved for publication.",
  "Data": {
    "Action": "approved",
    "Note": null,
    "decision": "approved",
    "decided_by": "model",
    "risk_score": 0.0067,
    "request_id": "7c9a30fd-d52c-4222-a9e9-5f99bf2bc85c",
    "content_id": "JOB-10293",
    "content_type": "job",
    "feedback": null,
    "targeted_segments": [],
    "sentence_scores": [],
    "word_scores": []
  }
}
```

(Shortened. The full list of fields is in [API_REFERENCE.md §4](API_REFERENCE.md#4-the-result-payload-field-by-field).)

**What to do with it:**

| `Data.Action` | Do this |
|---|---|
| `"approved"` | Publish. |
| `"reject"` | Don't publish. Show the author `Data.Note` (a reason written for them) and, if you highlight text, the spans in `Data.feedback` / `targeted_segments`. |

- **Branch on `Data.Action`**, never on `Message`, whose wording can change.
- **A rejected post is not an error:** it comes back `200` with `Success: true` and
  `Action: "reject"`. Only 4xx/5xx are errors.
- If you read `Data.decision` instead, it can also be `"revise"` (the author must fix the
  highlighted part), which you must treat as a refusal. `Action` already does this for you.
- Store `Data.request_id` with the item. Admins and the logs refer to decisions by it.

### Errors

Errors use the same envelope with `Success: false`. **`Data.code` is the stable value to
branch on.**

| Status | `Data.code` | Meaning, and what to do |
|---|---|---|
| 400 | `invalid_content`, `invalid_content_type`, `invalid_json`, `invalid_content_id` | your request is wrong; `invalid_content_type` lists the `allowed` values |
| 401 | `unauthorized` | the service token is on and yours is missing or wrong |
| 403 | `member_blocked` | an admin blocked this member; tell them they can't post right now |
| 403 | `client_blocked` | an admin blocked the calling address. **If this ever happens to the .NET server itself, every post fails**: contact the moderation team. |
| 413 | `content_too_long`, `media_too_large` | over 25,000 characters or 15 MB |
| 500 | `inference_failed` | a fault on our side; `Data.request_id` lets us find it in the log |
| 502 / 503 / 504 | — | the service is restarting or overloaded |

**On 5xx or a timeout, don't publish unchecked.** Keep the item pending and retry. A restart
for a release takes up to a minute.

### Timeouts

Text usually answers in under 5 seconds; an image with writing in it can take longer. Use a
client timeout of **at least 30 s for text and 180 s for images** (the server gives up at 180 s).

---

## 4. The admin APIs (admin panel)

Everything under `/v1/admin/*`: moderation levels, the moderation log and overrides, member
blocking, the image dataset and training, and the visual policy. The full list is in
[API_REFERENCE.md §0](API_REFERENCE.md#0-every-endpoint-at-a-glance).

**Sign-in:** there are no accounts on this service. The admin signs in on BONC (.NET) as usual
and sends that sign-in token:

```
Authorization: Bearer <BONC AuthToken>
```

The service checks the token with BONC .NET and lets in users with the **Admin** or
**SuperAdmin** role.

| Response | Meaning |
|---|---|
| `401 unauthorized` | no token, or an invalid, expired or signed-out one |
| `403 not_admin` | signed in, but not an admin |
| `503 auth_unavailable` | BONC .NET could not be asked; try again |

To check that a token works:

```bash
curl -H "Authorization: Bearer <token>" https://boncaiprodapi.boncnetwork.com/v1/admin/auth/me
```

**From the browser**, only `https://admin.boncnetwork.com` is allowed to call the admin APIs on
production (CORS). The staging admin panel must use the staging URL.

**Admin responses are not wrapped** in the `Success/Message/Data` envelope when they succeed;
they return their data directly. Their errors do use the envelope (`Data.code`).

In Swagger (`/docs`): **Authorize → BoncAdmin**, paste `Bearer <token>`, then use "Try it out".

**A change made here is live on production at once**: switching a content type off, changing a
level, retraining the image model, deleting the log. Try changes on staging first.

---

## 5. Health and status

| Endpoint | Use it for |
|---|---|
| `GET /health` | Is the process up? For uptime monitors. |
| `GET /ready` | Are the models loaded, is auth on, and which content types are unchecked. `503` while the text model is loading. |
| `GET /v1/admin/health` (admin) | Runs each model and database once and shows recent traffic. |

`/ready` fields worth watching: `model_ready` and `visual.ready` (both should be `true`),
`service_auth` (`open` or `enforced`), `moderation_disabled_for`.

---

## 6. Quick test

Run these from the server that will call production. They prove the network path, the URL and
the response format in one go:

```bash
curl -s https://boncaiprodapi.boncnetwork.com/health
curl -s -X POST https://boncaiprodapi.boncnetwork.com/v1/moderate \
  -H "Content-Type: application/json" -d '{"content":"hello world","content_type":"post"}'
```

The second returns `"Success": true` and a `Data.Action`. If it **times out**, the request is
not reaching us: check the calling server's outbound firewall allows HTTPS (443) to
`boncaiprodapi.boncnetwork.com` (77.216.146.113).

---

## See also

- [API_REFERENCE.md](API_REFERENCE.md): every endpoint, field and error in full
- [openapi.yaml](openapi.yaml): the machine-readable spec (import into Postman), also at `/openapi.yaml`
- [../deploy/PROD_SERVER.md](../deploy/PROD_SERVER.md): how the production server is run (for operators)
