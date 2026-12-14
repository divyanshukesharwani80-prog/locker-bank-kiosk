# Recipients and faces: kiosk mode

A full-screen kiosk for the locker bank that resets itself after every recipient and has an operator fallback.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- **SDK:** `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- **Licence:** Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- **Build:** Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- **Device:** Plug in an arm64 phone and run the `app` configuration.
- **Try it:** Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Questions

### What if the recipient changes their appearance?

They fall back to the code. Do not loosen the threshold for the sake of a beard.

### Can it run unattended?

Yes, but plan for a remote way to restart it. A kiosk that wedges at 2am is worse than none.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Work in progress. Things move around between releases.

## Files

- `App.kt`
- `FaceSdk.kt`
- `KioskController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
