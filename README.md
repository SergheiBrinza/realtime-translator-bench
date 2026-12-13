<div align="center">

# realtime-translator-bench

**Realtime speech-to-speech translation between Romanian, Russian and English**<br>
a JVM test bench and an Android app on top of one engine layer

`OpenAI gpt-realtime-translate` · `Google Gemini Live Translate` · `Palabra` · `Azure AI Speech`

</div>

<p align="center"><img src="figures/modules.png" width="100%" alt="Modules"></p>

*Source code is kept private and is available on request.*

## Highlights

- **52 ms** first connect to Gemini on the phone with pre-warming (132 ms without).
- **0 ms** to silence audio on stop; device release at most 65 ms over 100 stress-test cycles on the emulator.
- **About 21 ms** added by RNNoise voice cleaning, about 6% of real time on the phone.
- **Version 1.0.0 build:** APK of 47.8 MB, app bundle of 29.9 MB, 725 app unit tests passing.

## Components

**Command-line bench.** Streams one WAV clip (at most 60 s) at real-time pace to each provider over WebSocket and records connect time, time to first source text, first translated text, first translated audio, end lag and lag drift. Each run writes the translated audio, a redacted event log and a summary file.

**Android app.** One-way translation, two-way dialog (two sessions on one microphone), meeting transcripts and dictation. It picks the audio route and the service automatically, fails over to the next service when a connection fails, and reconnects.

**In-app service benchmark.** Runs bundled 8 s clips in Russian, Romanian and English through each service and measures connect time, first text, first audio and end lag.

| Module | Role |
|---|---|
| `engines/` | pure JVM Kotlin: provider adapters, recorder, resamplers, voice activity detection, key redaction |
| `cli/` | the JVM bench on top of `engines/` |
| `azure/` | Azure AI Speech on the Microsoft Speech SDK |
| `app/` | Jetpack Compose; a state machine with failover, reconnect and watchdogs; RNNoise through the NDK |

Audio chunk sizes: OpenAI 200 ms, Gemini 100 ms, Palabra 320 ms. API keys come from environment variables (CLI) or are entered in the app and encrypted with an Android Keystore key; keys are redacted from event logs.

## Latency

<p align="center"><img src="figures/first_connect.png" width="80%" alt="First connect"></p>

| ms | OpenAI | Gemini | Palabra |
|---|--:|--:|--:|
| CLI handshake, connect / ready | 1511 / 1785 | 130 / 504 | 500 / 1958 |
| Phone, first connect without / with pre-warm (median of 5) | 576 / **508** | 132 / **52** | 63 / **62** |
| Emulator, first connect without / with pre-warm (median of 5) | 1023 / 471 | 565 / 39 | 620 / 56 |

- Catch-up playback at 1.15× clears a 3 s burst backlog to under 150 ms in 2480 ms, against 2855 ms in the comparison case (unit test).
- RNNoise p99 at most 727 µs per 10 ms frame on the phone.
- Emulator stress test with 200 starts: no session reached "live" without a confirmed service session.

## Pricing reference

OpenAI $0.034/min · Gemini about $0.0368/min on a paid key · Palabra $0.04/min · Azure S1 $2.50 per audio hour (F0 free tier: 5 audio hours per month), as recorded in the project notes.

## Third-party components

RNNoise (BSD-3-Clause); Oboe, ZXing and CameraX (Apache-2.0); Microsoft Speech SDK (proprietary, with redistribution conditions). Test clips are LibriVox recordings. Cloud services are used under each provider's terms.

<div align="center"><sub>Copyright © 2026 Serghei Brinza. All rights reserved.</sub></div>
