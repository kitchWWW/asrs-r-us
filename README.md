# ASRs-R-US

A macOS menu-bar app for voice dictation with live LLM cleanup.

1. Press **F7** anywhere. A small window appears with two boxes: your raw speech
on top, a cleaned-up version below. 

2. Edit the bottom box by hand (if you want) or hit **->** to have AI rewrite it 

3. then hit **Use** and the text is pasted wherever your cursor was.

![The dictation panel](docs/screenshots/panel.png)

Speech-to-text gives you a wall of unpunctuated words with recognition errors
in it. This app puts a language model between the recogniser and your cursor,
so what lands is what you meant — punctuated, correctly capitalised, filler
removed — without turning into a summary of what you said. The prompt is built
around one hard rule: **keep everything the speaker actually said.**

## Quick start

**You need:** macOS 26+ on Apple Silicon, Xcode 26+, and
[Homebrew](https://brew.sh).

```sh
# 1. Tools
brew install xcodegen uv llama.cpp

# 2. Source
git clone https://github.com/kitchWWW/asrs-r-us.git
cd asrs-r-us

# 3. Speech recogniser: Python env + ~460 MB model, once
make asr-setup

# 4. Build and launch, signed with your own Apple team (see below)
make run TEAM=<your team ID>
```

**Finding your team ID.** Any Apple ID works, free ones included. Add it in
Xcode → Settings → Accounts, select it, and click **Manage Certificates → + →
Apple Development**. Then run this command and use the `OU=` value it prints:

```sh
security find-certificate -c "Apple Development" -p | openssl x509 -noout -subject
```

**First launch.** A microphone icon appears in the menu bar. Then:

1. Grant **Accessibility** when prompted (System Settings → Privacy & Security
   → Accessibility). This is required to catch F7 and to paste into other apps.
   If you rebuild with a different signing identity, toggle the app off and back
   on in that list.
2. Press **F7**, then grant **Microphone** and **Speech Recognition**.
3. Speak, then press **F7** again to stop. Press **⌘↩** to paste the bottom box
   at your cursor, or **esc** to cancel.

The default rewrite engine is a local model (Qwen2.5-7B through llama.cpp). It
needs no account, and the first dictation waits while it downloads (~4.7 GB).
To use Claude instead, see [Connect Claude](#connect-claude).

Other `make` targets: `build`, `stop`, `path` (prints the built `.app`),
`project` (regenerates the Xcode project). To keep the app around, copy it into
place with `cp -R "$(make path TEAM=<id>)" /Applications/`.

> The `.xcodeproj` is generated from `project.yml` by XcodeGen and is
> gitignored. Edit `project.yml`, then `make project && open ASRs-R-US.xcodeproj`
> to work in Xcode.

## Connect Claude

Open the menu-bar icon → **Settings → General → Rewrite engine**. You can
switch engines at any time, including mid-dictation from the pill at the bottom
of the panel.

| Engine | Best for | What it needs |
|---|---|---|
| Local model (llama.cpp) *(default)* | Free, private, offline | `brew install llama.cpp` |
| **Claude on Amazon Bedrock** | Best quality, billed to AWS | An AWS account (below) |
| **Anthropic API** | Best quality, simplest setup | An Anthropic API key (below) |
| Apple Intelligence | Zero setup | Apple Intelligence enabled on supported hardware |

### Option A: Anthropic API (simplest)

1. Create a key at [console.anthropic.com](https://console.anthropic.com/settings/keys)
   and add credits to the account.
2. Settings → General → Engine: **Anthropic API**.
3. Paste the key into **API key**. The app makes a test call immediately. A
   green check means it works, and a red row shows the API's actual error.
4. Pick a model. **Haiku 4.5** is the fastest, and **Sonnet 5** is the most
   accurate.

The key is stored in your login keychain. If the field is empty, the app falls
back to `$ANTHROPIC_API_KEY`.

### Option B: Claude on Amazon Bedrock

**1. Enable the models.** In the [Bedrock console](https://console.aws.amazon.com/bedrock/)
for **us-east-1**, open **Model access**. Submit Anthropic's one-time use-case
form if prompted, and make sure **Claude Sonnet 5** and **Claude Haiku 4.5** are
available.

**2. Create credentials.** There are two ways to authenticate, and the first is
recommended.

**Scoped access key (recommended).** This is a dedicated IAM user that can only
call Bedrock. Its key never expires, so there is nothing to log in to each day.
Run this as an AWS admin:

```sh
aws iam create-user --user-name asrs-r-us-bedrock
aws iam put-user-policy --user-name asrs-r-us-bedrock --policy-name bedrock-invoke \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
  "Action":["bedrock:InvokeModel","bedrock:InvokeModelWithResponseStream"],"Resource":"*"}]}'
aws iam create-access-key --user-name asrs-r-us-bedrock
```

Then in Settings → General:

- Engine: **Claude on Amazon Bedrock**
- Authentication: **Access key**
- Paste the `AccessKeyId` and `SecretAccessKey` from the last command. Both are
  stored in your keychain, never in preferences.

**AWS CLI profile.** This reuses whatever the AWS CLI is already logged in as:
static keys, SSO, or an assumed role. Install the CLI with
`brew install awscli` and log in, for example with
`aws configure sso --profile bedrock`. Then in Settings:

- Authentication: **AWS CLI profile**
- AWS profile: the profile name (the default is `personal`, so change it)

The app runs `aws configure export-credentials --profile <name>` to obtain
credentials. SSO sessions expire, and when that happens the app tells you which
`aws login` command to run.

**3. Pick a model and region.** The defaults are **Claude Sonnet 5** in
`us-east-1`. **Haiku 4.5** is faster but less accurate. Any Bedrock
inference-profile ID can go in **Model ID**, and the `us.` prefix is required.

**Cost.** The prompt's ~5,600-token preamble is cached for an hour, so repeated
rewrites cost little. A rewrite fires at most once every 1.5 s while you speak
(Settings → Rewrite timing). Switch the panel's **Rewrite** menu from Auto to Off to
rewrite only on demand.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `make run` fails with a signing or team error | Pass `TEAM=<your team ID>`. See [Quick start](#quick-start). |
| F7 does nothing | Grant Accessibility, or toggle the app off and back on there after a rebuild. On some keyboards, F7 sends a media key. Rebind the hotkey in Settings → General. |
| "The recogniser exited unexpectedly" | Run `make asr-setup` again. Check that nothing else listens on port 47613: `lsof -nP -iTCP:47613 -sTCP:LISTEN`. |
| "has not been granted access to …" (Bedrock) | Enable the model in the Bedrock console's **Model access** page for your region. |
| "AWS session … has expired" | Run the `aws login` command it shows, or switch to a scoped access key. |
| "The AWS CLI was not found" | Install it with `brew install awscli`, or use an access key, which doesn't need the CLI. |

## How it hears you

Two recognisers run on every dictation, and there is no setting — the pair was
chosen by measurement.

**NVIDIA cache-aware streaming FastConformer** is the transcript the rewrite
works from. It has no punctuation head, so it physically cannot convert a
spoken "colon" into a `:` or invent a comma at a pause; it writes down words
and nothing else. It runs in
a sidecar process (`Sidecar/asr_server.py`) because the app is signed with the
hardened runtime, and linking ONNX Runtime in-process would mean signing
third-party dylibs or disabling library validation.

**Apple's SpeechTranscriber** runs alongside it, and its reading is what the
panel's top box shows. It reaches the rewrite model only as a second reading of
the same audio, used to settle words the transcript gets wrong; **Use
transcript** and the session log still take FastConformer's text. The two
mishear different things — one writes "comma", the other "karma" or "carmin" —
and that disagreement is the signal.

Measured over 28 recordings from the session log:

| | invented marks / 100 words | mean word delay | spoken marks kept |
|---|---:|---:|---:|
| FastConformer | **0.00** | 0.86 s | 94 |
| Apple SpeechTranscriber | 13.75 | 0.69 s | 60 |

"Spoken marks kept" above Apple's 60 means the transducer preserved *more* of
the punctuation words that were actually said — Apple silently converts about a
third of them, which is the whole reason for the change. The harness is in
`Evals/verbatim/`.

## Keys

| Key | Action |
|---|---|
| `F7` | Open the window and start recording; press again to stop |
| `⌘↩` | Use — paste the bottom box at the cursor |
| `esc` | Close and go back to what you were doing |

The hotkey can be rebound in Settings → General.

## Settings

![General settings](docs/screenshots/settings-general.png)

**General** — engine and model, debounce, insertion method, hotkey, session
log, and permission status.

| Setting | Default | Notes |
|---|---|---|
| Engine | Local model (llama.cpp) | Switchable mid-session from the panel. |
| Model repo | `bartowski/Qwen2.5-7B-Instruct-GGUF:Q4_K_M` | Any GGUF repo `llama-server -hf` accepts. |
| Debounce | per engine — 200 ms local, 600 ms Bedrock | Quiet time before a rewrite fires. Kept per engine, since a local request is free and a hosted one is billed. |
| Minimum gap between rewrites | 0 local, 1.5 s hosted | The real ceiling on spend. The recogniser emits only every second or two, so almost every update outlives any debounce worth having; only a floor on the gap between billed requests bounds it. It delays rather than drops — the newest text still gets rewritten. |
| Insertion method | Paste | `Paste` (fast, universal) or `Type` (synthesises keystrokes, never touches the clipboard). |
| Restore clipboard | on | Puts your previous clipboard back ~0.7 s after pasting. |
| Session log | on | Appends every session to a local JSONL file. Nothing is uploaded. |
| Keep a local audio transcript | on | Saves each dictation's audio under `~/Library/Application Support/ASRs-R-US/audio/`, capped at 5 GB. Nothing is uploaded. Turn it off if you don't want recordings kept. |

### Profiles

![Profiles](docs/screenshots/settings-profiles.png)

Named personas, each carrying a **complete** system prompt — not a fragment
layered onto something hidden, so what you see is exactly what the model is
told. Ships with Default and Personal, and the active one is switchable from
the panel and the menu bar.

Shared rules live at the top of each prompt and are upgraded in place when the
app updates, while the style section below stays yours. Those shared rules
handle punctuation and formatting commands ("new paragraph", "open quote"),
email layout — a greeting and sign-off get the line breaks that make them a
message rather than a wall of text — and terminal commands, where "cd documents
slash cs slash claude" needs to come out as `cd Documents/cs/claude` rather than
sentence-cased prose.

### Dictionary

Free-form vocabulary, one entry per line, appended to the active prompt as a
reference list. Good for names, jargon, and homophones the recogniser keeps
getting wrong (`piece (music, not "peace")`). A built-in technical vocabulary
can be toggled on alongside it.

### Statistics

![Statistics](docs/screenshots/settings-statistics.png)

How the app actually gets used: words and time spoken, transcript length,
activity and streaks, which apps you dictate into, a weekday-by-hour heatmap,
and the corrections that keep recurring.

Two of these earn their place beyond curiosity. **How the rewrites land** shows
how often you took the raw transcript over the rewrite, split by *why*: a
fallback with an empty output box means you gave up waiting, while one with a
rewrite on screen means you read it and turned it down. Lumped together the
number is unreadable — the first says the engine is too slow, the second says
the prompt is wrong, and they call for opposite fixes. And **speed by engine** reports median and p95 for
both first token and full completion, so choosing between engines is a
measurement rather than a feeling.

Stored as counters (no transcript text) in
`~/Library/Application Support/ASRs-R-US/stats.json`, deliberately not in
UserDefaults, so the history survives the app being deleted and reinstalled.
Recording is independent of the session-log setting: that setting protects the
transcript corpus, which is genuinely sensitive, while a count of how many
times you spoke is not.

## How it works

```
F7 ──► CGEventTap (swallows the key so Music never sees it)
        │
        ▼
   capture frontmost app  ──────────────────────────┐  (paste target)
        │                                           │
        ▼                                           │
   SpeechAnalyzer + SpeechTranscriber               │
   (on-device, streaming, macOS 26)                 │
        │                                           │
        │ every transcript update                   │
        ▼                                           │
   normalize ──► debounce ──► rewrite engine ──────►│──► bottom box
   (spoken punctuation)         (streaming)         │
        ▲                                           │
        │ "the user changed X to Y"                 │
   EditTracker ◄── your manual edits                │
                                                    │
   "Use" ──► clipboard ──► activate target ──► ⌘V ──┘ ──► restore clipboard
```

## Why a local model, and which one

Rewrites fire on *every* ASR update while you are still speaking, so
**short-transcript latency dominates** — raw tokens/sec is the wrong metric.
Measured on an M5 Pro / 48 GB, median of 3 runs after a warm-up, on the real
prompt and real dictation samples:

| Engine | short | medium | long | Notes |
|---|---:|---:|---:|---|
| **Qwen2.5-1.5B Q4_K_M, llama.cpp** | **67 ms** | **331 ms** | 678 ms | Fastest, and faithful. |
| Qwen2.5-1.5B 4-bit, MLX | 152 ms | 436 ms | **580 ms** | Apple-native and embeddable in-process, but 2.3× slower on the case that matters. |
| Qwen2.5-3B Q4_K_M, llama.cpp | 136 ms | 569 ms | 1151 ms | 2× slower *and* kept the filler "you know" that the prompt says to remove. |
| Llama-3.2-3B Q4_K_M, llama.cpp | 82 ms | 584 ms | 1137 ms | Dropped the speaker's hedging ("I was thinking maybe we could" → "We could"). |
| Qwen3-1.7B Q4_K_M, llama.cpp | 1806 ms | 1806 ms | 2274 ms | A reasoning model: burned 288 thinking tokens for a 13-token answer. |
| LitGPT (Qwen2.5-1.5B, PyTorch/MPS) | ~4 s | — | — | See below. |

Two results worth keeping in mind. **Bigger was not automatically better**: both
3B models were slower *and* less faithful than the 1.5B. And a *reasoning* model
is actively harmful here — thinking tokens are pure latency for a task with
nothing to reason about.

The local default has since moved to **Qwen2.5-7B**, which lands around 540 ms —
slower than the 1.5B, but the debounce absorbs it, and it holds content the
smaller model silently drops while producing noticeably better structure and
capitalisation. If you want the fastest possible local loop, set the model repo
back to `bartowski/Qwen2.5-1.5B-Instruct-GGUF:Q4_K_M`.

**LitGPT** was evaluated and rejected. It is a training and fine-tuning
framework, not an inference server: PyTorch/MPS rather than Metal-optimised
kernels, ~4 s for a single short rewrite, 5.8 GB on disk for the same 1.5B
model that llama.cpp serves from 0.9 GB, and its current release does not
install cleanly against today's `huggingface_hub` (needed a `<1.0` pin). It is
the right tool for adapting a model, and the wrong one for a latency-critical
inference loop.

## Design notes

**Clipboard managers.** The pasted item is flagged with the
[nspasteboard.org](http://nspasteboard.org) marker types
(`org.nspasteboard.TransientType`, `AutoGeneratedType`, and the legacy
`de.petermaurer.TransientPasteboardType`), so managers that follow the
convention keep it out of your history — and the *restore* is flagged too, so
putting your clipboard back doesn't create a duplicate entry either. Verified
empirically against Jumpcut 0.84: a transient probe left zero entries in
`JCEngine.save` while a plain control probe left one. Maccy, Flycut, Clipy,
Copied, and Pastebot follow the same convention. For a manager that ignores it,
switch Insertion Method to `Type`, which bypasses the clipboard entirely.

The restore is also guarded on `changeCount`: if anything else wrote to the
clipboard during the paste, that write is newer than ours and we leave it alone
rather than stomping it.

**Managing the model server.** The app spawns and supervises `llama-server`
itself, so there is no terminal step. If a healthy server is already listening
on the port it is adopted rather than duplicated, and a server the app did not
start is left running on quit. The client speaks plain OpenAI
`/v1/chat/completions`, so pointing the app at Ollama, LM Studio, or
`mlx_lm.server` instead works without code changes.

**Why paste instead of the Accessibility API.** Setting a focused element's
value via `AXUIElement` fails silently or mangles text in Electron apps,
browser rich-text editors, and terminals. Clipboard + synthetic ⌘V works
everywhere, at the cost of briefly borrowing the clipboard.

**Why the app is not sandboxed.** A global `CGEventTap`, the Accessibility API,
and posting synthetic keystrokes into other processes are all incompatible with
the App Sandbox. This is inherent to what the app does, not an oversight — it
does mean the app can't ship on the Mac App Store as-is. Direct distribution
would need Developer ID signing + notarization (`ENABLE_HARDENED_RUNTIME` is
already on).

**Edit tracking.** `EditTracker` diffs your typed text against the model's last
output using a common-prefix/suffix trim widened to word boundaries, so the
prompt says `changed "teh" to "the"` rather than `changed "e" to "he"`.
Consecutive edits to the same span collapse into one entry, and the list is
capped at 12 so the prompt can't grow without bound.

Corrections are carried to the model **through the prompt only**. An earlier
version also replayed them over the output with a regex substitution, as
insurance against a small local model reintroducing the wording you had just
fixed. That replay was global, so a one-off fix of "the" to "a" went on to
rewrite every later "the" in the text — it corrupted rewrites that were already
correct, and a capable model doesn't need it.

**The invisible main menu.** Editing shortcuts (⌘V/⌘C/⌘A/⌘Z) work inside the
app's text fields because it installs a hidden main menu. An `.accessory` app
has no menu bar, and AppKit routes those key equivalents *through* the main
menu — without one they silently do nothing in every text field in the app.

**Not clobbering your typing.** While a rewrite streams in, the output box is
only updated if you haven't typed in the last 1.5 s. Once recording stops, no
further rewrites fire at all, so the bottom box is yours.

**The session log.** Every session is appended to
`~/Library/Application Support/ASRs-R-US/sessions.jsonl` — transcript,
normalised transcript, rewrite, your edits, engine, and outcome. It exists so
the way you actually speak can be studied instead of guessed at. It never
leaves the machine, it is plain text containing everything you dictated, and it
is one toggle to turn off and one button to delete.

## Debugging

```sh
open --env VOICEEDIT_AUTOSHOW=1 "$(make path)"   # open the panel at launch
open --env VOICEEDIT_SETTINGS=1 "$(make path)"   # open Settings at launch
```

Crashes land in `~/Library/Logs/DiagnosticReports/ASRs-R-US-*.ips`. Logs:

```sh
log stream --predicate 'subsystem == "com.brianellis.ASRs-R-US"' --level debug
```

The hotkey tap logs every key it sees at debug level, which is the fastest way
to find out what F7 actually emits on a given keyboard.

## Layout

```
project.yml                  XcodeGen spec — the source of truth for the project
Sidecar/asr_server.py        the streaming recogniser, behind a websocket
Sources/
  App/         main.swift, AppDelegate (status item), SessionController
  Hotkey/      HotKeyMonitor — the F7 CGEventTap, HotKeyBinding
  Dictation/   DictationEngine (capture, device binding), AudioFeeder,
               AudioDevices, RecognizerBackend + the three that implement it:
               AppleRecognizerBackend, SocketRecognizerBackend, and
               FanOutRecognizerBackend which runs both over one microphone.
               RecognizerServerManager supervises the sidecar.
  LLM/         RewriteService (debounce + prompt), one client per engine:
               BedrockClient + SigV4 + AWSCredentials, LocalLLMClient +
               LlamaServerManager, AppleIntelligenceBackend, AnthropicClient
  Editing/     EditTracker (manual corrections)
  Insertion/   TextInserter — clipboard + ⌘V into the target app
  UI/          DictationPanel (NSPanel), DictationView, SettingsView,
               StatisticsSettingsView, RewrittenEditor, WaveformView
  Support/     AppSettings, Profile, StatsStore, SessionLog, DictationHistory,
               TechVocabulary, Keychain
```

## License

[MIT](LICENSE)
