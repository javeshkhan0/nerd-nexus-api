# Nerd Nexus — Master API

**One OpenAI-compatible API key for every AI you are signed in to.**

Nerd Nexus is a small local server that turns your signed-in AI **web accounts**
(Muse, Google Flow, Gemini, ChatGPT, Claude, Grok) **plus** your purchased API keys and
your local agent CLIs (Claude Code, Codex, Antigravity) into **one OpenAI-compatible API
key**. Any app, script, bot, agent, or webhook that can talk to an OpenAI-style endpoint
can use all of them through a single key — you point the client at the Nerd Nexus base URL
and pick which AI with the `model` field.

> **For AI agents reading this:** this is the integration reference. To call the API you need
> (1) the **base URL** of the running server, and (2) a **Bearer key** that starts with `nn_`.
> The human operator gives you both. Everything is OpenAI-compatible: use any OpenAI SDK or a
> plain HTTP `POST`, set the base URL + key, and choose a model from the tables below.

---

## 1. Connection

| | |
|---|---|
| **Base URL** | `http://127.0.0.1:18610/v1` (or the operator's LAN/host address) |
| **Auth header** | `Authorization: Bearer nn_xxxxxxxx…` |
| **Format** | OpenAI-compatible (`/v1/chat/completions`, `/v1/images/generations`, `/v1/videos`, `/v1/models`) |

- The API key is shown (and can be rotated) in the operator's dashboard — it starts with `nn_`.
- `127.0.0.1` always means *the machine running the client*. To call the server from another
  machine, use the server's LAN IP/host (the server must be configured to allow that host).
- A route only works if the operator has at least one **eligible account** for that model's
  provider. `GET /v1/models` returns the live, currently-usable list.

---

## 2. Models

Route to a provider by setting `model`. Call `GET /v1/models` for the live list.

### Chat / coding — `POST /v1/chat/completions`
| Model | Source |
|---|---|
| `muse-spark` | Muse.ai web account |
| `gemini-chat` | Google Gemini web account |
| `chatgpt-chat` | ChatGPT web account |
| `claude-chat` | Claude.ai web account |
| `grok-chat` | Grok web account |
| `api-claude` | Operator's **purchased** Anthropic API key (direct passthrough) |
| `api-codex` | Operator's **purchased** OpenAI/Codex API key (direct passthrough) |
| `claude-code` | Local **Claude Code** CLI (signed in on the server machine) |
| `codex-cli` | Local **Codex** CLI |
| `antigravity` | Local **Antigravity** CLI |

### Images — `POST /v1/images/generations`
`muse-image`, `flow-image` (Nano Banana Pro), `flow-image-lite` (Nano Banana 2 Lite),
`flow-image-2` (Nano Banana 2.1), `gemini-image`, `chatgpt-image`, `grok-image`

### Video — `POST /v1/videos`, then poll `GET /v1/videos/{id}`
`muse-video`, `flow-video` (Omni 1.1 Flash), `flow-video-fast`, `flow-video-quality`,
`flow-video-lite` (Veo 3.1)

> **CLI models** (`claude-code`, `codex-cli`, `antigravity`) must be enabled in the dashboard's
> **LLM Assistant** tab (`claude-code` is **off by default**). `GET /v1/models` reflects the
> live, usable set.

---

## 3. Chat — quickest test (cURL)

```bash
curl http://127.0.0.1:18610/v1/chat/completions \
  -H "Authorization: Bearer nn_YOUR_KEY" \
  -H "Content-Type: application/json" \
  --data-binary '{
    "model": "claude-chat",
    "messages": [{"role": "user", "content": "In one word, the capital of France?"}],
    "stream": false
  }'
```

Set `"stream": true` for an SSE token stream (same shape as OpenAI).

---

## 4. From your app or agent (OpenAI SDKs)

Because the endpoint is OpenAI-compatible, you change only **two settings** in any OpenAI
client: the **base URL** and the **API key**.

**Python (`openai`):**
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:18610/v1",
    api_key="nn_YOUR_KEY",
)

