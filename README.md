# JARVIS 0.8 • Android hybrid beta

[Download the signed ARM64 APK](https://raw.githubusercontent.com/shivamsoni820/JARVIS/main/Jarvis-0.8.apk)

## Screen-off listening

Tap the top wake button, choose 10 or 60 minutes and wait for Wake ON before locking. More sensitive may trigger by mistake. The notification has a Stop button. Opening Talk stops wake listening. Return Home to restart.

## Calls and WhatsApp

Unlock your phone and choose Talk → Call or WhatsApp. Try “Hari ko call karo” or “WhatsApp Hari: See you at five”. Select a phone number from contacts or type one. You can save an optional local shortcut for that name. Check the number and message before opening the dialer or WhatsApp. The final call or send is manual. For WhatsApp, Indian mobile numbers default to +91. Enter an explicit country code for other regions. This feature has not been tested on a physical phone.

## Talk mode

Choose Talk, Hindi or Indian English, then download that Vosk speech pack. Ask a question by typing or tap Start conversation. While this screen stays open, the microphone listens again after a spoken reply. Say stop or बस, tap Stop or leave the screen to pause. Install an offline Android TTS voice for spoken replies. Voice choice and code switching accuracy vary.

Local greetings, time and battery need no AI account. Use Home → AI setup for Gemma or Gemini. Online is opt-in and shares the question and up to four recent exchanges with Google. Memory is a local, editable note, never automatically shared. Switching modes clears the chat. The separate timed wake mode still supports only Time and Battery.

## Wake test and model setup

1. Try **Test voice** before training. Check media volume and the Bluetooth output if the bundled greeting is silent.
2. Wait one second with only room noise, then follow the prompts. The app estimates background noise in 16 bands. Loud conversation can still mask your voice. Say Jarvis three times, Time twice and Battery twice. Pause two seconds between samples. When Wake ON appears, say Jarvis, wait for Yes BOSS and a beep, then say only Time or Battery. Both commands use sound patterns and local audio assets. They do not require Android speech recognition. General dictation still needs device support. The microphone session lasts 10 or 60 minutes, including while locked. Anyone can trigger these replies. Stop from the notification. Patterns stay in memory until the app process exits.
3. **AI setup** lets you add a session-only Gemini key for online prompts. Use a project without billing. Google free-tier limits and data terms apply. Never share a key here.
4. For local answers download [Gemma 3 1B](https://huggingface.co/litert-community/Gemma3-1B-IT) after accepting the model terms. Import gemma3-1b-it-int4.task (554661243 bytes). Use Ask AI and select Offline. A failed Gemini request can fall back to the imported model. Local inference needs sufficient free memory.
5. The keyboard supports battery, time, date, calculator, alarm, tasks and notes without either AI provider. The optional morning greeting requires an active session and first unlock between 5 AM and noon.

This build has not been validated on physical hardware. Notes and tasks remain in app storage. Do not use for sensitive data. Speech packs and audio routing vary by device.

SHA-256 `daa780480d72f6b53a0d9eb13a9f2b8b30894a365a8d6e89be1601b427e95b35`
