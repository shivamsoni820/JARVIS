# JARVIS 0.3 • Android hybrid beta

[Download the signed ARM64 APK](https://raw.githubusercontent.com/shivamsoni820/JARVIS/main/Jarvis-0.3.apk)

1. Try **Test voice** before training. Check media volume and the Bluetooth output if the bundled greeting is silent.
2. Tap **Train** and say Jarvis when prompted. Pause two seconds between words. Once Listening appears, say Jarvis again. Try time or battery after the greeting on Android 12+ with on-device speech recognition. Stop the 10-minute test from the notification. The microphone stays active during this test. The display stays locked. Sound matching does not authenticate a person.
3. **AI setup** lets you add a session-only Gemini key for online prompts. Use a project without billing. Google free-tier limits and data terms apply. Never share a key here.
4. For local answers download [Gemma 3 1B](https://huggingface.co/litert-community/Gemma3-1B-IT) after accepting the model terms. Import gemma3-1b-it-int4.task (554661243 bytes). Use Ask AI and select Offline. A failed Gemini request can fall back to the imported model. Local inference needs sufficient free memory.
5. The keyboard supports battery, time, date, calculator, alarm, tasks and notes without either AI provider. The optional morning greeting requires an active session and first unlock between 5 AM and noon.

This build has not been validated on physical hardware. Notes and tasks remain in app storage. Do not use for sensitive data. Speech packs and audio routing vary by device.

SHA-256 `b3987c8da7a8f0d4aff280dff538de1b2c7570b27d2a7916270877af4d4b2181`