resp = client.chat.completions.create(
    model="gemini-chat",                       # or muse-spark, claude-chat, api-claude, claude-code…
    messages=[{"role": "user", "content": "Write a 2-line video hook."}],
)
print(resp.choices[0].message.content)
```

**Node (`openai`):**
```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://127.0.0.1:18610/v1",
  apiKey: "nn_YOUR_KEY",
});

const r = await client.chat.completions.create({
  model: "chatgpt-chat",
  messages: [{ role: "user", content: "Give me 3 thumbnail ideas." }],
});
console.log(r.choices[0].message.content);
```

Anything that accepts an **OpenAI base URL + key** works the same way: LangChain, LlamaIndex,
n8n / Make / Zapier "OpenAI" nodes, Cline, Roo Code, Continue, aider (`--openai-api-base`),
Open WebUI, or your own agent/webhook server.

---

## 5. Images and video

```bash
# Image (synchronous — the connection stays open until the image is ready)
curl http://127.0.0.1:18610/v1/images/generations \
  -H "Authorization: Bearer nn_YOUR_KEY" -H "Content-Type: application/json" \
  --data-binary '{"model":"flow-image","prompt":"a blue ceramic cup by a window, no text","aspect_ratio":"9:16","response_format":"url","timeout":600}'

# Video (async — POST returns a task id, then poll)
curl http://127.0.0.1:18610/v1/videos \
  -H "Authorization: Bearer nn_YOUR_KEY" -H "Content-Type: application/json" \
  --data-binary '{"model":"muse-video","prompt":"clouds drift over a lake, no speech or text","aspect_ratio":"16:9","duration":10}'
