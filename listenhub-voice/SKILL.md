---
name: listenhub-voice
metadata:
  openclaw:
    emoji: "🎙️"
    requires:
      bin: ["listenhub"]
    primaryBin: "listenhub"
description: |
  Audio creation, video sound, video translation and audio separation with ListenHub Voice, defaulting to Seed Audio 1.5.
  Supports sound effects, multi-voice dialogue, reference-audio cloning, and a
  duration hint. Triggers on: "生成音频", "语音生成", "端到端音频", "图片转音频",
  "图片生成音频", "多音色对白", "参考音频克隆", "克隆音色", "音效生成", "生成音效", "视频配音", "视频翻译", "音频分轨".
---

## When to Use

- User wants end-to-end audio from text (with sound effects baked in by the model)
- User wants a multi-voice dialogue where each line is assigned to a different voice
- User wants to clone a voice from a reference audio clip
- User wants to turn a reference **image** into audio (image → audio)
- User wants pure sound-effect generation from a text description (select 1.0)
- User wants sound for an existing video, translated video dialogue, or separate audio tracks
- User says "生成音频", "端到端音频", "图片转音频", "多音色对白", "参考音频克隆", "音效"

## When NOT to Use

- User just wants a single registered ListenHub voice to read text aloud (use `/tts`) —
  `/tts` is lower-latency for plain narration with already-registered ListenHub speakers
- User wants a podcast-style discussion with topic exploration (use `/podcast`)
- User wants music or a cover song (use `/music`)
- User wants to generate new video pictures (use `/video-gen`); adding sound or translating an existing video belongs here
- User wants to transcribe audio/video to text (use `/asr`)

`/tts` vs `/listenhub-voice`: `/listenhub-voice` provides **end-to-end** audio generation —
text or image into a finished audio track that can include sound effects, multi-voice
dialogue, and reference-audio voice cloning, with an optional `durationHint` to target
an approximate length. Plain single-voice narration with an already-registered ListenHub
voice can still go through `/tts`.

## Purpose

Generate end-to-end audio with the **ListenHub Voice (Seed Audio 1.5)** model. One async task takes a text
script (and optionally voices, a reference image, audio params, and a duration hint) and
returns audio and, when requested, video/subtitle files or separate audio tracks. Audio creation inputs:

- **Plain text / sound effects** — no `voices`, no `image`. The model synthesizes the text
  and any sound effects described in it.
- **Single voice** — `voices` with 1 item, either a registered ListenHub speaker / Official
  `voice_type` (`type: speaker`) or a reference-audio clone (`type: reference`).
- **Multi-voice dialogue** — `voices` with 2–6 items on 1.5 (up to 3 on 1.0); the script assigns each line with
  `@音频1` / `@音频2` prefixes in `voices` array order. Every item in a multi-voice request
  must be reference-audio-capable (official `voice_type` is single-voice only).
- **Reference-audio cloning** — `voices` item of `type: reference` pointing at a public
  audio URL to clone that voice.
- **Image → audio** — an `image` (url or data). **Mutually exclusive with `voices`.**

New requests use Seed Audio 1.5 by default; users can explicitly select Seed Audio 1.0. Pure sound effects remain available through
Seed Audio 1.0 compatibility; do not add spoken words to a user's sound-effect prompt.
The task's `model` identifies the model actually used. Existing task IDs and output files
remain readable. Pricing remains 0.5 credits/second (30 credits/minute), rounded up per
task with a minimum of 1 credit for audio creation. New 1.5 modes: `reference_video` costs
180 credits/minute, `dubbing` 120, and `separate` 10.5. Separation bills the combined
duration of all output tracks; playback time is separate from billing time.

## Hard Constraints

- Always check CLI auth following `shared/cli-authentication.md`
- Follow `shared/cli-patterns.md` for CLI execution, errors, and interaction patterns
- Always read config following `shared/config-pattern.md` before any interaction
- Follow `shared/output-mode.md` for result presentation — `download` mode saves
  `{slug}.{ext}` (ext = `audioConfig.format`: `mp3` default / `wav` / `pcm` / `ogg_opus`)
  to cwd with dedupe per `shared/config-pattern.md` § Artifact Naming
- Always use the async pattern: submit returns a `taskId`, then **poll** the task endpoint
  until `success` / `failed` — never block waiting on a single call
