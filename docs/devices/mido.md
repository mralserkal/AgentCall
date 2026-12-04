# Xiaomi Redmi Note 4 (`mido` / Qualcomm `msm8953`)

## Current status

**Support level: Diagnostic-only. No injection verified.**

This is a diagnostic-only port for the Xiaomi Redmi Note 4. It follows the DEVICE_PORTING.md fail-closed process: the profile is recognized and exposes read-only diagnostics, but no destructive mixer writes or unverified HAL parameters are enabled.

## Qualified tuple

- Device: Xiaomi Redmi Note 4
- Device codename: `mido`
- Board/platform: Qualcomm `msm8953` (Snapdragon 625)
- Android: API 35 / Android 15 (LineageOS 22.1 custom build)
- Build fingerprint: `xiaomi/mido/mido:7.0/NRD90M/V11.0.2.0.NCFMIXM:user/release-keys`
- Magisk: 30.7
- SELinux: Enforcing
- Android package: `com.callagent.gateway` (when installed)

## Objective qualification result

**NOT RUN** — No RX/TX qualification has been performed yet.

## Implementation seams

- Identity selection: `DeviceSelector.ProfileId.MSM8953_MIDO`
- Profile factory: `DeviceProfile.msm8953Mido()`
- Selector and fail-closed tests: `DeviceSelectorTest` (mido test cases)
- Shared transport: `protocol/g2-v1.properties`

## Known limitations / NOT RUN

The exact tuple is **not qualified** until all of these pass:

- RX qualification with objective PCM metrics
- TX qualification with remote intelligibility confirmation
- Repeated real calls without reboot
- One-hour physical full-duplex call/soak
- USB interruption and reconnect during call
- Android app and Linux daemon process death
- Screen-off/Doze behavior
- Bounded latency, jitter, frame-loss, thermal, memory, descriptor, and queue measurements
- Production signing and privilege audit
- Clean install, upgrade, uninstall, and rollback qualification

## Port maintenance rule

Changes to generic Qualcomm selection, audio setup/restore, G2 framing, connection teardown, mandatory recording, or Android role/Telecom behavior must run the complete automated verifier and preserve this exact profile's focused tests. Any new physical support claim needs a separate dated evidence report for its exact device/firmware tuple.