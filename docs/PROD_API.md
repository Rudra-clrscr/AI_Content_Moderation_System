# BONC Modra AI — Production API: how it works and how to call it

**Base URL:** `https://boncaiprodapi.boncnetwork.com`
**Swagger (try every endpoint in the browser):** `https://boncaiprodapi.boncnetwork.com/docs`

This page is the short guide for the teams that call the production moderation service: the
**.NET backend** (customer platform), which sends member content for a decision, and the
**admin frontend**, which manages moderation. Every field and every endpoint is described in full
in [API_REFERENCE.md](API_REFERENCE.md); this page covers what you need to integrate with
production and links there for the rest.

**The complete list of production endpoints, with their full URLs, is in
[section 7](#7-every-production-endpoint).**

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

**The .NET server calls these endpoints, never the browser.** That is how the customer platform
is built: the member's browser talks to .NET, and .NET calls this service and acts on the result.
The moderation endpoints send no CORS headers, so a browser call to them is blocked by design.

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

## 7. Every production endpoint

All 54 operations the service defines, as they behave on production. The base URL is
`https://boncaiprodapi.boncnetwork.com`; each row gives the full URL. Each one is also in Swagger
at `/docs`, and described in full in [API_REFERENCE.md](API_REFERENCE.md).

**Who may call it:**
- **.NET**: the .NET backend, server to server. Open today; `Authorization: Bearer <SERVICE_TOKEN>` once the token is switched on ([section 3](#authentication)).
- **Admin**: a BONC admin sign-in, `Authorization: Bearer <BONC AuthToken>` ([section 4](#4-the-admin-apis-admin-panel)).
- **Anyone**: no credentials.

**Status on production:** ✅ available · ⛔ not available on production (answers `404`, see the
note under its table).

### Moderation: what the .NET backend calls

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/moderate` | Moderate text | .NET | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/moderate/media` | Moderate one uploaded image (PDF and video are accepted unchecked) | .NET | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/moderate/unified` | Moderate text, an image, or both in one call | .NET | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/moderate/{request_id}` | Fetch the result of an async request | .NET | ⛔ |

⛔ `GET /v1/moderate/{request_id}` answers `404 not_supported`: production runs in **sync** mode,
so every moderation call returns its decision directly and there is nothing to fetch later.

### Health, status and documentation

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/health` | Liveness: is the process up | Anyone | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/ready` | Readiness and diagnostics: models loaded, auth modes, unchecked content types | Anyone | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/docs` | Swagger UI | Anyone | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/openapi.yaml` | The OpenAPI spec (import into Postman) | Anyone | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/demo` | Browser demo page | Anyone | ⛔ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/articles` | Reference front-end | Anyone | ⛔ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/articles/{name}` | One file of the reference front-end | Anyone | ⛔ |

⛔ `/demo` and `/articles` are development pages. They are switched off on production
(`DEMO_PAGE=0`) and not routed to the service at all.

### Admin: sign-in and health

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/auth/me` | Who the token is signed in as; the quickest token check | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/health` | Runs each model and database once; recent traffic | Admin | ✅ |

### Admin: moderation levels

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-levels` | Every level, the default, and each content type's setting | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-levels/{content_type}` | Change one content type, live: on/off, level or thresholds | Admin | ✅ |
| `DELETE` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-levels/{content_type}` | Make one content type follow the default again | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-settings` | Summary for the dashboard: one on/off and one level | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-settings` | Apply one on/off and one level to **every** content type | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/model/reload` | Hot-swap the text model (`X-Admin-Token` only) | Operators | ⛔ |

⛔ `POST /v1/admin/model/reload` answers `404` because no `ADMIN_TOKEN` is set on production. A
BONC admin sign-in can never use it. To load a new model, operators restart the service
([PROD_SERVER.md](../deploy/PROD_SERVER.md)).

### Admin: moderation log and overrides

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs` | Search and page through decisions | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/{request_id}` | One decision in full | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/{request_id}/override` | Overturn a decision (approve a refusal, or refuse an approval) | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/override` | Overturn a decision found by `content_type` + `content_id` | Admin | ✅ |
| `DELETE` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/{request_id}/override` | Undo an override | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/export` | Download the filtered log as text, Word or Excel | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/repeat-offenders` | Members refused too often | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs/repeat-offenders/{user_id}` | One member's record | Admin | ✅ |
| `DELETE` | `https://boncaiprodapi.boncnetwork.com/v1/admin/moderation-logs` | **Delete the whole production log.** No filter, no undo. | Admin | ✅ |

### Admin: blocking

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/blocked-clients` | List blocked members, addresses and networks | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/blocked-clients` | Block a member, an address or a network | Admin | ✅ |
| `DELETE` | `https://boncaiprodapi.boncnetwork.com/v1/admin/blocked-clients/{value}` | Unblock | Admin | ✅ |

Block **members** (by `user_id`), not addresses: every post reaches this service from the .NET
server's address, so blocking an address in the log can block the whole platform.

### Admin: image dataset and training

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/categories` | List image categories | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/categories` | Create a category | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/categories/{name}` | Update a category | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images` | Page through the dataset's images | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/{image_id}` | One image record | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/{image_id}/file` | The image itself | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/upload` | Add an image to the dataset | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/batch` | Bulk select, bulk allow/block, per-image changes | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/train` | Retrain the image model and put it live | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/preset` | Switch the policy preset | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/history` | The last ten training runs | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/images/load-all` | Import the image folder into the database | Admin | ✅ |

### Admin: visual policy (image rules in words)

| Method | URL | What it does | Who | Prod |
|---|---|---|---|---|
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/labels` | The visual policy, as written | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/labels/{name}` | Create or replace a rule | Admin | ✅ |
| `DELETE` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/labels/{name}` | Remove a rule | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/labels/{name}/phrasings` | Add one phrasing to a rule | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/exemplars` | List example pictures | Admin | ✅ |
| `PUT` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/exemplars` | Mark pictures "refuse like this", "allow like this", or clear | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/preview` | Try phrasings against the stored images before saving | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/reset` | Back to the policy as it shipped | Admin | ✅ |
| `GET` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/sync` | Do the rules and the image categories agree? | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/sync/{name}` | Settle one disagreement | Admin | ✅ |
| `POST` | `https://boncaiprodapi.boncnetwork.com/v1/admin/policy/test-image` | Would this picture be refused, and by what? | Admin | ✅ |

Everything in the admin tables changes **production** the moment it is called. Retraining, the
policy and the levels decide what real members can publish. Try a change on staging first.

---

## See also

- [API_REFERENCE.md](API_REFERENCE.md): every endpoint, field and error in full
- [openapi.yaml](openapi.yaml): the machine-readable spec (import into Postman), also at `/openapi.yaml`
- [../deploy/PROD_SERVER.md](../deploy/PROD_SERVER.md): how the production server is run (for operators)