- `image` and `voices` are **mutually exclusive** — never send both in one request
- Multi-voice (`voices` length > 1): every item must be reference-audio-capable; a Official
  `voice_type` (`type: speaker`) is single-voice only and will be rejected in a multi-voice request
- Never expose provider routing, credentials, internal status names, DAO, MongoDB, or
  callback internals — work only from the public contract below

<HARD-GATE>
Use the AskUserQuestion tool for every multiple-choice step — do NOT print options
as plain text. Ask one question at a time. Wait for the user's answer before
proceeding to the next step. After all parameters are collected, summarize the
choices and ask the user to confirm. Do NOT call the generate endpoint until the
user has explicitly confirmed.
</HARD-GATE>

## Step -1: CLI Command Gate

Prefer the installed `listenhub openapi listenhub-voice` commands. Check their help
before execution; older CLI versions may require the HTTP fallback below.

```bash
if listenhub openapi listenhub-voice --help &>/dev/null; then
  LISTENHUB_VOICE_MODE="cli"
else
  LISTENHUB_VOICE_MODE="http"
fi
```

After collecting and confirming the parameters, CLI mode uses:

```bash
listenhub openapi listenhub-voice generate --text "$TEXT" --json
# Optional: --model listenhub-voice-1.0 to select 1.0; --voice "speaker:<id>" or "reference:<url>" (up to 6 on 1.5, 3 on 1.0),
# --image-url, --speech-rate, --loudness-rate, --pitch-rate, --format,
# --duration-hint, --watermark. Inspect --help for current flags.
# The command waits for completion unless --no-wait is supplied.
listenhub openapi listenhub-voice task "$TASK_ID" --json
listenhub openapi listenhub-voice tasks --json
```

Pass only the selected options. For inline image data or an older CLI, use the HTTP
contract below; do not drop a requested parameter to fit a CLI option. Do not submit
again through HTTP after a CLI submission succeeded or its outcome is unknown.

For `http` mode, an OpenAPI API Key is required. Read it from config or env:

```bash
API_BASE="https://api.marswave.ai/openapi"   # OpenAPI base; see shared/cli-authentication.md
API_KEY="${LISTENHUB_API_KEY:-$(listenhub openapi config show --json 2>/dev/null | jq -r '.apiKey // empty')}"
if [ -z "$API_KEY" ]; then
  echo "需要 OpenAPI API Key（lh_sk_...）。请先用 listenhub openapi config set-key 配置，或设置 LISTENHUB_API_KEY 环境变量。"
fi
```

All requests authenticate with `Authorization: Bearer $API_KEY`.

## Step 0: Config Setup

Follow `shared/config-pattern.md` Step 0 (Zero-Question Boot).

**If file doesn't exist** — silently create with defaults and proceed:
```bash
mkdir -p ".listenhub/listenhub-voice"
echo '{"outputMode":"inline"}' > ".listenhub/listenhub-voice/config.json"
CONFIG_PATH=".listenhub/listenhub-voice/config.json"
CONFIG=$(cat "$CONFIG_PATH")
```

Session defaults (not persisted unless user reconfigures):
- mode: `create` by default; infer video/separation modes from the requested task
- model: `listenhub-voice-1.5` (default); `listenhub-voice-1.0` explicitly selects Seed Audio 1.0
- audioConfig.format: `mp3`

**Do NOT ask any setup questions.** Proceed directly to the Interaction Flow.

**If file exists** — read config silently and proceed:
```bash
CONFIG_PATH=".listenhub/listenhub-voice/config.json"
[ ! -f "$CONFIG_PATH" ] && CONFIG_PATH="$HOME/.listenhub/listenhub-voice/config.json"
CONFIG=$(cat "$CONFIG_PATH")
OUTPUT_MODE=$(echo "$CONFIG" | jq -r '.outputMode // "inline"')
```

### Setup Flow (user-initiated reconfigure only)

Only run when the user explicitly asks to reconfigure. Ask:

1. **outputMode**: Follow `shared/output-mode.md` § Setup Flow Question.

Save immediately:
```bash
NEW_CONFIG=$(echo "$CONFIG" | jq --arg m "$OUTPUT_MODE" '. + {"outputMode": $m}')
echo "$NEW_CONFIG" > "$CONFIG_PATH"
CONFIG=$(cat "$CONFIG_PATH")
```

## Interaction Flow

