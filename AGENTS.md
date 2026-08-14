# RimeConfigurator

Native macOS SwiftUI application for configuring the Squirrel RIME input method without hand-editing YAML.

## Read first

- `README.md`

## Toolchain and verification

- Package manager: Swift Package Manager
- Test: `swift test`
- Build: `swift build`

Running the app can write to the user's RIME configuration and trigger redeployment; use unit tests by default and touch the live configuration only with explicit authorization.
