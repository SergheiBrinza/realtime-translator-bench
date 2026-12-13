# realtime-translator-bench

A test bench and Android app for realtime speech-to-speech translation between Romanian, Russian and English, built on three cloud services (OpenAI gpt-realtime-translate, Google Gemini Live Translate, Palabra) plus Azure AI Speech. The main measured result so far is connection latency: on the test phone, with connection pre-warming, the first connect takes a median of 508 ms for OpenAI, 52 ms for Gemini and 62 ms for Palabra. A translation-quality comparison has not been run yet.

## In short

- Three providers behind one engine interface, shared by a JVM command-line bench and the Android app; Azure AI Speech is a fourth service in its own module.
- First connect on the phone (median of 5, Wi-Fi), without and with pre-warm: OpenAI 576 to 508 ms, Gemini 132 to 52 ms, Palabra 63 to 62 ms.
- Stop silences audio in 0 ms; device release took at most 65 ms over 100 stress-test cycles on the emulator.
- Version 1.0.0 build (not published): APK of 47.8 MB, app bundle of 29.9 MB; 725 app unit tests passing at the last recorded run (the engine close-on-open tests fail, stated as pre-existing).

<p align="center"><img src="figures/first_connect.png" width="85%" alt="First connect on the test phone, median of 5, without and with pre-warming."></p>
<p align="center"><em>First connect on the test phone, median of 5, without and with pre-warming.</em></p>

## What it does

- **Command-line bench.** Streams one WAV clip (at most 60 s) at real-time pace to each provider over WebSocket and records connect time, time to first source text, first translated text, first translated audio, end lag and lag drift. Each run writes the translated audio, a redacted event log and a summary file.
- **Android app.** One-way translation, two-way dialog (two sessions on one microphone), meeting transcripts and dictation. It picks the audio route and the service automatically, fails over to the next service when a connection fails, and reconnects.
- **In-app service benchmark.** Runs bundled 8 s public-domain clips in Russian, Romanian and English through each service. It measures connect time, first text, first audio and end lag.

## Architecture

- `engines/`: pure JVM Kotlin module with the provider adapters, recorder, resamplers, voice activity detection and key redaction. Shared by the CLI and the app.
- `cli/`: the JVM bench on top of `engines/`.
- `azure/`: Azure AI Speech service, built on the Microsoft Speech SDK.
- `app/`: Jetpack Compose app. A state machine with failover and reconnect controls each session, with watchdogs. Voice cleaning uses RNNoise through the NDK.
- Audio is sent in these chunk sizes: OpenAI 200 ms, Gemini 100 ms, Palabra 320 ms.
- API keys come only from environment variables (CLI) or are entered in the app, where they are encrypted with an Android Keystore key. Keys are redacted from event logs.

## Results

Connection timing, all values in ms:

| Measurement | OpenAI | Gemini | Palabra |
|---|---|---|---|
| CLI handshake, connect / ready (no audio sent) | 1511 / 1785 | 130 / 504 | 500 / 1958 |
| Phone, first connect without / with pre-warm (median of 5) | 576 / 508 | 132 / 52 | 63 / 62 |
| Emulator, first connect without / with pre-warm (median of 5) | 1023 / 471 | 565 / 39 | 620 / 56 |

Listed prices as recorded in the project notes (not measured): OpenAI $0.034/min, Gemini about $0.0368/min on a paid key (free tier available; free-tier data is used by the provider to improve its products), Palabra $0.04/min, Azure S1 $2.50 per audio hour (F0 free tier: 5 audio hours per month).

Other measurements:

- RNNoise voice cleaning adds about 21 ms of delay. On the phone it uses about 6 % of real time (p99 at most 727 µs per 10 ms frame).
- Catch-up playback at 1.15× clears a 3 s burst backlog to under 150 ms in 2480 ms, against 2855 ms in the comparison case (unit test).
- Emulator stress test with 200 starts: no session reached "live" without a confirmed service session; the slowest start-to-text time was 9.2 s.

## Status and limitations

- Not yet built: the planned corpus benchmark (clips with reference transcripts, noisy and fast speech, WER/chrF++/COMET scoring, blind human rating). No translation-quality numbers exist yet.
- Of 87 planned on-phone checks, 7 passed on the phone, 1 failed and was fixed, 34 have not been run, 42 have only been checked on the emulator or in unit tests, and 3 are partial or installed only.
- Azure has not been tested against a live resource.
- The privacy policy is not hosted yet.
- Open security items: a QR replay window, and exported files readable by other apps.

## Licence

Third-party components keep their own licences: RNNoise (BSD-3-Clause), Oboe, ZXing and CameraX (Apache-2.0), and the Microsoft Speech SDK (proprietary, with redistribution conditions). The test clips are LibriVox recordings, public domain in the USA (status elsewhere to be checked). Use of the cloud services is subject to each provider's terms.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