Use 1.5 unless the user explicitly chooses 1.0. Include the selected model in the confirmation; an unsupported reference format requires a user choice, not an automatic model change.

### Step 1: Choose Creation Mode and Inputs

Infer the mode from the user's request; ask only if it is unclear:

| Mode | Input | Additional settings |
|------|-------|---------------------|
| `create` (default) | text; optional voices or image | Existing flow below; choose 1.0 for pure sound effects |
| `reference_video` | text and `video: {url}` | Optional reference voices; `include: ["video_url"]` returns a dubbed video |
| `dubbing` | `video: {url}`; **omit text and voices** | `dubbing.targetLanguage`, optional custom SRT or glossary, optional dialogue enhancement |
| `separate` | `sourceAudio: {url}`, text describing wanted tracks | No voices/image/video or speech/pitch/loudness transforms |

New modes require 1.5. Video must be MP4/MOV, 4–360 seconds, up to 200 MB,
12–60 fps, aspect ratio 0.4–2.5, and pixel area 407696–2086876. Separation source
must be WAV/MP3, 2–360 seconds, up to 90 MB. Use a file URL the API can read;
check the installed CLI help before assuming local uploads are supported.

For dubbing, source speech is Chinese or English. Target language codes:
`zh`, `en`, `ja`, `ko`, `de`, `fr`, `pt-BR`, `th`, `id`, `vi`, `ms`, `fil`,
`it`, `ru`, `nl`, `pl`, `tr`, `sv`, `es-ES`, `es-MX`, `ar`, `pt-PT`, `fi`,
`da`, `no`, `cs`, `hu`, `el`, `ro`, `hi`.
Use either `customSubtitle: {format: "srt", url}` (UTF-8, each cue ≤15 seconds)
or `glossaries: [{source, target}]` (up to 1000 pairs), never both.
`dialogueEnhancement` accepts `off | low | medium | high`.
Optional `include` values are `video_url`, `subtitles.srt`, `subtitles.jsonl`,
`subtitles_source.srt`, `subtitles_source.jsonl`; subtitles are for dubbing.
Dubbing skips text and voice collection. Separation skips voice/image collection.

### Step 1a: Collect Text (except dubbing)

Ask the user for the script / text to synthesize (required, ≤ 1400 characters, trimmed):

> 输入要合成的文本（≤1400 字）。需要音效就直接在文本里描述；多音色对白用 `@音频1` / `@音频2` 前缀指派每行台词。

Free text. Use as-is — do not modify unless the user asks for help.

### Step 2: Voice / Input Mode

```
Question: "音频用什么音色 / 输入方式？"
Options:
  - "无音色（纯文本 / 音效）" — No voices, no image → Step 3 (audio params)
  - "单个 ListenHub 音色" — voices=[{type:speaker, id:<ListenHub 代号>}] → Step 2a
  - "单个官方 voice_type" — voices=[{type:speaker, id:<voice_type>}] → Step 2a
  - "多音色对白（参考音频）" — voices=2–6 项（1.0最多3项），每项 type:reference → Step 2b
  - "参考音频克隆（单条）" — voices=[{type:reference, url:...}] → Step 2b
  - "图片 → 音频" — image (与 voices 互斥) → Step 2c
```

#### Step 2a: Single registered voice (`type: speaker`)

Collect one speaker `id`:
- **ListenHub voice code** — obtained from `GET /v1/speakers/list` (the registered
  ListenHub speakers). Follow `shared/speaker-selection.md` to let the user pick.
- **official `voice_type`** — e.g. `zh_female_vv_uranus_bigtts`. If the user already knows the
  `voice_type`, use it directly; the server auto-detects ListenHub vs Official codes.

Build: `voices = [{ "type": "speaker", "id": "<id>" }]`. Proceed to Step 3.

> Note: a official `voice_type` is **single-voice only** — it cannot be used in a multi-voice
> (>1 item) request.

#### Step 2b: Reference audio (`type: reference`)

Each reference item needs a **public** audio URL (`http`/`https`):
- 1.5: 2–30s each, ≤15MB each, up to 6 files totaling ≤180s; 1.0 retains its 3-reference limit. Seed Audio 1.5 accepts `wav` / `mp3`; 1.0 also supports `pcm` / Ogg/Opus.
- If 1.5 is selected with an unsupported reference format, explain the restriction and ask the user to choose 1.0 or supply WAV/MP3. Never silently switch models or transcode. This restriction does not apply to the output format.

