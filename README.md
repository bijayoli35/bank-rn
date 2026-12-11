# Account opening check, React Native version

Adds a face match and liveness step to a bank account opening flow. This is the React Native version, written in TypeScript.

Runs after the document upload. The compliance team gets the score and the liveness verdict.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
