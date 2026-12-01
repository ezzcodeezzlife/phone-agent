# Phone Agent

[![Phone Agent sets an alarm, adds a contact and sends a text after asking, shown at 4× speed](docs/media/demo.gif)](docs/media/demo.mp4)

An Android app where an AI agent operates the phone: it reads the screen, then taps, swipes and types in any app to finish a task.
AI requests run on the user's **ChatGPT plan** through OpenAI's *Sign in with ChatGPT*, so no API key is needed.

Tested on the emulator (Pixel 9, Android 15) and a Xiaomi phone. The video shows version 0.1.6 on an Android 13 emulator at 4× speed; the run took 63 s, including the wait for the OK before sending.

**Download:** [phone-agent.apk (latest build)](https://github.com/ezzcodeezzlife/phone-agent/releases/latest/download/phone-agent.apk). Android 11 or newer. Every push to `main` builds a new signed APK through GitHub Actions ([all releases](https://github.com/ezzcodeezzlife/phone-agent/releases)).

## Benchmark

<a href="docs/benchmark/README.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/benchmark/chart-dark.svg">
    <img alt="AndroidWorld, 26 tasks with the same model: Phone Agent solved 21 (median 34 s, 33k tokens per task), Open-AutoGLM 18 (45 s, 61k), Mobilerun 18 (76 s, 51k), Mika 17 (58 s, 258k), Midscene 16 (37 s, 134k)" src="docs/benchmark/chart-light.svg">
  </picture>
</a>

[AndroidWorld comparison](docs/benchmark/README.md) with Open-AutoGLM, Mobilerun, Mika and Midscene: same model for all, 26 common tasks, Phone Agent 0.1.6 solved 21 (the next best 18) with the fewest tokens. The sample is small, so read the notes there.

## Setup for users

1. Download the APK above and install it (allow installs from your browser or file manager). If Play Protect blocks it ("App blocked to protect your device"), switch off *Scan apps with Play Protect* in the Play Store's Play Protect settings for the install, or install it with `adb install`.
2. Under **Accessibility**, switch on **Phone Agent** (the only system setting needed). When the APK is installed outside a store on Android 13+, first allow it under App info → ⋮ → "Allow restricted settings".
3. **Continue with ChatGPT**: sign in in the browser and allow ChatGPT plan usage (Plus/Pro).
4. Optional: allow the microphone to give tasks and corrections by voice.
5. Say or type a task on Home and press the arrow.

## Using it

**While the agent works**, a small island sits at the bottom of the screen: what the agent is doing right now, plus buttons to expand, pause and stop. A dot with a ripple shows where it taps, a trail where it swipes, and an outline around fields it types into.

- **Expand the island** (the arrow, a tap, or a swipe up) for the panel: everything the agent did so far and a text field with a mic.
- **Full screen.** The corner button in the panel opens the run in the app. The agent waits while the app is in front; *Continue*, sending a message or answering a question takes you back and it carries on.
- **Steer at any time.** Type or say a correction ("make it 7:00 instead"). It goes into the very next step; actions the agent had planned for the old screen are dropped.
- **Take over.** Touches outside the island go to the phone as usual. The agent waits while you tap and then continues from the screen you left it on.
- **Questions.** When a task is ambiguous (two contacts called Alex, no time given), the agent asks in the panel. Answer with a tap, by typing or by voice.
- **Confirm before anything irreversible.** Sending, posting, paying and deleting first show exactly what will happen and wait for your OK. You can switch this off in Settings.
- **Follow-ups.** After a run, type or say the next task in the same panel. It continues from the current screen and knows the previous result.

The overlay is hidden from the screenshots sent to the model, and the agent's own taps pass through it to the app below.

**In the app:**

- **Home:** a new task, full screen: model picker, suggestions and the input with voice and "ask first". Until accessibility and sign-in are done, the two setup steps take the middle. While a run is going, Home shows the run.
- **Runs:** every finished run, grouped by day and filterable. A run shows its answer, stats, each step (including your messages and answers) and the last screen.
- **Usage:** tasks, tokens and agent time for 7 days, 30 days or all time, tokens per day, averages per task and a breakdown by model. Plan limits themselves are only shown by ChatGPT, so the screen links there.
- **Settings:** account, permissions, model, reasoning effort, screen-reading mode, "ask before sending, paying or deleting", "wait while I touch the screen", voice language, run history and a debug log.

## Architecture

```
MainActivity  ── Home / Runs / Usage / Settings (plain views, built in code)
AgentService  ── AccessibilityService (the one switch)
   observe(): accessibility tree of all windows → numbered element list
              + screenshot (takeScreenshot, scaled to 720 px wide, boxes in hybrid mode)
   act():     dispatchGesture (tap / long press / swipe), ACTION_SET_TEXT, IME enter,
              scroll actions, global actions (back/home/…), launch intents
Overlay       ── island + chat panel (TYPE_ACCESSIBILITY_OVERLAY); watches outside touches,
              lets the agent's gestures through, hides itself for model screenshots
TouchLayer    ── full-screen, untouchable overlay that animates the agent's taps, swipes and typing
Voice         ── SpeechRecognizer with live partial results and automatic language (see below)
Agent         ── loop: observe → Responses API (function tools) → execute → repeat (max 40 steps);
              run_script, user messages, pause, hold-while-touching / app open, ask_user and confirm
Runs          ── run history on disk (summary.json with steps, tokens, timing) → Runs + Usage screens
Auth          ── Sign in with ChatGPT (dynamic client registration, PKCE, loopback 127.0.0.1:1455)
OpenAI        ── POST /v1/responses with store=false, stream=true (SSE)
```

No third-party dependencies (HttpURLConnection, org.json, java.security).

### Observation modes (switch in the app)

| Mode | The model gets | Actions use |
|---|---|---|
| `auto` (default) | The tree. A screenshot with numbered boxes is added only when the model calls `look`, when the last 2 actions failed or didn't change the screen, or when the app window has fewer than 3 interactive elements | IDs, x,y from the screenshot |
| `tree` | Text list `[id] Type "label" flags @(x,y)` from the accessibility tree | Element IDs (taps at the element center) |
| `screenshot` | Only the screenshot (720×1616) | Pixel coordinates x,y |
| `hybrid` | Screenshot with numbered boxes plus the element list | IDs, coordinates as a fallback |

### Scripts: several steps per model call

When the next screens are predictable, the model calls `run_script` with up to 12 steps (`tap`, `long_press`, `type`, `scroll` with `until`, `press_key`, `open_app`, `wait`, `wait_for`). Steps name their target by its visible text, so they work on screens the model has not seen yet. Each step waits up to 3 s for its target (exact text first, partial matches after a moment). The script stops at the first step that fails, and the model gets a step-by-step report plus the current screen and decides again. Example: "Open Settings and turn off Bluetooth" takes 3 model calls instead of 6 (open Settings → Connected devices → Connection preferences → Bluetooth in one script). With "ask first" on, final send/pay/delete buttons are refused inside scripts; they need `confirm` and a single tap.

### Voice language

"Automatic" (the default) uses the phone's languages plus the keyboard's languages. It starts in the language it heard last time, or in the language the recent tasks were typed in. On Android 14+ with an on-device recognizer, the spoken language is detected; if it differs and the recognizer could not switch by itself, the transcript is dropped and it listens again in the detected language ("Say it again in Deutsch…"), which is then remembered. Settings can also pin one language.

### Sign in with ChatGPT (open-source flow)

- First sign-in: `client_id=dynamic_agent_client`, `agent_name_hint=Phone Agent`, `ext_agent_host_id=urn:uuid:…`. OpenAI returns an issued `client_id`, which the app stores and reuses.
- Scopes: `openid profile email offline_access resource.invoke chatgpt.tokens.use.direct`, `resource=https://api.openai.com/v1`.
- Redirect: `http://127.0.0.1:<port>/auth/callback`. The app runs a small HTTP listener; Chrome on the same phone reaches it.
- Checks: ID token (RS256 against JWKS, iss/aud/exp/nonce) and that the `chatgpt.tokens.use.direct` scope was granted. Access tokens last 1 h; refresh tokens rotate.
- Restrictions on this route:
  - `store:false`, `stream:true`.
  - Function tools must sit in a `namespace`.
  - OpenAI's **native computer-use tool is not allowed**, so screenshot mode works through our own `tap(x,y)` functions.
- Plus has a 5-hour limit shared across all apps; usage is listed at chatgpt.com/settings/usage.
- Officially meant for open-source or locally run apps. A paid or hosted app needs OpenAI's interest form.

## Development and testing

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
# switch on accessibility without the UI (emulator):
adb shell settings put secure enabled_accessibility_services dev.phoneagent/dev.phoneagent.AgentService
adb shell settings put secure accessibility_enabled 1
```

Sign in through the desktop browser (useful in the emulator):

```bash
adb shell am start -n dev.phoneagent/.MainActivity --ez login true --ez no_browser true
adb logcat -d -s PhoneAgent:I | grep AUTH_URL      # open this URL on the PC
adb forward tcp:1455 tcp:1455                       # the callback then reaches the app
```

Start a task from adb (debug builds only):

```bash
adb shell am start -n dev.phoneagent/.MainActivity --es task "…" --es mode tree --es effort low --ez run true
```

Test speech recognition with synthesized speech (debug builds; uses the phone's text-to-speech, no microphone):

```bash
adb shell am broadcast -a dev.phoneagent.VOICE_TEST -p dev.phoneagent --es text "'Mach bitte das WLAN aus'" --es tts de-DE --es langs en-US,de-DE
adb logcat -d -s PhoneAgent | grep -i voice
```

Save what the model sees on the current screen, without an AI call:

```bash
adb shell am broadcast -a dev.phoneagent.DUMP -p dev.phoneagent --es name gmail-inbox
adb pull /sdcard/Android/data/dev.phoneagent/files/dumps/
```

Every run writes `files/runs/<time>-<mode>/` with `step-NN.jpg`, `step-NN-tree.txt`, `log.txt` and `summary.json` (screenshots and trees are kept for the newest 20 runs). Selected runs are in [`docs/test-runs/`](docs/test-runs/).

## Test results

See [`docs/RESULTS.md`](docs/RESULTS.md).
