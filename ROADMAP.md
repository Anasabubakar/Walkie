# Walkie contributor roadmap

Make it easier for a crew to set up a channel and recover from interruptions at a venue. These are open work proposals. Check the linked issue for current status before starting.

## Beginner

- [Create a one-page sound check for event volunteers](https://github.com/Anasabubakar/Walkie/issues/1) · [docs/08_Venue_Pilot_Runbook.md](docs/08_Venue_Pilot_Runbook.md)
- [Document a local Wi-Fi connection checklist](https://github.com/Anasabubakar/Walkie/issues/2) · [docs/PILOT_VERIFICATION_CHECKLIST.md](docs/PILOT_VERIFICATION_CHECKLIST.md)
- [Add a blank field test results sheet](https://github.com/Anasabubakar/Walkie/issues/3) · [docs/07_QA_and_Release_Gates.md](docs/07_QA_and_Release_Gates.md)
- [Explain the difference between a channel and the talk floor](https://github.com/Anasabubakar/Walkie/issues/4) · [docs/README.md](docs/README.md)

## Intermediate

- [Test releasing talk twice](https://github.com/Anasabubakar/Walkie/issues/5) · [__tests__/FloorStateMachine.test.ts](__tests__/FloorStateMachine.test.ts)
- [Test frames split across input chunks](https://github.com/Anasabubakar/Walkie/issues/6) · [__tests__/ProtocolFraming.test.ts](__tests__/ProtocolFraming.test.ts)
- [Check Android talk button accessibility labels](https://github.com/Anasabubakar/Walkie/issues/7) · [src/components](src/components)
- [Cover rapid channel changes in the service](https://github.com/Anasabubakar/Walkie/issues/8) · [__tests__/WalkieService.test.ts](__tests__/WalkieService.test.ts)

## Advanced

- [Test host disconnect during an active transmission](https://github.com/Anasabubakar/Walkie/issues/9) · [__tests__/WalkieService.test.ts](__tests__/WalkieService.test.ts)
- [Build a repeatable Rust relay timing benchmark](https://github.com/Anasabubakar/Walkie/issues/10) · [rust/walkie-core](rust/walkie-core)

## How changes ship

The Android workflow tests TypeScript and Rust, builds a debug pilot APK and prepares a draft on a version tag. Verify on real devices before publishing.

[Contributing](CONTRIBUTING.md) · [Release history](https://github.com/Anasabubakar/Walkie/releases) · [Current work](https://github.com/Anasabubakar/Walkie/issues)
