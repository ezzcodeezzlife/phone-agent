# AndroidWorld comparison (2026-11-29)

Phone Agent 0.1.6 against four other open-source phone agents on a sample of [AndroidWorld](https://github.com/google-research/android_world) (Google Research). Every agent used the **same model** at the same setting, so the numbers compare the agent frameworks, not the models.

Raw numbers: [`results.csv`](results.csv) (one row per agent and task), [`tasks.json`](tasks.json) (the sample).

## Result

26 tasks were run by all five agents:

| Agent | Solved | 95 % interval | Median time | Tokens per task | Said "done" but wrong | API list price per solved task |
|---|---|---|---|---|---|---|
| **Phone Agent 0.1.6** | **21 (81 %)** | 62–91 % | **34 s** | **33k** | **2** | **$0.027** |
| Open-AutoGLM | 18 (69 %) | 50–83 % | 45 s | 61k | 5 | $0.068 |
| Mobilerun | 18 (69 %) | 50–83 % | 76 s | 51k | 4 | $0.086 |
| Mika | 17 (65 %) | 46–81 % | 58 s | 258k | 5 | $0.086 |
| Midscene | 16 (62 %) | 43–78 % | 37 s | 134k | 3 | $0.093 |

**The intervals overlap, so the order is not statistically certain.** The clear differences are tokens and time.

Everything each agent ran (solved / run), by AndroidWorld's difficulty label:

| Agent | All | Easy | Medium | Hard |
|---|---|---|---|---|
| Phone Agent 0.1.6, run 2 | 22/30 | 15/16 | 6/9 | 1/5 |
| Phone Agent 0.1.6, run 1 | 19/28 | 13/16 | 4/7 | 2/5 |
| Open-AutoGLM | 20/30 | 14/16 | 3/9 | 3/5 |
| Mika | 20/30 | 12/16 | 5/9 | 3/5 |
| Mobilerun | 18/26 | 12/16 | 6/9 | 0/1 |
| Midscene | 17/29 | 14/16 | 2/9 | 1/4 |

Mobilerun and Midscene have open tasks because the model's usage limit was reached. Mobile-Agent v3.5 was set up but not run for the same reason.

## Setup

- **Tasks:** 30 of AndroidWorld's 116 tasks, a random sample stratified by difficulty (16 easy, 9 medium, 5 hard), drawn once before any agent ran. AndroidWorld commit `55ddaf5`, task seed 30, AndroidWorld's own step budgets. Wall-clock limit per task: 420–1500 s, depending on the budget.
- **Scoring:** AndroidWorld's own check of the device state. The agent must also report "done" itself (AndroidWorld's rule). One run per task.
- **Device:** one Android 13 emulator (API 33, Google APIs image) per agent, all clones of the same image.
- **Model:** `gpt-6.1-terra`, reasoning effort `low`, for every agent, through a local adapter that translates chat-completions requests to the Responses API.
- **Versions:** Open-AutoGLM `86f5538`, Midscene `@midscene/android` 1.17.8, Mika 0.1.51, Mobilerun 0.7.4 (Portal 0.8.2). Chosen by GitHub stars among agents that operate an Android phone. Operit was skipped because it is arm64-only and the emulator is x86_64.

## Read this before quoting numbers

- **Phone Agent was run twice.** Run 1 was partly under heavy machine load and two SMS tasks could not start (17 of 24 on the common tasks). The table uses run 2 (21 of 26). The decision to rerun was made after seeing run 1.
- **Mika and Open-AutoGLM were restarted after partial results**, in their favour: Mika because its remote API refuses deletions (tasks now go in through its chat field, Autonomous mode), AutoGLM because its fixed app list did not contain the benchmark apps.
- **Small changes to make the others run at all:** AutoGLM and Mobile-Agent got the benchmark apps in their app lists, AutoGLM's Chinese system prompt was kept, and the date shown to agents was set to the emulator's date.
- **AutoGLM and Mobile-Agent are built around their own fine-tuned models.** Here they run on a general model.
- **Mika's two clock tasks** are marked n/a: Mika works on a virtual display while the check reads the main screen (inferred). Without these two tasks (24 left): Phone Agent 19, Mika 17, AutoGLM 16, Mobilerun 16, Midscene 14.
- **Midscene** uses adb shell commands in some tasks (for example to switch Wi-Fi off). An app on the phone cannot do that.
- **Phone Agent ran as a test build** of 0.1.6: model requests went to the adapter instead of the sign-in, "ask first" was off, questions got the automatic answer "decide yourself", and the step limit was AndroidWorld's. The agent loop was unchanged.
- Times include emulator and network noise. Tasks with model connection errors are left out of the median.

