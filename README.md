# Guests and faces: threshold tuner

Helps you pick a match threshold for the guests from your own photos instead of guessing.

Work in progress. Things move around between releases.

## Recipes

### 1. Run it

1. `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Deploy to a phone, not an emulator.
5. Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.80 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own guest flow

Guests confirm they are the person on the booking at a lobby tablet before a key is issued. Change the strings and the decision callback; the engine calls stay the same. Guests are often tired and in travel clothes with phones in hand; give them a retry before you send them to the desk.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
