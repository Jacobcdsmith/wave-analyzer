# Security

## Scope and threat model

Wave Analyzer (OmniWave) is an Android app (Kotlin, Jetpack Compose) that
captures microphone audio in real time, runs FFT analysis on-device, renders
visualizations, can connect to an RTL-SDR source over TCP (`rtl_tcp`), and
can send spectrum data to Google Gemini for AI signal classification.

The sensitive surfaces are therefore:

- **Microphone audio.** Audio capture is the app's input. Know when it is
  running, and grant the microphone permission only if you want live
  analysis; the on-device tone generator works without it.
- **Network egress.** The Gemini classification feature sends spectrum data
  to Google's API using an API key you configure. Do not ship or share a
  build containing your personal key, and treat anything sent to a
  third-party API as leaving your device.
- **RTL-SDR remote.** The `rtl_tcp` connection is a plain TCP socket to a
  host you specify. Only connect to servers you own or trust, on networks
  you control.

## Reporting a concern

Open a GitHub issue describing the affected file/feature and the behavior,
with no API keys, recordings, or personal data attached. If a public issue
is the wrong place for the details, open a minimal issue ("security report,
details on request") and the maintainer will arrange a private channel.

## Supported versions

Small project, no formal support matrix: fixes land on `master`; build from
a current checkout.
