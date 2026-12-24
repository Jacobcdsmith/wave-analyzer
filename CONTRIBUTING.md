# Contributing

Small, single-maintainer Android project. Small, evidenced changes land
fastest.

## Setup

- Android Studio / Gradle wrapper in-repo (`./gradlew`); Kotlin 2.0+,
  Android API 26+ (see README badges and `build.gradle.kts`).
- Create the local environment files the README's Setup section describes
  (SDK path, Gemini API key). Never commit a real API key, `local.properties`,
  or a signed build artifact.

## Making a change

- One coherent change per pull request: what it does, why, and how you
  verified it (emulator/device model + Android version, or plainly
  "build-only, not run on a device").
- Visualization changes: modes are defined by the `VisualMode` enum
  (`app/src/main/java/com/example/VisualMode.kt`), rendered by composables
  in `ui/visualizations/Visualizations.kt`, and selected/rendered in
  `screens/MonitorScreen.kt`. Adding a mode means touching all three, and
  updating the mode count/list in the README in the same PR so the docs
  never drift from the enum again.
- DSP changes (`dsp/SpectrumProcessor`, `dsp/FFT`): state the math change
  and how you checked it (tone generator self-test, known signal, unit
  test). "Looks right on the waterfall" is not verification.
- Screenshots for UI changes, with no API keys or personal data in frame.
- Keep claims in the README tied to code. If your change alters a count, a
  feature, or a requirement, update the README in the same PR.

## Reporting bugs

Open an issue with: device/emulator, Android version, app build/commit,
steps to reproduce, what happened vs. expected, and logcat excerpts with
keys and personal data removed.

## License

MIT (see `LICENSE`). By contributing you agree your contribution is
licensed under the same terms.
