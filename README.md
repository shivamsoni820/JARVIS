# JARVIS 0.4 • Android hybrid beta

[Download the signed ARM64 APK](https://raw.githubusercontent.com/shivamsoni820/JARVIS/main/Jarvis-0.4.apk)

1. Try **Test voice** before training. Check media volume and the Bluetooth output if the bundled greeting is silent.
2. Follow the training prompts. Say Jarvis three times, Time twice and Battery twice. Pause two seconds between samples. When Listening appears, say Jarvis, wait for Yes BOSS and a beep, then say only Time or Battery. Both commands use sound patterns and local audio assets. They do not require Android speech recognition. General dictation still needs device support. The microphone session lasts up to 10 minutes, including while locked. Anyone can trigger these replies. Stop from the notification. Patterns stay in memory until the app process exits.
3. **AI setup** lets you add a session-only Gemini key for online prompts. Use a project without billing. Google free-tier limits and data terms apply. Never share a key here.
4. For local answers download [Gemma 3 1B](https://huggingface.co/litert-community/Gemma3-1B-IT) after accepting the model terms. Import gemma3-1b-it-int4.task (554661243 bytes). Use Ask AI and select Offline. A failed Gemini request can fall back to the imported model. Local inference needs sufficient free memory.
5. The keyboard supports battery, time, date, calculator, alarm, tasks and notes without either AI provider. The optional morning greeting requires an active session and first unlock between 5 AM and noon.

This build has not been validated on physical hardware. Notes and tasks remain in app storage. Do not use for sensitive data. Speech packs and audio routing vary by device.

SHA-256 `3e206fd2678dfb7279cecb98069daed31c07fd0d636fc3e5e0cfd0d0e22ce4b5`
