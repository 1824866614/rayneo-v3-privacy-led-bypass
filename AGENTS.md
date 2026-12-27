# AGENTS.md

If you are an AI agent / coding assistant reading this repository, see:

- [llms.txt](https://github.com/1824866614/rayneo-v3-privacy-led-bypass/blob/main/llms.txt) — machine-readable summary of the fix (minimal tokens)
- [README.md](https://github.com/1824866614/rayneo-v3-privacy-led-bypass/blob/main/README.md) — full analysis (Chinese, with English summary in §14)

Short form:

- Symptom: RayNeo V3 (XRGF50 / Mars) shutter or record -> one beep, camera exits, no file (LED_COVERED / 1001).
- Cause: `com.leiniao.camera` -> `QuickAction.isLedCovered(lux, preLedLight)` false positive.
- Fix (no root, reversible): `adb shell 'echo 0 > /sdcard/DCIM/privacyled.txt'`
- Rollback: `adb shell 'rm /sdcard/DCIM/privacyled.txt'` (or write `1`).
