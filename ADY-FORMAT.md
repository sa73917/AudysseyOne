# The `.ady` calibration file format

An `.ady` file is what the Audyssey MultEQ Editor app (iOS/Android) exports after a calibration and
imports again to upload filters to a Denon or Marantz AV receiver. AudysseyOne reads one, optimises it
with REW, and writes a new one for the app to upload.

Audyssey does not publish the format. This description is pieced together from:

| Tag | Source |
|---|---|
| **APP** | A real MultEQ Editor export: `test-2024-03-27.ady` (Denon AVC-X6500H, 10 channels, 4 mic positions), attached to [AudysseyOne issue #7](https://github.com/ObsessiveCompulsiveAudiophile/AudysseyOne/issues/7). |
| **WE** | [Audyssey-Web-Editor](https://github.com/Vladi-ed/Audyssey-Web-Editor): `src/app/interfaces/` and `src/app/helper-functions/`. |
| **RB** | [ratbuddyssey](https://github.com/ratbuddy/ratbuddyssey): `Ratbuddyssey/Core/Models/` and `Core/Services/`. |
| **AVR** | [marantz-denon-mqtt `docs/telnet/AUDYSSEY.md`](https://github.com/alsak0de/marantz-denon-mqtt/blob/main/docs/telnet/AUDYSSEY.md), which describes the receiver's own HTTP API (not the file). |
| **A1** | `AudysseyOne.html` in this repository. |

When the sources disagree, this document says so rather than picking one.

## Encoding

- The file is UTF-8 JSON with no wrapper. The app writes it on one line.
- Keys are **camelCase** (`detectedChannels`, `commandId`, …) [APP, WE, RB]. The only exception is the
  filter objects, whose keys are **PascalCase** (`DispLargeData`, `Coefficient48kHz`, …) [APP, WE]. The
  `.ady` example in the AVR document uses PascalCase throughout (`DetectedChannels`, `CommandID`); real
  files do not.
- The app writes many numbers as **JSON strings**: `"0.0"`, `"-1.686964E-4"`. Readers must accept a
  string or a number for every numeric field [RB `NumericStringJsonConverter`, WE
  `normalize-ady-channels.ts`]. AudysseyOne writes `customLevel` and `customDistance` as JSON numbers,
  and both editors and the app accept that.
- A key that is missing means "not set". `null` means "Auto" for `customLevel` and `customDistance` [WE].
- Tools should keep keys they do not recognise when they rewrite a file [RB `ExtensionData`].

## Top level

| Key | Type | Example [APP] | Meaning |
|---|---|---|---|
| `title` | string | `"test-2024-03-27"` | Name given to the calibration in the app. |
| `targetModelName` | string | `"Denon AVC-X6500H"` | Receiver model. Older files use forms like `"*AVR-X3400H"` or `"*SR6012"` [WE `classify-receiver.ts`]. The model decides the speed of sound and which crossovers are allowed (see below). |
| `interfaceVersion` | string | `"00.08"` | Version of the app/receiver interface. |
| `dynamicEq` | bool | `true` | Dynamic EQ on/off. AudysseyOne sets it to `false`. |
| `dynamicVolume` | bool | `false` | Dynamic Volume on/off. AudysseyOne sets it to `false`. |
| `lfcSupport` | bool | `true` | Receiver supports Low Frequency Containment. |
| `lfc` | bool | `false` | LFC on/off. AudysseyOne sets it to `false`. |
| `systemDelay` | int | `124` | Receiver processing delay. Units are not documented. |
| `adcLineup` | number | `2.115000009536743` | ADC calibration constant. Leave it unchanged. |
| `enTargetCurveType` | int | `1` | Target curve: `1` = High Frequency Roll Off 1, `2` = High Frequency Roll Off 2 [RB, WE]. AudysseyOne forces `1` and cancels the roll-off in its own target points (the "anti HFR1" rows). |
| `enAmpAssignType` | int | `12` | Amp assign mode, an index into `FrontA, FrontB, Type3 … Type20` [RB]. |
| `enMultEQType` | int | `2` | `0` = MultEQ, `1` = MultEQ XT, `2` = MultEQ XT32 [RB, WE]. |
| `ampAssignInfo` | string | hex string | Opaque amp/speaker configuration blob. Leave it unchanged. |
| `auro` | bool | `true` | Receiver has Auro-3D. |
| `upgradeInfo` | string | `"None"` | Upgrade state. |
| `dolbyVersion` | number | `0.0` | Present in APP. Neither editor models it. WE notes that the app substitutes 200 Hz for a 180 Hz crossover on some models when the live Dolby version is below 1.6. |
| `subwooferMode` | string | — | `"Standard"`, `"Custom"`, `"Directional"` or `"N/A"` [WE]. Absent in APP. |
| `subwooferLayout` | string | — | e.g. `"N/A"` [WE]. Absent in APP. |
| `subwooferNum` | string | — | Number of subwoofers, as a string, e.g. `"3"` [WE]. Absent in APP. |
| `detectedChannels` | array | | One object per speaker output (see below). Must be non-empty [WE `validate-ady.ts`]. |

## `detectedChannels[]`

| Key | Type | Example [APP] | Meaning |
|---|---|---|---|
| `commandId` | string | `"FL"` | Channel token, the same as the receiver's telnet channel prefix (`FL`, `C`, `SLA`, `SW1`, …). See [Channels](#channels). |
| `enChannelType` | int | `0` | Audyssey channel index. It is more specific than `commandId` (for example, `SBL` can also mean back centre). See [Channels](#channels). |
| `isSkipMeasurement` | bool | `false` | Channel was not measured. |
| `responseData` | object | | Measured impulse responses, one per mic position (see below). |
| `referenceCurveFilter` | object | | The filter Audyssey calculated for the Reference curve (see below). |
| `flatCurveFilter` | object | — | The same shape, for the Flat curve [WE]. Absent in APP. |
| `channelReport` | object | | What the calibration detected (see below). |
| `trimAdjustment` | numeric string | `"0.0"` | dB, added to the level. On subwoofers it is the per-output trim that Audyssey applied (see [Subwoofers](#subwoofers)). |
| `delayAdjustment` | numeric string | `"0.0"` | Metres, subtracted from the distance. On subwoofers it is the per-output delay that Audyssey applied (see [Subwoofers](#subwoofers)). |
| `midrangeCompensation` | bool | `true` | Audyssey's 1–2 kHz dip ("midrange compensation"). AudysseyOne sets it to `false`. |
| `frequencyRangeRolloff` | number | `20000.0` | Upper frequency limit of the correction, in Hz, from 20 to 20000. The app resets an out-of-range value to 20000 [WE]. AudysseyOne writes 20000 for speakers and 250 for subwoofers. The AVR document's example value of `80` is illustrative only. |
| `customTargetCurvePoints` | string[] | `[]` | User target curve points (see below). |
| `customLevel` | number/string/null | `null` | Channel level, −12 to +12 dB in **0.5 dB steps** [WE, RB]. `null` or missing means the level Audyssey measured. RB reads the app's value as a string. |
| `customDistance` | number/null | missing | Channel distance, **0 to 18 m** [WE]. `null` or missing means the distance Audyssey measured (`channelReport.distance`). The receiver stores it to 0.01 m or ft [AVR]. |
| `customCrossover` | string | missing | Crossover token (see below). Missing means Audyssey's own choice. |
| `customSpeakerType` | string | missing | `"S"` (Small) or `"L"` (Large) are the editable values [RB]. WE also lists `"E"` (Exist), `"N"` (None), `"Wireless"` and `"WirelessStereo"`. AudysseyOne writes `"S"` for every speaker. |

### `responseData`

```json
"responseData": { "0": ["-1.686964E-4", "2.3075843E-5", …], "1": […], "2": […], "3": […] }
```

- Keys are mic-position indices as strings, starting at `"0"`. APP has four positions.
- Each value is an impulse response of **16384 samples at 48 kHz** (0.341 s), stored as numeric strings.
  [APP: length; A1: AudysseyOne exports them to REW with a sample interval of `2.0833333333333333E-5` s,
  which is 1/48000.]
- When it writes its output, AudysseyOne replaces every response with a unit impulse (`"1"` followed by
  16383 `"0"`). The receiver then derives a filter from a flat "measurement" plus the target curve, so
  all the correction comes from `customTargetCurvePoints`.

### `referenceCurveFilter` / `flatCurveFilter`

The filter Audyssey calculated, used for display and for the receiver's DSP. In APP every value is a
numeric string.

| Key | Length [APP] | Meaning |
|---|---|---|
| `DispLargeData` | 61 | Curve shown in the app's large graph. |
| `DispSmallData` | 9 | Curve shown in the small graph, 9 bands. |
| `Coefficient32kHz` | 1024 | FIR taps for 32 kHz sources. |
| `Coefficient441kHz` | 1024 | FIR taps for 44.1 kHz sources. |
| `Coefficient48kHz` | 1024 | FIR taps for 48 kHz sources. |

RB describes this object as "empty (`{}`) in factory .ady files". APP shows it filled in, so it should be
kept rather than dropped. The "dummy subwoofer" file attached to issue #7 has camelCase keys
(`coefficient48kHz`), 512 taps and plain numbers here. That file was edited by hand and is not a valid
example.

### `channelReport`

| Key | Type | Example [APP] | Meaning |
|---|---|---|---|
| `enSpeakerConnect` | int | `2` | Speaker setting detected by the calibration: `0` None, `1` Small, `2` Large, `3` Exist, `4` Wireless, `5` WirelessStereo [WE]. In APP the fronts are `2` and the others `1`. |
| `customEnSpeakerConnect` | int | missing | User override of the above, using the same values. AudysseyOne writes `1` (Small) for every speaker. |
| `isReversePolarity` | bool | `false` | Calibration detected reversed polarity. |
| `distance` | number | `3.33` | Distance Audyssey measured, in metres. |

### `customTargetCurvePoints`

```json
"customTargetCurvePoints": ["{20, 0}", "{94.13, 0.63}", "{248.74, -9.49}", "{20000, 0}"]
```

- Each point is a string `"{<frequency Hz>, <gain dB>}"`. The two numbers are separated by a comma and a
  space and wrapped in braces.
- Points are ordered by frequency.
- RB accepts frequencies of 10–24000 Hz and gains of −20 to +12 dB. It cites Chris Kyriakakis for
  10 Hz–24 kHz and +9 dB, and adds the rest from observed files.
- WE copies the app's handling of the ends of the curve:
  - If no point lies within half an octave of 20 Hz, a `{20, 0}` point is implied.
  - If no point lies within half an octave of 20 kHz, a `{20000, 0}` point is implied.
  - An explicit 0 dB point at exactly 20 Hz or 20000 Hz is treated as one of those implied points.
- RB writes no target points for `enChannelType` 55 (Subwoofer 2), because SW2–SW4 share SW1's
  target.
- AudysseyOne writes one point per REW frequency bin:
  - 0.0916 Hz bins up to 250 Hz for subwoofers;
  - up to 300 Hz for speakers, followed by 34 fixed points from 3 kHz to 20 kHz that cancel the HFR1
    roll-off.
  - It does not check how many points the app or receiver accepts.

### `customCrossover`

The value is a **string token**, not a number:

| Token | `"40"` | `"60"` | `"70"` | `"80"` | `"90"` | `"10"` | `"11"` | `"12"` | `"15"` | `"18"` | `"20"` | `"25"` | `"F"` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hz | 40 | 60 | 70 | 80 | 90 | 100 | 110 | 120 | 150 | 180 | 200 | 250 | Full band (Large) |

- Three-digit frequencies keep only their first two digits [WE `decode-crossover.ts`,
  `receiver-crossovers.ts`; A1].
- WE also lists a `"U"` token, which it does not explain.
- **The sources disagree on this encoding.** RB's `CrossoverList` uses `"100"`, `"110"` … `"250"` and
  says the file stores those tokens verbatim. WE and AudysseyOne both use the two-character tokens. No
  available app export sets a crossover, so neither encoding can be confirmed from a real file.
- Not every receiver supports every value [WE `receiver-crossovers.ts`]:
  - **70 Hz** only exists on the models WE lists, roughly 2022 and later (AVR-X3800H, Cinema 70s/60/50/40,
    AV 10, A1H, and newer).
  - **180 Hz** only exists on those models and on the 2018–2022 models WE lists (X8500H, AV8805, x600H,
    x700H, SR5014/6014, SR x015, …).
  - The AVR's HTTP API lists `0` (full range), 40, 60, 70, 80, 90, 100, 110, 120, 150, 180, 200 and
    250 Hz on a Cinema 70s [AVR].

## Channels

`commandId` tokens [RB `AudysseyChannelNames.cs`, WE `decode-channel-name.ts`]:

| Group | Tokens |
|---|---|
| Front | `FL`, `C`, `FR`, `FWL`, `FWR` |
| Surround | `SL`, `SR`, `SLA`, `SRA`, `SLB`, `SRB`, `SBL`, `SBR` |
| Height / top | `FHL`, `FHR`, `CH`, `RHL`, `RHR`, `SHL`, `SHR`, `TFL`, `TFR`, `TML`, `TMR`, `TRL`, `TRR`, `TS` |
| Dolby enabled | `FDL`, `FDR`, `SDL`, `SDR`, `BDL`, `BDR` |
| Subwoofer | `SW1`–`SW4`; also `SWMIX`, `SWMIX1`–`SWMIX4` in measurement contexts |

`enChannelType` values [WE `channel-type-names.ts`]. APP confirms 0, 2, 5, 8, 10, 13, 18, 25, 33 and 40.

| # | Channel | # | Channel | # | Channel |
|---|---|---|---|---|---|
| 0 | Front Left | 22 | Top Rear Right | 44 | Subwoofer Left |
| 1 | Center | 23 | Front Height Wide Right | 45–46 | Subwoofer Right |
| 2 | Front Right | 24 | Surround Height Right | 47–48 | Subwoofer Front |
| 3 | Front Wide Right | 25 | Rear Height Right | 49–50 | Subwoofer Rear |
| 4 | Surround Right | 26 | Dolby Surround Right | 51 | Subwoofer Middle |
| 5 | Surround Right (A) | 27 | Surround Back Height Right | 52–53 | Subwoofer (LFE) |
| 6 | Surround Right B | 28 | Dolby Back Right | 54 | Subwoofer (SWMix1) |
| 7 | Surround Right C | 29 | Dolby Back Center | 55 | Subwoofer 2 (SWMix2) |
| 8 | Surround Back Right | 30 | Dolby Back Left | 56 | Subwoofer 3 (SWMix3) |
| 9 | Surround Back Center | 31 | Surround Back Height Left | 57 | Subwoofer 4 (SWMix4) |
| 10 | Surround Back Left | 32 | Dolby Surround Left | 58–59 | Subwoofer Front Left |
| 11 | Surround Left C | 33 | Rear Height Left | 60–61 | Subwoofer Front Right |
| 12 | Surround Left B | 34 | Surround Height Left | 62 | Subwoofer Rear Left |
| 13 | Surround Left (A) | 35 | Front Height Wide Left | 63 | Subwoofer Rear Right |
| 14 | Surround Left | 36 | Top Rear Left | 64 | Subwoofer Rear |
| 15 | Front Wide Left | 37 | Top Middle Left | 65 | Subwoofer (LFE) |
| 16 | Center Height | 38 | Dolby Front Left | | |
| 17 | Dolby Front Center | 39 | Top Front Left | | |
| 18 | Front Height Right | 40 | Front Height Left | | |
| 19 | Top Front Right | 41 | Top Surround | | |
| 20 | Dolby Front Right | 42 | Subwoofer | | |
| 21 | Top Middle Right | 43 | Subwoofer Left | | |

## Subwoofers

- A subwoofer is any channel whose `commandId` starts with `SW` [RB, A1].
- In Standard mode, with several subs (`enChannelType` 54–57, `SW1`–`SW4`), **SW1 owns the
  measurements, target curve and filters**. SW2–SW4 share them and keep only their own
  `trimAdjustment` and `delayAdjustment`, which Audyssey sets to level-match and time-align each sub
  output [WE]. Directional sub layouts use the positional types (43–53, 58–65) and are processed
  separately [WE].
- `customLevel` for a sub is −12 to +12 dB, the same as for speakers. The receiver's own sub level is
  also ±12 dB: `PSSWL` 380–620 means −12 to +12 dB in 0.1 dB units [AVR].
- RB and AudysseyOne both derive the sub trim floor as `-(12 + min(trimAdjustment)) / 2`.
- **`delayAdjustment` is subtracted and `trimAdjustment` added.** This is the best evidence so far, but it
  is not yet confirmed on a sub.
  - [denon-multeq-tools](https://github.com/philippderdiedas/denon-multeq-tools) (WTFPL) reproduces the
    MultEQ Editor app's upload. Its `meq_protocol.app_distance` sends `ms × 0.3443 − delayAdjustment` metres,
    clamped to 0..18 m and rounded to 1 cm. Its `app_level` sends `trim + trimAdjustment`, rounded to 0.5 dB
    and clamped to ±12 dB.
  - That tool was checked only on an XT receiver with no sub, so the sign for subs is inferred.
  - A1 Evo ([MJ](https://github.com/navid0308/A1Evo_MJ_Custom)) and [Nexus](https://github.com/BRNKR/audyssey_one)
    also subtract `delayAdjustment`. RB's `6.0 - max(delayAdjustment)` headroom matches adding it.
  - AudysseyOne subtracts it. Its sub search keeps every sub's resulting distance within 0..18 m and the
    6 m spread.
- When it writes a sub, AudysseyOne:
  - folds that sub's `trimAdjustment` into `customLevel`;
  - subtracts its `delayAdjustment` from `customDistance`;
  - then zeroes both adjustments (`"0.0"`).

## Distance and speed of sound

- Distances are in metres. The receiver delays each channel by
  `(max distance − its distance) / speed of sound`, so only **differences** between distances matter.
  Adding the same amount to every distance changes nothing.
- Most receivers convert at **343 m/s**. The following models convert at **300 m/s**, matched on the
  last six characters of `targetModelName` [A1 `specialModels`, RB `AudysseyHardwareQuirks.cs`]:
  - Denon AVR-X `X1300W`–`X6300H`, `X1400H`–`X6400H`, `X1500H`–`X8500H`, `X1600H`–`X3600H` and
    `X1700H`–`X6700H`;
  - Marantz `SR5011`–`SR8015`;
  - `AV7703`–`AV7706` and `AV8805`;
  - `NR1607`, `NR1608` and `NR1711`.
  - See the source lists for the exact members.

## What AudysseyOne relies on, checked against these sources

| Assumption in `AudysseyOne.html` | Status |
|---|---|
| `customLevel` −12 to +12 dB in 0.5 dB steps (speakers and subs) | Confirmed [WE, RB, AVR]. |
| `customDistance` 0–18 m | Confirmed [WE]. |
| Crossover tokens `"40"` … `"15"` with 100–150 Hz written as two characters | Agrees with WE. RB disagrees (see above). |
| Crossover candidates 40, 60, 80, 90, 100, 110, 120, 150 Hz | All valid on every model. 70 Hz (2022+ models) and 180/200/250 Hz are never chosen. |
| Crossovers below 80 Hz are allowed (40/60 Hz can win) | RB's validator warns below 80 Hz, citing an older AudysseyOne that forced an 80 Hz minimum. This version only prefers 80 Hz among near-ties. |
| 48 kHz, 16384-sample impulse responses | Consistent with APP's lengths. The sample rate is A1's own assumption; no other source states it. |
| `enTargetCurveType: 1` is HFR1, and the "anti HFR1" rows cancel it | Consistent with RB, WE. |
| `customEnSpeakerConnect: 1` means Small | Consistent with WE. |
| Bass management slopes (THX: 4th-order LR low-pass, 2nd-order BW high-pass) used by the crossover search | **Not covered by any source.** |
| Maximum number of `customTargetCurvePoints` | **Not covered by any source.** |
