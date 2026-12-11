# React Native example: keyless car unlock

Unlocks a shared car for the person who booked it. This is the React Native version, written in TypeScript.

Driver scans at the car, the unlock service gets a yes or no, and the booking is logged.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Things to know

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Fixes and questions are welcome. Open an issue if something breaks.