For **single-clip cloning**: collect one URL → `voices = [{ "type": "reference", "url": "..." }]`.

For **multi-voice dialogue**: collect 2–6 reference URLs on 1.5 (max 3 on 1.0). Every item
must be reference-audio (or a mix of ListenHub speakers + reference audio — but **not** a
official `voice_type`). Then instruct the user to prefix each script line in `text` with
`@音频1` / `@音频2` / `@音频3` matching the `voices` array order (`@音频1` = `voices[0]`).

Build e.g.:
```json
"voices": [
  { "type": "reference", "url": "https://example.com/host.mp3" },
  { "type": "reference", "url": "https://example.com/guest.mp3" }
]
```
Proceed to Step 3.

#### Step 2c: Image → audio (`image`, mutually exclusive with `voices`)

Collect **one** image, either a public URL or Base64 (choose one — not both):
- Max 1 image, ≤ 10MB, format `jpeg` / `png` / `webp`

Build: `image = { "url": "https://..." }` **or** `image = { "data": "<base64>" }`.
Do **not** send `voices` in this mode. Proceed to Step 3.

### Step 3: Optional Audio Params

```
Question: "要调整音频参数吗？（默认：格式 mp3，语速/音量/音调不变）"
Options:
  - "用默认，跳过" — Skip, audioConfig omitted (server uses format mp3)
  - "我要调整" — Ask each below
```

