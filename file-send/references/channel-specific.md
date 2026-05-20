# Channel-Specific File Sending Reference

Load this file when you need per-channel file-sending details for a platform not already covered by your current context.

## Contents

- [WhatsApp](#whatsapp)
- [Telegram](#telegram)
- [Discord](#discord)
- [Signal](#signal)
- [BlueBubbles / iMessage](#bluebubbles--imessage)
- [Slack](#slack)
- [Matrix](#matrix)
- [Mattermost](#mattermost)
- [IRC](#irc)
- [LINE](#line)
- [Microsoft Teams](#microsoft-teams)
- [Other channels](#other-channels)

---

## WhatsApp

**Supported types:** image, video, audio (PTT voice-note), document, sticker, GIF

**Key behaviors:**
- Audio is sent as PTT (push-to-talk voice note) by default — `asVoice: true` is automatic
- Native Ogg/Opus → sent as `audio/ogg; codecs=opus`
- Non-Ogg audio (MP3, WebM from TTS providers) → auto-transcoded to 48 kHz mono Ogg/Opus via ffmpeg
- GIF animation: use `gifPlayback: true` on video sends
- Captions apply to the first media item only (PTT voice notes send audio first, text separately)
- Reply payloads preserve `audioAsVoice` route

**Limits:**
- Default: 50 MB (`channels.whatsapp.mediaMaxMb`)
- Per-account overrides via `channels.whatsapp.accounts.<id>.mediaMaxMb`
- Images auto-optimized (resize/quality sweep) to fit limits
- On failure: first-item fallback sends text warning

**Media source:** HTTP(S), `file://`, or local paths

**Reply quoting:** controlled by `channels.whatsapp.replyToMode`:
- `"off"` (default) — never quote
- `"first"` — quote first outbound message
- `"all"` — quote every outbound message
- `"batched"` — quote queued batched replies only

**Outbound note:** requires active WhatsApp listener for the target account. Group sends attach native mention metadata for `@+<digits>` and `@<digits>` tokens.

**Stickers:** supported. Use `buffer` or `media` with sticker-type content.

---

## Telegram

**Key distinctions:**
- **Voice note vs audio file:** by default audio is sent as file; add `[[audio_as_voice]]` in agent reply or pass `asVoice: true` to force voice-note mode
- **Video note vs video file:** use `asVideoNote: true` for circular video notes (no captions — text sent separately)
- **`forceDocument` / `asDocument`:** bypasses Telegram's image compression (use for original quality)
- **Stickers:** static WEBP supported; animated WEBM stickers skipped inbound
- **Caption from markdown:** reply text containing `![alt](url)` is auto-converted into media reply when possible

**Streaming interaction:**
- Media payloads cancel pending preview edits and fall back to normal delivery
- Complex replies (media payloads) bypass preview streaming

**Actions approach:**
```
message action=send channel=telegram to=<chat-id> media=photo.jpg forceDocument=true
```
Additional channel actions:
- `sticker` — send a sticker (by file_id or emoji)
- `sticker-search` — search sticker sets

**Limits:**
- Native quote excerpt capped at 1024 UTF-16 code units
- Thread/topic support via `message_thread_id`

**Chat actions (for `action=send` via `channel=telegram`):**
```
sendMessage: action=send (standard send)
react: action=react
deleteMessage: action=delete
editMessage: action=edit
sticker: action=sticker
```

---

## Discord

**Supported types:** image, video, audio, file attachment, embed, media-gallery, stickers

**File blocks:** Use structured component blocks for advanced layouts:
- `file` block: point to `attachment://<filename>` reference, provide actual file via `media`/`path`/`filePath`
- `media-gallery`: for multiple images in a gallery layout

**Example structured send:**
```
message action=send channel=discord target=channel:<id>
  components:
    - type: file
      attachment: attachment://chart.png
```

**File attachment via inline parameters:**
```
message action=send channel=discord target=channel:<id> media=chart.png filename=chart.png
```

**Forum / media channels:**
- Send to forum parent (`channel:<forumId>`) to auto-create a thread
- Thread title uses the first non-empty line of the message
- Forum parents do not accept Discord components — send to the thread instead

**Voice:**
- Voice channel voice messages (waveform attachments) use standard `media` sends
- Realtime voice channels use `voice.tts` and `voice.model` config — separate from message sends

**Reply quoting:** controlled by `channels.discord.replyToMode`:
- `"first"` — always attach native reply reference to first message
- `"batched"` — only attach when replying to queued batched messages
- `"off"` — never attach

**Limits:**
- Standard Discord file size limits apply (25 MB default, varies by server boost level)
- Preview streaming is text-only; media replies fall back to normal delivery

---

## Signal

**Supported types:** image, video, audio, document, voice note

**Key behaviors:**
- Attachments delivered via base64 (fetched from `signal-cli`)
- Voice-note attachments use the `signal-cli` filename as MIME fallback when `contentType` is missing
- Reply targets: sender E.164 or UUID (`uuid:<id>`)

**Limits:**
- Default: 8 MB (`channels.signal.mediaMaxMb`)
- Use per-account `channels.signal.accounts.<id>.mediaMaxMb` to override

**Reactions on attachments:**
```
message action=react channel=signal target=signal:group:<groupId> targetAuthor=uuid:<sender-uuid> messageId=<id> emoji=✅
```

**Read receipts:** `channels.signal.sendReadReceipts` controls read receipt forwarding. Typing indicators sent automatically.

---

## BlueBubbles / iMessage

**Supported types:** image, video, audio, document

**Key behaviors:**
- Full feature support including effects (confetti, balloons, invisible ink, etc.)
- Edit and unsend capabilities (edit currently broken on macOS 26 Tahoe)
- Group management via channel actions

**Effects:** Pass `effectId` or `effect` parameter:
```
message action=send channel=bluebubbles media=photo.jpg effect=balloons
```
Available effects: `balloons`, `confetti`, `fireworks`, `laser`, `echo`, `spotlight`, `invisible-ink`

---

## Slack

**Supported types:** image, video, audio, document, rich text blocks

**Key behaviors:**
- Multi-person DMs (MPIMs) route as group chats — group policy, mention behavior, and group-session rules apply
- Supports `replyTo` for threads
- File attachments via `media` parameter

**Blocks with attachments:**
Slack supports rich message layout blocks alongside file attachments. Use the `components` parameter for structured layouts.

---

## Matrix

**Supported types:** image, video, audio, document

**Key behaviors:**
- Matrix content repository handles file uploads
- Supports reply-to for media
- Encrypted rooms supported (file upload still works)

---

## Mattermost

**Supported types:** image, video, audio, document

**Key behaviors:**
- File attachments via `media` parameter
- Supports channels, groups, DMs
- Thread replies with file attachments

---

## IRC

**Supported types:** text only (no native file attachment support)

**Workaround:** Send a URL to the file instead of the file itself.
```
message action=send channel=irc to=<channel> message="Here's the file: https://example.com/file.pdf"
```

---

## LINE

**Supported types:** image, video, audio, document, sticker

**Key behaviors:**
- LINE Messaging API bot
- Supports rich media messages
- Sticker sends via channel actions

---

## Microsoft Teams

**Supported types:** image, video, audio, document, adaptive cards

**Key behaviors:**
- Bot Framework integration
- Supports both simple file attachment and rich adaptive card layouts
- File sharing via OneDrive/SharePoint links through adaptive cards

---

## Other channels

For **Feishu, Google Chat, Nextcloud Talk, Nostr, QQ Bot, Synology Chat, Tlon, Twitch, WeChat, Yuanbao, Zalo, Zalo Personal, Voice Call**:

- Most support the standard `media` parameter for image/file sending
- Text-only channels (IRC) require URL workarounds
- Channel actions or custom message types (stickers, cards) are available via each channel's plugin
- When in doubt, use the standard `message action=send media=<url> caption=<text>` pattern — OpenClaw's gateway handles channel-specific translation
