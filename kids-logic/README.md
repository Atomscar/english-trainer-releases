# Лаборатория загадок — OTA channel

Kids logic app (`com.zagadki.kids`) OTA manifest: `kids-logic/latest.json`.
Releases are tagged `kids-vX.Y.Z` in this repository; `incoming/*.apk.b64`
staging copies are decoded, SHA-256-verified and published by the
`kids-logic-release` workflow (never overwrites a published asset).
No source, signing key, secrets or child data here.
Install v0.1.0 manually once; it finds v0.1.1 via OTA (parent section).
