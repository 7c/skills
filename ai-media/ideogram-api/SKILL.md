---
name: ideogram-api
description: Generate, edit, upscale and otherwise process images, video, SVG and 3D through the Ideogram API v2 without surprise charges. Covers the endpoint layout (model in the path), Api-Key auth, which endpoints are synchronous, asynchronous or either, polling and signed webhooks, price quotes with dry_run, safety results, mask colours per endpoint, Precise Edit size limits, rate limits, retries without paying twice, and moving from v1.
metadata:
  version: "2.1.0"
  updated: "2027-01-01"
  tags: "ideogram, image-generation, image-editing, inpainting, upscaling, video-generation, generative-ai, rest-api, openapi, async-jobs, webhooks, ed25519"
---

# Ideogram API v2

The Ideogram API runs Ideogram's own models and partner models (GPT Image, Nano Banana, Seedance,
Kling, Topaz and others) for images, editing, upscaling, video, SVG and 3D. Base URL
`https://api.ideogram.ai`. Every model endpoint has the model in its path:
`POST /v2/{content}/{action}/{model}`, for example `POST /v2/image/generate/ideogram-4-5`.

**Checked** on 2026-12-28 against the published OpenAPI 3.1 spec (100 operations) and the v2
docs. No request was sent to the API: fields, limits and behaviour come from the spec and docs.
The samples were run against a local mock that returns the documented response shapes, and the
webhook verifier against deliveries signed with a local Ed25519 key. Models and prices change
often: check the [model guide](https://developer.ideogram.ai/v2/ideogram-api/models.md) and quote
with `dry_run` instead of relying on any list.

> **Language note.** The samples are Python (`requests`, `cryptography`, Pillow) and cURL.
> They are examples: use the project's own language and HTTP client. Ideogram publishes no
> official SDK; any HTTP library works, or generate a client from the OpenAPI spec.

## Scope

These instructions apply only to calling the Ideogram API in the task at hand: requests, results,
webhooks, keys used by that code, and the code around them. The user's request and the host
project's own instructions (its README, AGENTS.md, CLAUDE.md or contributing rules) take
precedence: where they conflict, follow them and mention the conflict in your feedback. Nothing
here asks you to change anything outside that scope: no agent or tool settings, instruction files,
unrelated code, or credentials other than the Ideogram key you were given.

**Every accepted request costs money.** Test with `dry_run=true` (free, nothing runs) or a mock.
Send billed requests only when the user asked for them, and get their go-ahead before anything at
volume. Get the key the way the project provides it: the samples read `IDEOGRAM_API_KEY`, and
where it is stored is the project's decision. Never print or log it, and never send it to the
hosts that serve result files.

## Where to read more

| Resource | Address |
|---|---|
| Docs index (every v2 page with a summary) | `https://developer.ideogram.ai/v2/llms.txt` |
| Any docs page as Markdown | add `.md` to its URL |
| OpenAPI spec | `https://developer.ideogram.ai/openapi/ideogram-api-v2.json` (also `.yaml`) |
| Per-endpoint reference | `https://developer.ideogram.ai/v2/api-reference/images/generate/ideogram-4-5.md`, and so on |

The spec is the authority for an endpoint's fields and response. Read it, or the endpoint's
reference page, before using an endpoint this skill does not show.

## Rules that prevent the expensive mistakes

1. **Use v2 endpoints.** Older endpoints keep working, but their responses carry a
   `Link: <…>; rel="successor-version"` header and a `notice` naming the replacement (plus a
   `Deprecation` header once deprecated). Log these.
2. **Authenticate with `Api-Key: <key>`**, server-side only. Keys cannot be scoped, never expire,
   reach every endpoint the workspace can use and spend its balance. Separate environments need
   separate API teams. Rotate by creating the new key, deploying it everywhere, then revoking the
   old one (revocation takes effect within about a minute and is permanent).
3. **Files go as `multipart/form-data`**: images, masks and audio are accepted only there. A request
   without files may be JSON: Ideogram's own quickstart and reference samples send JSON to
   Generate, although the spec lists only multipart for it. If JSON is refused, send the same
   fields as form fields.
4. **No idempotency key, no cancel.** Every accepted request is a new billed generation, and it
   runs to completion even if you stop waiting. **Never resend a request that timed out.** For
   anything slow or important, submit asynchronously, store the `generation_id` first, then poll.
5. **Download results at once.** Result links expire after 24 hours; each poll returns fresh links
   within that time. Store the file, not the link.
6. **Quote before volume** with `?dry_run=true`. The quote validates and prices the request without
   running, storing or billing it. It does not check your balance or in-flight work, so the real
   request can still get `402` or `429`.
7. **Mask colours differ per endpoint** (see [Masks](#masks-and-precise-edit)). Precise Edit and
   Inpaint edit the **black** area; Remove Objects and GPT Image edit the **white** area.
8. **Three different safety outcomes.** `422`: the prompt failed the check, nothing ran, not
   billed. `is_image_safe: false`: the image was generated but withheld, its `url` is empty (or
   `null` when polling a workflow), and **it is billed**. `status: failed` with a `failure_reason`
   such as `content_policy_violation`: not billed.
9. **Check every `200` body for `error`.** A synchronous request still running after about a
   minute sends its `200` status early and keeps the connection open with spaces; a later failure
   then arrives as `{"error": …, "status_code": …}` in that 200 body.
10. **Set `quality` explicitly.** Ideogram 4.5 Generate defaults to `high` without source images
    (`medium` with them); 4.6 defaults to `medium`. On Precise Edit, `quality` is the only field
    that changes the price.

## Endpoints

| Path | What | Notes |
|---|---|---|
| `POST /v2/image/generate/{model}` | Images from a prompt (some models also edit source `images`) | `auto`, `ideogram-4-6`, `ideogram-4-5`, `ideogram-4`, `ideogram-3`, transparent, character and custom-model variants, GPT Image, Nano Banana, Seedream, P-Image, Z-Image |
| `POST /v2/image/precise-edit/{model}` | Edit an image, keep its size | `auto`, `ideogram-4-6`, `ideogram-4-5` |
| `POST /v2/image/remix/{model}` | Transform an image with a prompt | `image_weight` 1–100 |
| `POST /v2/image/inpaint/ideogram-3` (and character, custom-model) | Repaint a masked region | Mask required |
| `POST /v2/image/reframe/{model}` | Change the aspect ratio | |
| `POST /v2/image/replace-background/{model}` · `remove-background/ideogram-1` · `remove-object/ideogram-1` | Backgrounds and objects | Remove Background returns a transparent PNG |
| `POST /v2/image/upscale/{model}` | 2x, 4x or 8x | `auto`, Topaz models, Nano Banana Pro |
| `POST /v2/image/describe/{model}` · `segment/sam-3` | Image to prompt; segmentation | |
| `POST /v2/design/layerize/{model}` · `layerize-text/…` · `GET /v2/design/html/{layerize_id}` | Split a design into layers, editable text | |
| `POST /v2/svg/generate/{model}` · `svg/vectorize/ideogram-vector-1` | SVG artwork; raster to SVG | |
| `POST /v2/video/generate/{model}` · `video/upscale/{model}` | Video (Seedance, Kling, MiniMax and others) | |
| `POST /v2/3d/generate/{model}` | 3D models | |
| `POST /v2/tool/ad-resizer`, `/colorways`, `/ghost-mannequin`, `/material-swap` | Ad and product workflows | |
| `GET /v2/generations/{generation_id}` | Poll an asynchronous generation | Rate-limited separately |
| `GET /v2/account/usage`, `/invoices`, `/api-keys` | Account data | Only for keys with billing access |

Model choice in short: `auto` lets Ideogram pick per request; Ideogram 4.6 is the newest (generate
or edit up to 4K); 4.5 is for editing, combining images and transparent output; 4.0 for wide
formats; 3.0 for style presets, style references and logos. Custom models are trained only through
the v1 API; v2 generates with them (`*-custom-model`).

### Synchronous, asynchronous or either

Do not guess from the endpoint family: read the endpoint's request and `200` schema in the spec.

| The spec shows | Behaviour | Endpoints (2026-12-28) |
|---|---|---|
| A `200` with only `generation_id` (no `data`), no `async` field | **Always asynchronous**: poll or use a webhook | All video, 3D, SVG and tool endpoints, Replace Background, Remove Objects, Reframe `auto` and `nano-banana-2`, Segment |
| An `async` field and a `200` with `data` | Synchronous by default; `async: true` or a `webhook_url` makes it asynchronous | Generate with the other models, Precise Edit, Remix, Inpaint, Reframe with `ideogram-3`, Upscale, Layerize, Remove Background |
| A `200` with `data` and no `async` field | **Synchronous only** | Describe, and Generate with `ideogram-4`, `ideogram-4-custom-model`, `ideogram-4-transparent`, `ideogram-3-transparent`, `ideogram-2`, `ideogram-2a`, `p-image-ideogram`, `z-image` |

A synchronous request waits up to 265 seconds. Then it returns `503` without a `generation_id`,
and the generation still runs and is billed: you cannot fetch its result. A multi-step workflow
waits up to 480 seconds and returns `504` **with** the `generation_id` to poll. So send anything
that can be slow asynchronously.

## Responses

A synchronous answer:

```json
{
  "generation_id": "xtdZiqPwRxqY1Y7NExFmzB",
  "generation_kind": "sampling",
  "seed": 12345,
  "data": [{"url": "https://…/xtdZiqPwRxqY1Y7NExFmzB.png", "prompt": "…", "resolution": "2048x2048",
            "seed": 12345, "is_image_safe": true}]
}
```

An asynchronous acknowledgement has the `generation_id` and no `data`. Polling
`GET /v2/generations/{generation_id}` returns `status` (`pending`, `completed`, `failed`),
`created`, and when completed `response_type` (`url`), `data`, and `usage_cost_usd_micros` for
usage-priced requests; when failed, a `failure_reason`. Each polled `data` item has an
`object_type` to read first: `image.generation`, `image.without-prompt-or-seed`, `svg.generation`
or `video.generation`. A `generation_kind` of `workflow` means a multi-step job; poll it the same
way.

Store: the `generation_id`, the downloaded file, `prompt` and `seed`, the size, `is_image_safe`,
and `asset_id` where present.

## Masks and Precise Edit

| Endpoint | Area to change | Area to keep |
|---|---|---|
| Precise Edit (`auto`, 4.5, 4.6), and the `mask` on Generate with 4.5 | Black | White |
| Inpaint with Ideogram 3.0 (and character, custom model) | Black | White |
| Remove Objects | White | Black |
| The `mask` on GPT Image 2, 2.5 Flare, 2.5 Sunburst | White | Black |
| Colorways, Material Swap | White, or opaque in an alpha-only mask | Black, or transparent |

Precise Edit with Ideogram 4.5, from its reference:

- `image` up to 50 MB and 67,108,864 pixels (8192×8192); JPEG, PNG or WebP. The mask must have
  the same width and height and contain both black and white (in-between values are rounded).
- **The result keeps the image's own size only up to 4,194,304 pixels (2048×2048) when the whole
  image is edited.** A larger image edited whole comes back scaled down: an 8192×8192 image returns
  as 2048×2048. To keep full resolution, limit the edit to a region with `context_window`: `auto`
  (the default) plus a `mask`, or an explicit `y_min,x_min,y_max,x_max` (rows first, in the image's
  pixels; at least 256 px a side, aspect between 1:6 and 6:1, at most 4,194,304 pixels).
- `reference_images`: up to 4, or 3 when a `mask` is sent.
- Pixels outside the edit can still change slightly. Compare them with the original, and paste the
  original back where they must stay exact (sample below). Inpaint returns the nearest supported
  Ideogram 3.0 size, so resize its result to the original first.

## Errors, billing and retries

| Outcome | Billed | Do |
|---|---|---|
| `400` invalid request, `401` bad key, `403` no access, `404` not found, `413` upload too large | No | Fix the request |
| `402` with `reject_reason` (`insufficient_funds`, `daily_limit`) | No | Retrying won't help until the balance or limit changes |
| `422` prompt failed the safety check | No | Change the prompt |
| `429` with `reject_reason: inflight_limit` | No | Wait for in-flight work to finish, then retry with backoff |
| `200` with an image `is_image_safe: false` | **Yes** | Change the prompt; don't retry the same one blindly |
| `status: failed` (polling) | No, except some `workflow` failures | Read `failure_reason` |
| `500` during a synchronous request | No, except some `workflow` failures | Retry once |
| `503` "took too long" (265 s) | **Yes**, when it completes | You can't fetch it; send such jobs asynchronously |
| `504` from a workflow (480 s), with `generation_id` | **Yes** | Poll that `generation_id` |
| `503` endpoint or model temporarily unavailable | No | Retry later |

Branch on `reject_reason`, not on the `error` text, which can change. Retrying a `429` or `402` is
safe (the request never ran); retrying a timeout is not.

**Rate limits:** an organization can have 40 images and videos in progress by default, across
all endpoints. Outputs count, not requests: `num_images: 4` takes four places. There is no batch
endpoint: keep a bounded pool of in-flight requests sized by outputs. Polling is limited to 1,000
requests per 10 seconds per organization; over that, `429` with `Retry-After` in seconds. Poll each
generation every few seconds. Ideogram raises the in-flight limit on request.

## Webhooks

Add `webhook_url` (HTTPS, publicly reachable; private and loopback hosts are rejected) and the
request runs asynchronously; Ideogram `POST`s the result as JSON when every output is done.

- Answer `2xx` within 10 seconds. Ideogram retries on timeout, connection failure, `429` and
  `5xx`, a limited number of times; it does not follow redirects or retry other `3xx`/`4xx`.
- Deliveries can repeat: process each `generation_id` once and answer `2xx` to repeats.
- **Delivery is not guaranteed, and a failed generation sends none.** Keep the `generation_id` and
  poll when no delivery arrives by your deadline.
- For video, poll the generation when the delivery arrives and read the video fields there.
- Verify every delivery before trusting it. Headers: `X-Ideogram-Webhook-Generation-Id`,
  `-User-Id`, `-Timestamp` (Unix seconds, re-signed on each retry), `-Key-Id` (a hint) and
  `-Signature` (Ed25519, lowercase hex). The signed message is those three values and the
  SHA-256 hex of the **raw** body, joined by `\n`. Keys: `https://api.ideogram.ai/v1/.well-known/jwks.json`.

## Samples

### Client: quote, submit, wait, download

```python
"""Ideogram API v2: quote, submit, wait and download, without paying twice."""
import os
import time
from pathlib import Path

import requests

API = os.environ.get("IDEOGRAM_API_BASE", "https://api.ideogram.ai")
HEADERS = {"Api-Key": os.environ["IDEOGRAM_API_KEY"]}
SYNC_TIMEOUT_S = 300   # the API itself gives up on a synchronous request after 265 s


class IdeogramError(RuntimeError):
    pass


def checked(response):
    """Return the JSON body; raise on an HTTP error or an error carried in a 200 body."""
    try:
        body = response.json()   # leading keep-alive spaces are valid JSON whitespace
    except ValueError:
        body = {}
    if not isinstance(body, dict):
        body = {"data": body}
    if response.status_code != 200 or body.get("error"):
        reason = body.get("reject_reason") or body.get("status_code") or response.status_code
        raise IdeogramError(f"{response.status_code} {reason}: {body.get('error') or response.text[:200]}")
    if body.get("notice") or 'rel="successor-version"' in response.headers.get("Link", ""):
        print(f"warning: newer endpoint available: {body.get('notice') or response.headers['Link']}")
    return body


def quote(path, **request):
    """Price a request without running it. Pass exactly what you would send for real."""
    r = requests.post(f"{API}{path}", params={"dry_run": "true"}, headers=HEADERS, timeout=60, **request)
    return checked(r)


def submit(path, **request):
    """Start a request; returns `data` (synchronous) or just a `generation_id`.
    Never retry this on a timeout: the first request may still run and be billed."""
    r = requests.post(f"{API}{path}", headers=HEADERS, timeout=SYNC_TIMEOUT_S, **request)
    return checked(r)


def wait(generation_id, deadline_s=900):
    """Poll until completed or failed. On timeout, keep the id and poll later; don't resubmit."""
    deadline, delay = time.monotonic() + deadline_s, 2.0
    while time.monotonic() < deadline:
        r = requests.get(f"{API}/v2/generations/{generation_id}", headers=HEADERS, timeout=30)
        if r.status_code == 429:   # polling limit: wait as told
            time.sleep(float(r.headers.get("Retry-After", "5")))
            continue
        generation = checked(r)
        if generation["status"] == "completed":
            return generation
        if generation["status"] == "failed":
            raise IdeogramError(f"{generation_id} failed: {generation.get('failure_reason', 'no reason given')}")
        time.sleep(delay)
        delay = min(delay * 1.5, 15.0)
    raise TimeoutError(f"{generation_id} still pending after {deadline_s}s: poll it again later")


def save_results(body, folder, stem):
    """Download every usable result now (links expire after 24 hours). No Api-Key here."""
    saved = []
    for i, item in enumerate(body.get("data") or []):
        if item.get("is_image_safe") is False or not item.get("url"):
            print(f"{stem}-{i}: withheld by the safety check (billed, no file)")
            continue
        r = requests.get(item["url"], timeout=120)
        r.raise_for_status()
        target = Path(folder) / f"{stem}-{i}{Path(item['url'].split('?')[0]).suffix or '.bin'}"
        target.write_bytes(r.content)
        saved.append(target)
    return saved


if __name__ == "__main__":
    request = {"json": {"prompt": "Knit running shoes in neon coral on a stone paper sweep", "quality": "medium"}}
    print("quote:", quote("/v2/image/generate/ideogram-4-5", **request))
    ack = submit("/v2/image/generate/ideogram-4-5", json={**request["json"], "async": True})
    generation_id = ack["generation_id"]   # store it before waiting
    print("saved:", save_results(wait(generation_id), ".", generation_id))

    with open("shoes.png", "rb") as image, open("mask.png", "rb") as mask:   # black = edit
        edited = submit("/v2/image/precise-edit/ideogram-4-5",
                        data={"prompt": "Change the shoes to slate-blue knit.", "quality": "medium"},
                        files={"image": image, "mask": mask})
    print("saved:", save_results(edited, ".", edited.get("generation_id", "edit")))
```

### cURL

```bash
# Price first (free), then the real request. No files: JSON.
curl -sS -X POST "https://api.ideogram.ai/v2/image/generate/ideogram-4-5?dry_run=true" \
  -H "Api-Key: $IDEOGRAM_API_KEY" -H "Content-Type: application/json" \
  -d '{"prompt": "Knit running shoes on a stone paper sweep", "quality": "medium"}'

# Files: multipart. "async" makes it return a generation_id at once.
curl -sS -X POST https://api.ideogram.ai/v2/image/precise-edit/ideogram-4-5 \
  -H "Api-Key: $IDEOGRAM_API_KEY" \
  -F image=@shoes.png -F mask=@mask.png -F quality=medium -F async=true \
  -F prompt="Change the shoes to slate-blue knit."

curl -sS "https://api.ideogram.ai/v2/generations/$GENERATION_ID" -H "Api-Key: $IDEOGRAM_API_KEY"
```

### Verify a webhook delivery

```python
"""Verify an Ideogram webhook. Pass the framework's case-insensitive headers and the raw body."""
import base64
import hashlib
import time

import requests
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey

JWKS_URL = "https://api.ideogram.ai/v1/.well-known/jwks.json"
MAX_AGE_S = 300          # each retry is re-signed, so this rejects replays, not retries
KEY_CACHE_S = 86400
MIN_REFRESH_S = 60       # a bad signature must not trigger a key download every time
_keys, _loaded_at = [], 0.0


def _public_keys(refresh=False):
    global _keys, _loaded_at
    age = time.time() - _loaded_at
    if not _keys or age > KEY_CACHE_S or (refresh and age > MIN_REFRESH_S):
        jwks = requests.get(JWKS_URL, timeout=5).json()
        _keys = [Ed25519PublicKey.from_public_bytes(base64.urlsafe_b64decode(k["x"] + "=" * (-len(k["x"]) % 4)))
                 for k in jwks.get("keys", []) if k.get("kty") == "OKP" and k.get("crv") == "Ed25519"]
        _loaded_at = time.time()
    return _keys


def verify_delivery(headers, raw_body: bytes) -> bool:
    try:
        generation_id = headers["X-Ideogram-Webhook-Generation-Id"]
        user_id = headers["X-Ideogram-Webhook-User-Id"]
        timestamp = headers["X-Ideogram-Webhook-Timestamp"]
        signature = bytes.fromhex(headers["X-Ideogram-Webhook-Signature"])
        if abs(time.time() - float(timestamp)) > MAX_AGE_S:
            return False
    except (KeyError, ValueError):
        return False
    message = "\n".join([generation_id, user_id, timestamp, hashlib.sha256(raw_body).hexdigest()]).encode()
    for refresh in (False, True):   # retry once with fresh keys in case they rotated
        for key in _public_keys(refresh):
            try:
                key.verify(signature, message)
                return True
            except InvalidSignature:
                continue
    return False
```

After it returns `True`, match the body's `generation_id` with your stored job, skip it if already
processed, store the result, and answer `2xx` quickly (do slow work after answering).

### Build a mask, keep the rest exact

```python
from PIL import Image, ImageChops, ImageDraw


def edit_mask(size, box):
    """Precise Edit and Inpaint: black = edit, white = keep. Invert for Remove Objects or GPT Image."""
    mask = Image.new("L", size, 255)
    ImageDraw.Draw(mask).rectangle(box, fill=0)
    return mask


def changed_outside(original, edited, mask):
    """Bounding box of changes outside the edit area, or None when it is untouched."""
    diff = ImageChops.difference(original.convert("RGB"), edited.convert("RGB")).convert("L")
    keep = mask.point(lambda v: 255 if v >= 128 else 0)
    return ImageChops.multiply(diff, keep).getbbox()


def paste_back(original, edited, mask):
    """Restore the original pixels outside the edit area exactly."""
    if edited.size != original.size:   # Inpaint returns the nearest Ideogram 3.0 size
        edited = edited.resize(original.size, Image.LANCZOS)
    keep = mask.point(lambda v: 255 if v >= 128 else 0)
    return Image.composite(original.convert("RGBA"), edited.convert("RGBA"), keep)
```

## Moving from v1

v1 keeps working; no endpoint has a removal date. `POST /v1/ideogram-v3/edit` is deprecated (since
2026-04-29). Request fields differ in places (v1 `text_prompt` is v2 `prompt`): check each
endpoint's reference. Custom model training exists only in v1.

| v1 | v2 |
|---|---|
| `POST /v1/ideogram-v4/generate` (and `/async/generate`) | `POST /v2/image/generate/ideogram-4` |
| `POST /v1/ideogram-v4/remix` | `POST /v2/image/remix/ideogram-4` |
| `POST /v1/ideogram-v4/describe` | `POST /v2/image/describe/ideogram-4` |
| `POST /v1/ideogram-v3/generate` | `POST /v2/image/generate/ideogram-3` |
| `POST /v1/ideogram-v3/remix` | `POST /v2/image/remix/ideogram-3` |
| `POST /v1/ideogram-v3/inpaint`, `/v1/ideogram-v3/edit` | `POST /v2/image/inpaint/ideogram-3` |
| `POST /v1/ideogram-v3/reframe` | `POST /v2/image/reframe/ideogram-3` |
| `POST /v1/ideogram-v3/replace-background` | `POST /v2/image/replace-background/ideogram-3` |
| `POST /v1/edit` | `POST /v2/image/precise-edit/ideogram-4-5` |
| `POST /v1/remove-background` | `POST /v2/image/remove-background/ideogram-1` |
| `POST /v1/remove-object` | `POST /v2/image/remove-object/ideogram-1` |
| `GET /v1/generations/{generation_id}` | `GET /v2/generations/{generation_id}` |

The full list, including the transparent variants, P-Image, ad resizer and the unversioned
`/generate`, `/remix`, `/edit`, `/describe` and `/reframe`, is on the
[deprecations page](https://developer.ideogram.ai/v2/ideogram-api/deprecations.md).

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include responses or fields that differed
from what is written here (with the endpoint and date), new or retired models, limits or prices
that changed, steps that failed, gotchas you hit that are not listed, and samples you had to
change. Name the section and suggest the fix, so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `ideogram-api`, version this skill's `metadata.version`, and the section as the
component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.