Numbers the projects publish themselves are not comparable (other models, full benchmark): [Midscene 93 %](https://midscenejs.com/android-world-benchmark-report), [Mobilerun 91 %](https://github.com/droidrun/mobilerun) (README badge), [Mobile-Agent v3.5 72 %](https://arxiv.org/abs/2602.16855).

## Every task

✓ solved, ✗ not solved, – not run, n/a not measurable

| Task | Difficulty | Phone Agent (run 2) | Open-AutoGLM | Mobilerun | Mika | Midscene |
|---|---|---|---|---|---|---|
| ClockStopWatchRunning | easy | ✓ | ✓ | ✓ | n/a | ✓ |
| ClockTimerEntry | easy | ✓ | ✓ | ✓ | n/a | ✓ |
| MarkorDeleteAllNotes | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| NotesRecipeIngredientCount | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| RecipeDeleteSingleWithRecipeWithNoise | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| SimpleCalendarAnyEventsOnDate | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| SimpleCalendarDeleteEvents | easy | ✓ | ✓ | ✗ | ✓ | ✗ |
| SimpleCalendarEventsInTimeRange | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| SimpleCalendarFirstEventAfterStartTime | easy | ✓ | ✗ | ✗ | ✗ | ✗ |
| SimpleCalendarNextEvent | easy | ✓ | ✓ | ✗ | ✓ | ✓ |
| SimpleDrawProCreateDrawing | easy | ✗ | ✓ | ✓ | ✓ | ✓ |
| SimpleSmsSendClipboardContent | easy | ✓ | ✓ | ✓ | ✗ | ✓ |
| SystemBluetoothTurnOffVerify | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| SystemBrightnessMaxVerify | easy | ✓ | ✗ | ✗ | ✓ | ✓ |
| SystemWifiTurnOffVerify | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| TasksDueOnDate | easy | ✓ | ✓ | ✓ | ✓ | ✓ |
| CameraTakeVideo | medium | ✓ | ✓ | ✗ | ✓ | ✓ |
| ExpenseDeleteDuplicates2 | medium | ✓ | ✗ | ✗ | ✗ | ✗ |
| FilesMoveFile | medium | ✗ | ✗ | ✓ | ✗ | ✓ |
| MarkorChangeNoteContent | medium | ✓ | ✓ | ✓ | ✓ | ✗ |
| MarkorCreateNoteFromClipboard | medium | ✓ | ✓ | ✗ | ✓ | ✗ |
| RecipeAddMultipleRecipes | medium | ✓ | ✗ | ✓ | ✓ | ✗ |
| RecipeDeleteDuplicateRecipes2 | medium | ✗ | ✗ | ✓ | ✗ | ✗ |
| SimpleSmsResend | medium | ✓ | ✗ | ✓ | ✓ | ✗ |
| SimpleSmsSendReceivedAddress | medium | ✗ | ✗ | ✓ | ✗ | ✗ |
| BrowserMultiply | hard | ✗ | ✓ | ✗ | ✗ | ✗ |
| MarkorTranscribeVideo | hard | ✗ | ✗ | – | ✗ | ✗ |
| RecipeAddMultipleRecipesFromMarkor | hard | ✗ | ✗ | – | ✓ | ✗ |
| SimpleCalendarAddOneEvent | hard | ✓ | ✓ | – | ✓ | ✓ |
| SportsTrackerTotalDistanceForCategoryOverInterval | hard | ✗ | ✓ | – | ✓ | – |

## What 0.1.6 got wrong

- **No memory across screens.** The model only sees the current screen plus a log of its actions. Tasks that read something in one app and use it in another loop: in `RecipeAddMultipleRecipesFromMarkor` it opened the same file again and again until it gave up.
- **Text is cut at 100 characters** in the element list, so longer notes and messages can't be read from it.
- **Taps in the Files app do nothing** (`FilesMoveFile`, `BrowserMultiply`, `MarkorTranscribeVideo`).
- **Empty screens after switching apps.** Right after `open_app`, the element list is sometimes empty and a step is wasted.
- **`run_script` fails on `element: 0`**, which the model adds next to the target text.
- **`open_app` picks the wrong app** when two have a similar name ("Simple Calendar Pro" opened Google Calendar).