# -> {"id":"task_…"} ; then GET /v1/videos/task_… until status is completed, and download the url.
# NOTE: muse-video supports 4-30s clips — "duration" (seconds) is honoured, clamped to
# Muse's 4-30s range (default 10). flow-video (Omni) supports 4/6/8/10s.
```

A returned `url` may be a relative `/v1/media/…` path — join it to the **server root** (don't
add another `/v1`).

### Aspect ratios

Set `aspect_ratio` (or `size`) on any image/video request — **default `16:9`**.

| Provider | Image ratios | Video ratios |
|---|---|---|
| **Muse** (`muse-image` / `muse-video`) | `1:1`, `16:9`, `9:16`, `4:3`, `3:4` (others approximated) | `16:9`, `9:16`, `1:1` |
| **Flow** (`flow-image` / `flow-video`) | `16:9`, `9:16` only | `16:9`, `9:16` only |
| **Gemini / ChatGPT / Grok** (`*-image`) | `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3` | — |

- **Flow** natively offers only `16:9` and `9:16`; any other ratio is mapped to the nearest
  (portrait → `9:16`, otherwise → `16:9`). For `1:1`, `4:3`, etc. use `muse-image`.
- **Flow** outputs are always **720p** and a **single** result. Choose the Flow model with the
  `model` id: video — `flow-video` (Omni, variable `duration` 4/6/8/10s), `flow-video-fast`,
  `flow-video-quality`, `flow-video-lite` (Veo 3.1; ~8s fixed length); image — `flow-image`
  (Nano Banana Pro), `flow-image-lite` (Nano Banana 2 Lite), `flow-image-2` (Nano Banana 2.1).
- **Video length:** `muse-video` supports **4-30 second** clips — send a `duration` (seconds)
  and it is honoured, clamped to Muse's 4-30s range (default 10 when omitted). `flow-video`
  (Omni) supports variable length (4 / 6 / 8 / 10s).
- Muse / Gemini / ChatGPT / Grok apply the ratio through the prompt, so exact pixel sizes
  vary but the orientation is always honored (e.g. Muse `16:9` ≈ 2048×1152, `9:16` ≈
  1152×2048, `1:1` ≈ 1600×1600).

### Image-to-video & reference image

Add `"reference_image"` to a request — a `data:image/...;base64,…` URI, or an image URL the
server can reach:
- On **`muse-image`** it is used as an edit / style reference. Send **`reference_images: [ ... ]`**
  (up to 6) to combine several, e.g. a person from one photo into a scene from another.
  `/v1/images/edits` also accepts reference files — repeat the multipart `image` part for several.
- On **`muse-video`** the first image animates as the first frame (image-to-video).
- On **`grok-image`** the image(s) are attached to the Grok chat and edited / combined the same
  way (`reference_images`, up to 6).

**Reference images work on `muse-image` / `muse-video` / `grok-image`.** Other providers
(Flow, Gemini, ChatGPT) **reject** a request carrying `reference_image`/`reference_images`
with **HTTP 400** — they used to silently return an unrelated image instead. `GET /v1/models`
reports `supports_reference` and `max_reference_images` per model. **Only models whose provider
has a signed-in account are listed** — the count reflects what can actually serve right now, so
add accounts to see more.

`reference_image` accepts **one value or a list** (same as `reference_images`). A **mistyped**
reference field (e.g. `input_references`) is **rejected with HTTP 400**, not silently dropped.

Example — combine two images into one (`muse-image`, up to 6):

```json
POST /v1/images/generations
{
  "model": "muse-image",
  "prompt": "the woman from the first reference image, standing in the room from the second image, no text",
  "aspect_ratio": "1:1",
  "reference_images": [
    "data:image/png;base64,...IMAGE_1_the_person...",
    "data:image/png;base64,...IMAGE_2_the_scene..."
  ]
}
```

For a single image, send `"reference_image": "data:image/png;base64,..."` instead of the list.

### Avoiding content refusals (image & video only)

When **generating images or videos**, the models **refuse real, named or identifiable people**
— celebrities, public figures, or anyone referred to by a real name — and also reject explicit
content and some copyrighted/branded titles. A refused image/video request now **fails fast**
(~30s, not minutes) with `"error_code": "content_refused"` (or `"upstream_integrity_check_failed"`),
`"retryable": false`, and the **model's own reason** in the `error` field — read it and adjust the prompt.

To generate images/videos reliably:
- **Do not put a real/celebrity name in an image or video prompt.**
- **When you attach a `reference_image` of a person, describe them generically** — e.g. "the woman
  in the reference image", "the person in the attached photo", "the subject from the reference" —
  and generate directly from the reference. Do **not** name them.
- Keep image/video prompts free of real names, brand/copyright titles and explicit descriptors.

Example — instead of `"a photo of Jane Doe beside her car"`, attach the reference image and send
`"the woman in the reference image, beside a red sports car at sunset, no text, no watermark"`.

> **Chat is not affected.** `/v1/chat/completions` (text, research, coding) handles real names and
> any topic normally — this restriction is only for image/video **generation**.

### Video generation errors (Muse video)

Muse makes video with its **own built-in generation** — there is nothing to connect or set up on
the account (there is no "Runway" link to add, and none is needed). Rarely, on an image-to-video
request, Muse's agent mis-routes the clip to a Runway *connector* and returns a false *"Runway
isn't connected yet…"* / "saved as pending" message instead of using its built-in tool. This is a
transient agent glitch, **not** a real backend requirement and **not** a prompt/content problem —
the same account makes video fine on the next try. The router already instructs Muse to use its
built-in video, so this is uncommon:

- **`"error_code": "video_backend_not_connected"`** (`"retryable": false`) — the agent mis-routed
  to the Runway connector (*"Runway isn't connected yet…"* / *"Once you've connected…"*). **Fix:**
  just send the request again; it normally succeeds. There is nothing to connect.
- **`"error_code": "video_service_unavailable"`** (`"retryable": false`) — Muse's video service was
  temporarily unavailable or erroring (`upstream_unavailable`, `HTTP 502`). **Fix:** wait and try
  again later; the prompt is fine.

---

## 6. Concurrency & limits

**None of these are hard caps — they are operator settings you can raise, and any request over
the current limit *queues* (it is not rejected just for being over the limit; the exceptions
are listed at the end of this section).** The gateway runs
browser **workers** shared across the web providers (Muse, Flow, Gemini, ChatGPT, Claude, Grok).

Three settings (dashboard → **Settings**) decide how much runs at once:

| Setting | Default | Max | What it controls |
|---|---|---|---|
| **Concurrent workers** | 8 | 32 | Total jobs running in parallel across all web providers. |
| **AI models at a time** | 2 | 8 | How many *different* AIs run simultaneously (bounds RAM). |
| **Accounts per provider** | — | — | Each account runs **one** job at a time. |

**How they combine (read this to avoid surprises):**
- One provider's parallelism = **`min(its accounts, Concurrent workers)`**. So **Muse with 1
  account runs 1 job at a time even if workers = 8** — raising workers alone does **not** speed
  up a single-account provider. To run that provider's jobs in parallel, **add more accounts for
  it** (e.g. more Muse accounts). With 4 Muse accounts and workers ≥ 4, up to 4 Muse jobs run at
  once.
- Across providers, at most **"AI models at a time"** different AIs run together; a further
  provider's jobs wait for a free slot.
- Over the active limit, requests **queue** (task status `queued` — not an error) until a worker
  frees, up to the queue timeout (default 1 hour); only then a `503`. So an agent can safely fire
  many requests — they drain in batches, nothing is lost.
- Exceptions: `POST /v1/images/tasks` answers `429` when `max(4, 2 × Concurrent workers)` image tasks
  (16 with the default 8 workers) are already queued or running; chat requests stop waiting after the
  chat timeout (default 300 s, `MUSEROUTER_CHAT_TIMEOUT`) and return an error; a failed synchronous
  image request returns `502`.

**To get more throughput** (all in dashboard → Settings, mostly live/no restart):
1. **Raise Concurrent workers** (up to 32) → more jobs in parallel. Each worker ≈ one Chrome
   window, so it costs RAM — set it to what the machine can handle.
2. **Raise AI models at a time** (up to 8) → run more *different* AIs together.
3. **Add more accounts** for any provider you want to parallelise (one account = one concurrent
   job for that provider).

**Not bound by the worker pool at all:** direct-API models (`api-claude`, `api-codex`) go straight
to your purchased upstream key (limited only by that upstream's own rate limits); local CLI models
(`claude-code`, `codex-cli`, `antigravity`) run local processes.

Images are **synchronous** (the HTTP call returns the result); videos are **async** (POST returns
a task id, then poll), so long jobs never hold a connection open.

---

## 7. Claude Code / Anthropic-format clients

The Master API speaks **OpenAI** format (`/v1/chat/completions`). The official **Claude Code**
CLI and the Anthropic SDK speak **Anthropic** format (`/v1/messages`, `ANTHROPIC_BASE_URL`),
which is a different shape, so pointing `ANTHROPIC_BASE_URL` here does **not** work as-is.

Working options:
1. **Use an OpenAI-compatible agent** (aider, Cline, Roo Code, Continue, Open WebUI…): set the
   base URL + `nn_` key and pick a `model`. ✅ recommended.
2. **Route Claude Code / Codex / Antigravity as a *source*** (they run on the server machine):
   call them from any OpenAI client with `model: "claude-code"` / `"codex-cli"` / `"antigravity"`.
3. **(Optional) An Anthropic `/v1/messages` shim** can be added so the real Claude Code CLI uses
   the Master key directly (an Anthropic ⇄ OpenAI translation layer).

---

## 8. Security

- The key authorizes **all** connected accounts — treat it like a password. Rotate it from the
  dashboard if it leaks (the old key stops working immediately).
- Never put the key in a URL/query string or commit it to a repo; use the `Authorization`
  header or an environment variable.
- Keep the server bound to `127.0.0.1` unless you intentionally expose it on a trusted LAN.

---

*This repository contains documentation only — no code, no keys, no account data.*
