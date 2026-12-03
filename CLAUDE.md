# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

AudysseyOne is a single self-contained web page, `AudysseyOne.html`. It contains inline CSS and one inline
`<script>`; JSZip, SweetAlert2 and math.js (unused) load from CDNs. It:

1. reads an Audyssey MultEQ `.ady` calibration file;
2. drives Room EQ Wizard (REW) through its local REST API at `http://localhost:4735` to optimise levels,
   distances, filters and crossovers;
3. downloads a new `*_OneOptimized.ady` for the MultEQ Editor app to upload to the receiver.

There is no build, package manager, linter or test suite. To run it, open the HTML file in a browser with
REW running and its API server started.

`ADY-FORMAT.md` documents the `.ady` JSON format and the sources it is drawn from. Read it before changing
anything that reads or writes `.ady` fields. `README.md` is the original author's v1.1/v1.2 notes, and parts
of it no longer match the code: for example, the 80 Hz crossover floor and "line 625".

## User workflow the code depends on

1. **Upload** (`handle_adyUpload`) stores the raw `.ady` text in `adyContents`. It also downloads a zip of
   every impulse response as REW text files named `<commandId><position>.txt` (`FL0.txt`, `SW13.txt`, …),
   plus a `DrTooleTargetCurve.txt` house curve.
2. The user imports all IR files into REW, in order and without renaming them, and sets the house curve.
   **REW measurement titles therefore equal the `.ady` `commandId` plus a position digit**, and the code
   relies on that throughout.
3. **Start** (`startButton_clicked` → `optimizerOCA`) runs the pipeline below.

## Pipeline (`optimizerOCA`)

`checkModelSpeedOfSound` → `updateConstants` → `check_initialConditions` → `setReferenceDistance` →
`getVectorAverages` → `alignLevels` → `alignDelays` → `generateFilters` → `calculateCrossovers` →
`updateADY`

The steps are not obvious from the function names:

- **`dChannels`** is the channel count from the `.ady`, counting the subwoofers as one (SW1 owns the
  measurements). **`indexSW`** is the sub's 1-based position among the REW averages. `updateConstants`
  refuses a file in which more than one sub has its own measurements, because the REW titles of SW1 and
  SW2 would merge.
- **`check_initialConditions`** checks the following before touching REW:
  - REW is reachable, and its version is logged;
  - measurements exist;
  - every REW command the page uses is present in REW's command catalogues;
  - `max-measurements` is large enough.

  It then saves REW's blocking setting and turns **blocking mode on**. `optimizerOCA`'s `finally` restores
  the setting.
- **`getVectorAverages`** cross-correlation aligns and vector-averages each channel's mic positions, then
  deletes the originals. Afterwards REW holds averages 1..`dChannels`, titled `<commandId>o`.
- **`cDist`** is the distance of the channel at REW measurement 1. `Cross corr align` keeps the first
  measurement fixed and shifts the others, so in `alignDelays` every distance, the sub's included, is
  `cDist + offset × sOs`. `sOs` is 343 m/s, or 300 m/s for the models in `checkModelSpeedOfSound`.
  The sub's distance is final only after `calculateCrossovers`.
- **`generateFilters`** creates five measurements per channel `i`, starting at
  `ii = dChannels + 5i − 3`:
  - `ii`: minimum phase;
  - `ii+1`: ÷ target;
  - `ii+2`: inverse;
  - `ii+3`: minimum-phase **filter**, titled `<commandId>`;
  - `ii+4`: the **final** predicted response, `<commandId>final`.

  With the page's "power (RMS) average" option, `ii` is instead the minimum-phase version of the positions'
  `Magn plus phase average`. `getVectorAverages` saved that average's impulse response before deleting the
  positions. The swap preserves the slot layout, and the vector averages still provide all timing and levels.

  `dChannels + 1` is the target curve. Later code addresses these slots by arithmetic:
  - `updateADY` reads the filters at `dChannels + 5`, stepping by 5;
  - `calculateCrossovers` reads the finals at `dChannels + 5k + 1`.

  **Any change that adds or removes a REW measurement shifts these indices.**