If adjusting, ask one at a time (all optional, omit any the user doesn't set):

- **format**: `mp3`（默认） / `wav` / `pcm` / `ogg_opus`
- **speechRate** (语速): integer in **-50 .. 100**
- **loudnessRate** (音量): integer in **-50 .. 100**
- **pitchRate** (音调): integer in **-12 .. 12**
- **sampleRate**: 8000 / 16000 / 24000 / 32000 / 44100 / 48000 Hz; Ogg/Opus output requires 48000

Do not send speechRate, loudnessRate or pitchRate for dubbing/separation.

Build `audioConfig` with only the fields the user set.

### Step 4: Optional Duration Hint

```
Question: "要指定目标时长吗？（用于积分预估并提示模型生成「约 N 秒」）"
Options:
  - "不指定" — Omit durationHint
  - "指定秒数" — Collect seconds in 1 .. 360 for 1.5, 1 .. 110 for 1.0
```

### Step 5: Cost Note + Confirmation

> **计费**：音频创作30、视频配音180、视频翻译120、音频分轨10.5积分/分钟。按上游计费秒数结算，整单向上取整、最低1积分。
> 分轨按所有输出音轨总时长计费；提交前可按3轨明确估算，不能当作固定价格或承诺轨数。
> 其他模式按目标时长估算 `max(1, ceil(秒数 × 每分钟费率 / 60))`；实际以返回的 `billableDuration` 和 `creditCharged` 为准。
> **限流**：60 秒内最多 5 次生成。

Present a summary and **wait for explicit confirmation** before calling generate:

```
准备生成音频：

  模型: {1.5（默认）| 1.0}
  文本: {text 摘要}
  模式: {create | reference_video | dubbing | separate}
  素材与翻译设置: {用户选择的视频/音频/字幕/术语表/目标语言等}
  voices: {无 | N 项}
  image: {无 | url/data}
  audioConfig: {默认 mp3 | 调整后的字段}
  durationHint: {无 | N 秒}
  预估: {按所选模式费率及明确的估算时长计算，分轨标明按3轨估算} 积分（按实结算）

  确认生成？
```

## Execution & Polling

### Submit (POST /v1/listenhub-voice/generate → 202)

Build the JSON body from collected values, then POST. The response is **202** with
`data.taskId` and `data.status = "pending"`.

```bash
BODY=$(jq -n \
  --arg text "$TEXT" \
  --arg model "${MODEL:-listenhub-voice-1.5}" \
  --arg mode "${MODE:-create}" \
  '{ model: $model, mode: $mode } + (if $mode == "dubbing" then {} else {text: $text} end)')
# This is the create/reference_video/separate text skeleton; dubbing MUST omit text.
# Add mode/video/sourceAudio/dubbing/include according to the selected mode.
# Add voices / image / audioConfig / durationHint / watermark only if set, e.g.:
# BODY=$(echo "$BODY" | jq --argjson v "$VOICES_JSON" '. + {voices: $v}')
# BODY=$(echo "$BODY" | jq --argjson img "$IMAGE_JSON" '. + {image: $img}')
# BODY=$(echo "$BODY" | jq --argjson ac "$AUDIOCONFIG_JSON" '. + {audioConfig: $ac}')
# BODY=$(echo "$BODY" | jq --argjson dh "$DURATION_HINT" '. + {durationHint: $dh}')

RESP=$(curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "$BODY")
TASK_ID=$(echo "$RESP" | jq -r '.data.taskId // empty')
```

If `TASK_ID` is empty, surface the business error (`data` carries a `33xxx` code — see
Error Handling). Otherwise: "任务已提交，ID: {TASK_ID}，正在生成中…"

### Poll (GET /v1/listenhub-voice/tasks/{taskId})

Run with `run_in_background: true`. Poll until `success` / `failed`:

```bash
for i in $(seq 1 120); do
  RESULT=$(curl -sS "$API_BASE/v1/listenhub-voice/tasks/$TASK_ID" \
    -H "Authorization: Bearer $API_KEY" | jq -c '.data')
  STATUS=$(echo "$RESULT" | jq -r '.status')
  case "$STATUS" in
    success) echo "$RESULT"; exit 0 ;;
    failed)  echo "FAILED: $RESULT" >&2; exit 1 ;;
    *) sleep 5 ;;
  esac
done
echo "TIMEOUT" >&2; exit 2
```

Status flow: `pending` → `generating` → `uploading` → `success` | `failed`.
(Only these 5 public statuses exist — do not assume any other internal state.)

### Result Presentation

On `success`, parse the `ListenHubVoiceTask`:

```bash
AUDIO_URL=$(echo "$RESULT" | jq -r '.audioUrl')
AUDIO_DURATION=$(echo "$RESULT" | jq -r '.audioDuration')
CREDIT_CHARGED=$(echo "$RESULT" | jq -r '.creditCharged')
```

Read `OUTPUT_MODE` from config and follow `shared/output-mode.md`. For tasks with
`outputs[]`, present each actual audio/video/subtitle result and use its returned format
for downloads; never collapse tracks by trackType, because types can repeat. `audioUrl`
is a compatibility link to the first audio, not the complete new-mode output set.

**`inline` or `both`** — display:
```
音频已生成！

  URL: {audioUrl}
  播放时长: {audioDuration}s
  计费时长: {billableDuration}s（分轨为所有输出音轨合计）
  模型: {model}
  消耗: {creditCharged} 积分
```

**`download` or `both`** — save to cwd with a topic-based slug per
`shared/config-pattern.md` § Artifact Naming (ext = chosen `format`, default `mp3`):
```bash
SLUG="{topic-slug}"
EXT="${FORMAT:-mp3}"
NAME="${SLUG}.${EXT}"
BASE="${NAME%.*}"; i=2
while [ -e "$NAME" ]; do NAME="${BASE}-${i}.${EXT}"; i=$((i+1)); done
curl -sS -o "$NAME" "$AUDIO_URL"
echo "已保存到当前目录：$NAME"
```

**On `failed`**: show the friendly error. If `retryableOutput` is true, use the same-task
output-recovery endpoint below; never submit another paid generation to recover a download.
Otherwise let the user correct the original parameters before confirming a new task.
Error33026 means the generated files expired: a new generation costs credits and requires
explicit confirmation. Do not silently resubmit after a timeout or unknown outcome.

**On timeout**: tell the user to check later with
`GET /v1/listenhub-voice/tasks/{taskId}`.

## Querying Past Tasks

List recent tasks (paginated, newest first):

```bash
# List (page/pageSize/status/keyword all optional)
curl -sS "$API_BASE/v1/listenhub-voice/tasks?page=1&pageSize=20" \
  -H "Authorization: Bearer $API_KEY" | jq '.data'

# Filter by status + fuzzy keyword on the script text (keyword ≤ 64 chars)
curl -sS "$API_BASE/v1/listenhub-voice/tasks?status=success&keyword=对白" \
  -H "Authorization: Bearer $API_KEY" | jq '.data.items'

# Get one task
curl -sS "$API_BASE/v1/listenhub-voice/tasks/$TASK_ID" \
  -H "Authorization: Bearer $API_KEY" | jq '.data'
```

List response `data`: `{ items: [ListenHubVoiceTask], page, pageSize, total }`.
`status` filter accepts `pending | generating | uploading | success | failed`.

## API Contract

All require `Authorization: Bearer lh_sk_...`.

### POST /v1/listenhub-voice/generate (async, returns 202)

Request body:

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `model` | string | no | `listenhub-voice-1.5` (default); `listenhub-voice-1.0` explicitly selects 1.0 |
| `mode` | string | no | `create` default; `reference_video`, `dubbing`, `separate` require1.5 |
| `text` | string | except dubbing | trimmed, app limit1400 chars; forbidden for dubbing |
| `video` | object | video modes | `{url}`; limits above |
| `sourceAudio` | object | separate | `{url}`; limits above |
| `dubbing` | object | dubbing | targetLanguage plus optional customSubtitle/glossaries/dialogueEnhancement |
| `include` | string[] | no | requested video/subtitle outputs; see mode section |
| `voices` | array (0–6 on1.5;0–3 on1.0) | no | each item `{type}` + (`id` or `url`); see below. **Mutually exclusive with `image`** |
| `image` | object | no | `url` **or** `data` (exactly one); max 1, ≤10MB, jpeg/png/webp. **Mutually exclusive with `voices`** |
| `audioConfig` | object | no | `speechRate` -50..100, `loudnessRate` -50..100, `pitchRate` -12..12 (transforms only for create/reference_video), `sampleRate` as above, `format` mp3\|wav\|pcm\|ogg_opus (default mp3) |
| `durationHint` | number | no | 1..360 on1.5,1..110 on1.0 (estimate seconds) |
| `watermark` | boolean | no | add watermark |

`voices[]` item:
- `{ "type": "speaker", "id": "<code>" }` — `id` required. ListenHub voice code
  (from `GET /v1/speakers/list`) or a official `voice_type`. Server auto-detects.
- `{ "type": "reference", "url": "<http(s) url>" }` — `url` required. Public audio,
  1.5:2–30s,≤15MB, wav/mp3;1.0 retains wav/mp3/pcm/ogg_opus.
- Multi-voice (>1 item): every item must be reference-audio-capable; official `voice_type`
  is single-voice only.

Response **202**: `{ data: { taskId, status: "pending" } }`.
Billing: mode-specific rates above, rounded up per task, minimum1credit. Rate limit:5 /60s.

### GET /v1/listenhub-voice/tasks (list, newest first)

Query: `page` (default 1), `pageSize` (default 20, max 100),
`status` (`pending|generating|uploading|success|failed`), `keyword` (≤64, fuzzy match on script text).
Response `data`: `{ items: [ListenHubVoiceTask], page, pageSize, total }`.

### GET /v1/listenhub-voice/tasks/{taskId} (detail, own task only)

Response `data`: a single `ListenHubVoiceTask`.

### POST /v1/listenhub-voice/tasks/{taskId}/retry

Own task only, no body. Recovers previously generated files on the same task;
returns `{taskId, status}`. Call only when `retryableOutput` is true. It does not
start a new generation. Poll that same task afterwards.

### ListenHubVoiceTask (same contract for list items and detail)

| Field | Notes |
|-------|-------|
| `id` | task id |
| `status` | `pending → generating → uploading → success \| failed` |
| `model` | Actual model: `listenhub-voice-1.5` or `listenhub-voice-1.0` (explicit selection, historical tasks, or sound-effect compatibility) |
| `params` | sanitized input params (no audio/image binary) |
| `audioUrl` | output audio URL — **only on `success`** |
| `audioDuration` | Playback duration in seconds, when known |
| `outputs` | audio/video/subtitle list, only on success; url, format and optional name/trackType/duration |
| `billableDuration` | Billing seconds; separation sums all output tracks |
| `retryableOutput` | Existing generated files can be recovered without another paid generation |
| `creditCharged` | actual credits charged (0 = not charged) |
| `creditRefunded` | refunded credits on failure (reconciliation only) |
| `errorMessage` | failure reason — **only on `failed`** |
| `createdAt` / `updatedAt` | millisecond timestamps |

> Endpoints intentionally **not** covered by this skill: `/v1/listenhub-voice/voices` and
> `/v1/listenhub-voice/estimate-credits`. To obtain a ListenHub voice code for `voices[].id`,
> use `GET /v1/speakers/list`.

## Error Handling

Business errors `33016`/`33017` require concrete readable dialogue, not just a scene description; preserve the intended mode and let the user correct the script. Errors `33018`–`33025` identify invalid references or image limits. Surface the friendly message without provider internals. `33026` means output files have expired and cannot be recovered without a new paid generation.

Business error `33015` means the reference audio format is unsupported by Seed Audio 1.5. Explain that 1.5 accepts WAV/MP3 and offer an explicit switch to 1.0 or a replacement file; do not automatically resubmit.

Standard HTTP/CLI error semantics plus business errors in the `data` payload:

| Code | Meaning | Action |
|------|---------|--------|
| 0 | Success | Parse JSON output |
| 1 | General error | Display stderr / response body to user |
| 2 | Auth error | Check API Key (`lh_sk_...`) via `listenhub openapi config show` or `LISTENHUB_API_KEY` |
| 3 | Timeout | Suggest checking task status later |

A `400` from generate carries a business error in `data` (insufficient credits, rate limit,
validation, etc.) — surface the `33xxx` business error code per `shared/cli-patterns.md`.

## Composability

| Direction | Description |
|-----------|-------------|
| `listenhub` router → `listenhub-voice` | Routed when user mentions end-to-end audio / 音效 / 多音色对白 / 图片转音频 via `/listenhub` |
| `listenhub-cli` router → `listenhub-voice` | Same routing via `/listenhub-cli` |
| `speakers (/v1/speakers/list)` → `listenhub-voice` | Source of ListenHub voice codes for `voices[].id` (`type: speaker`) |
| `listenhub-voice` → (none) | Independent terminal skill, no downstream dependencies |

## Examples

All examples authenticate with `-H "Authorization: Bearer lh_sk_..."` (omitted below for brevity).

### Single-voice narration (registered voice)

> "用这个 ListenHub 音色把这段文本读出来"

```bash
curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "listenhub-voice-1.5",
    "text": "欢迎收听今天的节目。",
    "voices": [{ "type": "speaker", "id": "<listenhub-voice-code>" }]
  }'
```

### Reference-audio cloning

> "用这段参考音频的音色来念"

```bash
curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "listenhub-voice-1.5",
    "text": "这是用参考音频克隆出来的声音。",
    "voices": [{ "type": "reference", "url": "https://example.com/voice.mp3" }]
  }'
```

### Multi-voice dialogue (@音频N)

> "做一段两个人的对白"

```bash
curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "listenhub-voice-1.5",
    "text": "@音频1 你今天怎么样？\n@音频2 还不错，刚录完一集播客。",
    "voices": [
      { "type": "reference", "url": "https://example.com/host.mp3" },
      { "type": "reference", "url": "https://example.com/guest.mp3" }
    ]
  }'
```

### Image → audio

> "根据这张图片生成一段音频"

```bash
curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "listenhub-voice-1.5",
    "text": "为这张图片配一段氛围音频。",
    "image": { "url": "https://example.com/scene.jpg" }
  }'
```

### Pure sound effects

> "生成一段下雨打雷的音效"

```bash
curl -sS -X POST "$API_BASE/v1/listenhub-voice/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "listenhub-voice-1.0",
    "text": "持续的中雨声，远处偶尔有雷声滚过，约 15 秒。",
    "durationHint": 15,
    "audioConfig": { "format": "mp3" }
  }'
```

### Video translation with subtitles

```json
{
  "mode": "dubbing",
  "video": {"url": "https://example.com/source.mp4"},
  "dubbing": {"targetLanguage": "en", "dialogueEnhancement": "medium"},
  "include": ["video_url", "subtitles.srt", "subtitles_source.srt"]
}
```

### Audio separation

```json
{
  "mode": "separate",
  "sourceAudio": {"url": "https://example.com/source.wav"},
  "text": "分离人声、音乐和环境音，分别输出。",
  "audioConfig": {"format": "wav"}
}
```

## API Reference

- CLI authentication: `shared/cli-authentication.md`
- CLI execution patterns: `shared/cli-patterns.md`
- Config pattern: `shared/config-pattern.md`
- Output mode: `shared/output-mode.md`
- Speaker selection (ListenHub voice codes): `shared/speaker-selection.md`
