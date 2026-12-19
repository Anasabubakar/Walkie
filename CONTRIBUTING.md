# Contributing to Walkie

## Start here

Make it easier for a crew to set up a channel and recover from interruptions at a venue. [Pick a task](ROADMAP.md) and leave a short comment describing your approach. [@Anasabubakar](https://github.com/Anasabubakar) maintains this repository, reviews proposals and handles releases. For a larger change, agree on scope in an issue before writing code.

Fork [Walkie](https://github.com/Anasabubakar/Walkie), clone your fork and create a branch from the latest `main`. Open a focused pull request against `Anasabubakar/Walkie:main`. Include the issue number, what changed, test results and any checks you couldn't run. Documentation changes can be verified by following the instructions and checking the links.

Use a test channel. Leave out voices, real venue names, Wi-Fi credentials, pairing details and device IDs. Follow [SECURITY.md](SECURITY.md) for private reports.

## Local checks

Use Node 22, npm and stable Rust. The checks above need no Android hardware. For an APK, follow [Building from source](README.md#-building-from-source). Test voice on two physical Android phones and distinguish emulator results from field observations.

```sh
npm ci
npx tsc --noEmit
npm test -- --runInBand
cargo test --manifest-path rust/walkie-core/Cargo.toml
```

## Review

Use a small reproducible example. For a fix, show what failed before and what passes now. Include the android version, handset model, host or participant role and audio route where relevant. For UI changes, describe keyboard or assistive technology behavior. Address review comments on the same branch and wait for CI before merging.

[Community expectations](CODE_OF_CONDUCT.md) · [Release process](ROADMAP.md#how-changes-ship)