- **`calculateCrossovers`** (`searchSubAlignment`) chooses the sub's distance, its polarity and every
  crossover together. The finals carry the receiver's playback timing, so it needs no REW processing.
  - It simulates summation with `crossoverTerms`/`crossoverLoss`: a THX-style 4th-order Linkwitz-Riley
    low-pass on the sub and a 2nd-order Butterworth high-pass on the speaker, sampled every 1/96 octave over
    fc/2..2fc.
  - It tries every 0.01 m sub offset from 12 ms before to 6 ms after the impulse-peak alignment, at both
    polarities. It keeps only offsets that hold every sub within 0..18 m and the 6 m spread.
  - The score is the weighted mean loss: FL, FR and C count 1, heights 0.25 and the rest 0.5. Each
    left/right pair shares one crossover.
  - Within 0.1 dB it prefers normal polarity, then the offset nearest the peak alignment. For crossovers it
    prefers 80 Hz within 0.1 dB.
  - An inverted result only logs advice: Denon/Marantz have no sub polarity setting.
  - It writes `.ady` crossover tokens, where 100–150 Hz become `"10"`…`"15"`.
- **`updateADY`** does the following:
  - replaces every `responseData` IR with a unit impulse;
  - writes the REW filters as `customTargetCurvePoints`: subs below 250 Hz; speakers below 300 Hz plus
    fixed "anti-HFR1" points from 3 to 20 kHz;
  - sets levels, distances, crossovers and speaker type;
  - folds each sub's `trimAdjustment`/`delayAdjustment` into its level and distance;
  - clamps levels to −12..+12 dB in 0.5 dB steps;
  - clamps distances to 0..18 m, and to no more than 6 m beyond the nearest channel (subs included);
  - limits filter points to the receiver's −20 dB maximum cut;
  - turns off Dynamic EQ, Dynamic Volume and LFC.

## REW API helpers and behaviour

- **`fetch_mREW`**: GET, PUT or DELETE one measurement or the whole list.
- **`postNext`**: POST a process command, then `pollComplete` for its result.
- **`postSafe`, `fetchSafe`, `postDelete`**: plain REST wrappers.
- **`fetchFrequencyResponse`**: decodes base64 float32 magnitude and phase into `[Hz, dB, phase°]` points.

All of these go through `retryREW`, which gives up after `maxWaitMs` instead of hanging.

REW behaviour the code depends on (verified on REW 5.40 Beta 152, API 0.9.9):

- **Process results:**
  - Long commands return 202, and their `process-result.processName` carries an `" ID n"` suffix.
  - Quick ones return 200 with the plain name.
  - Even in blocking mode the POST reply's `results` are unreliable, so the code still reads
    `process-result`.
- **Frequency grid:**
  - `/frequency-response` returns log spacing for smoothed data, so the code always requests
    `?smoothing=None` for linear spacing, using `startFreq` + `freqStep`.
  - Derived minimum-phase measurements use a 0.091553 Hz step; imported IRs use 0.366211 Hz.
- **Imports and averages:**
  - Imports run in the background (202), so the page waits for the measurement count to rise.
  - A measurement imported from frequency-response data alone does not go through the filter arithmetic the
    way one with an impulse response does. Always import impulse responses.
  - Re-importing an exported impulse response keeps its shape but not its level (about −25 dB), so
    re-level it.
  - An average starts one frequency bin above its inputs.
  - `RMS average` has no impulse response; `Magn plus phase average` (titled "RMS + phase average") has one.
- **Other quirks:**
  - The house-curve POST body is a plain JSON string path.
  - `/import/impulse-response` needs an **absolute** path.
- **`delay`** is a sleep between some steps that stages scale up during a run; `optimizerOCA` restores it at
  the end.

## Testing changes

Verify against a live REW instead of reasoning about it. The approach used so far:

1. Import a real `.ady`'s IRs into an empty REW via `/import/impulse-response`.
2. Extract the page's last `<script>` and run `optimizerOCA` in a Node `vm` context with stubbed
   `document`, `console`, `URL.createObjectURL` (to capture the output Blob) and `swal`.
3. Compare the output `.ady` before and after the change.
4. Leave REW as you found it: delete the measurements, clear the house curve and restore the blocking
   setting.

No such harness is committed. A real MultEQ Editor export with no subwoofer is attached to upstream
issue #7. To use it, relabel one channel as `SW1`, because the page refuses to run without a sub.

## Editing conventions

- **`AudysseyOne.html` has mixed line endings:** mostly CRLF, plus a block of LF lines in the house-curve
  section. Don't normalise them. After editing, confirm that `git diff --stat` and
  `git diff --ignore-cr-at-eol --stat` report the same counts.
- `.ady` numeric fields may be JSON strings or numbers. Read them with `parseFloat`, and keep existing
  string fields as strings: the app writes `trimAdjustment` and `delayAdjustment` as `"0.0"`.
- The page sends `console.log`, `console.info` and `console.warn` to the on-page log, so they are
  user-facing messages.
