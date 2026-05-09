# Mobile Overlay

> Apply ทับ squad-template เมื่อ project type = `mobile`

## UX-specific guidance

- **Platform parity** decision ก่อน: iOS-only / Android-only / both
- **Design language**:
  - iOS → Apple HIG (Human Interface Guidelines)
  - Android → Material Design 3
  - Cross-platform → ใช้ neutral pattern + adapt component สำคัญ
- **Touch target** ≥ 44pt (iOS) / 48dp (Android)
- **Gesture** ระบุ: swipe, long-press, pinch — และ fallback ที่ไม่ใช้ gesture
- **Orientation** ระบุ: portrait-only / both
- **Offline mode** spec: cached / queued / blocked
- **Notification** spec: permission flow + payload

## Architecture defaults (suggest)

| Area | Common choice | When |
|--|--|--|
| Framework | React Native / Expo / Flutter / Native (Swift+Kotlin) | — |
| State | Redux Toolkit / Zustand / Riverpod | — |
| Navigation | React Navigation / GoRouter | — |
| Storage | AsyncStorage / SQLite / Realm / MMKV | — |
| Networking | RTK Query / TanStack Query / Dio | — |
| Crash | Sentry / Crashlytics | — |
| Analytics | Amplitude / Mixpanel / Firebase | — |
| Push | FCM (Android) + APNs (iOS) — Expo / OneSignal abstract | — |

ทั้งหมดเป็น suggestion — Architect ตัดสินใจผ่าน ADR

## QA-specific

- Device matrix: top 3 device per OS version (อ้าง analytics ของ user หรือ market share)
- Test on real device อย่างน้อย 1 รอบก่อน release
- a11y: VoiceOver (iOS) + TalkBack (Android) test
- Performance: cold start < 3s, frame rate ≥ 60fps

## Security-specific

- **Secret in app:** ห้ามฝัง — ดึงจาก server หลัง login
- **Cert pinning:** สำหรับ API critical (financial, health)
- **Local storage:** sensitive data ใส่ Keychain (iOS) / Keystore (Android), ไม่ใช่ AsyncStorage plain
- **Deep link:** validate scheme + payload
- **Jailbreak/Root detection:** สำหรับ app financial / enterprise
- **Code obfuscation:** ProGuard (Android) + Swift opt
- **Privacy manifest** (iOS 17+): declare data type collected
- **Permission**: request เฉพาะที่จำเป็น + อธิบายเหตุผล (purpose string)

## Store Compliance

- **iOS App Store**:
  - Privacy nutrition label
  - Sign in with Apple (ถ้ามี social login อื่น)
  - In-app purchase ผ่าน Apple (digital goods)
- **Google Play**:
  - Data safety form
  - Target API level latest

## Deployment / Release

- **OTA update**: CodePush / EAS Update — สำหรับ JS-only change
- **Native release**: cycle 1-2 สัปดาห์ (review time)
- **Beta**: TestFlight (iOS) + Internal Testing (Android)
- **Phased rollout**: 1% → 10% → 50% → 100%
