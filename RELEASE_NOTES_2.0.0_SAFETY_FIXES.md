# YumEdit 2.0.0 Safety Fixes

## Fixed

1. The home-screen dictation repair no longer restores every key recorded by the spoof operation. It restores only the recorded `AudioProduct` value when the selected strategy allows Audio restoration. Current ProductType, board/CPU identity, regulatory model, sales country/region, and all unrelated `CacheExtra` values are preserved.
2. The older-device second-stage completion no longer replaces the entire current `CacheExtra` dictionary with a historical experiment snapshot after selectively restoring hardware identity. It now keeps the explicit identity-field restoration and preserves the currently selected sales region, AI/Siri fields, and unrelated settings.

## Validation

- All Swift source files passed `swiftc -frontend -parse` syntax parsing in the available environment.
- This environment does not include Xcode / `xcodebuild`, an Apple iOS SDK, or signing assets. An IPA build and on-device validation were therefore not performed.
- The actual effect on Dictation and cellular service must be verified on a test device. The patch narrows write scope; it does not claim to prove an Apple system behavior.
