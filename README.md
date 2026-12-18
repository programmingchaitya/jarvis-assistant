# JARVIS Starter — phone-only, free-first

This is a small installable web-app prototype (PWA), not yet a native Android APK or a system-level assistant.

## Run it on your Nothing Phone
1. Extract this ZIP on your phone.
2. Upload the `JARVIS_Starter` folder to a static hosting service that offers a free HTTPS site, or use a local web server app.
3. Open the HTTPS site in Chrome.
4. Use Chrome's menu > Add to Home screen / Install app.
5. Allow microphone access when prompted.

A static host may require creating an account. Do not share passwords or OTPs with anyone.

## Current features
- Futuristic JARVIS interface.
- Push-to-talk voice input using browser speech recognition where supported.
- Spoken responses using device/browser text-to-speech.
- English (India), Hindi and Gujarati language selection.
- Basic local commands: greeting, time, date, help, opening Google/YouTube/Maps.
- Notes stored in this browser's local storage.

## Important limits
- No wake word / always-listening.
- No access to Android settings, messages, calls, contacts or arbitrary apps.
- Opening external websites depends on browser permissions and behavior.
- Speech recognition may use an online service and language availability varies.
- The app does not connect to an LLM yet; unknown questions receive a basic fallback response.
- Voice selection tries to find a male-sounding installed voice, but the phone controls available voices.
- Notes are local to this browser profile. Clearing browser data may erase them.

## Privacy and safety
Do not place API keys, passwords or personal credentials in this frontend. If adding an AI API later, use a protected backend or a local model. Review microphone permissions and only enable features you understand.
