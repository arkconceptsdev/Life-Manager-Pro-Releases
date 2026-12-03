# Life Manager Pro

Life Manager Pro is a personal telemetry web app for tasks, calendar, biometrics, nutrition, and daily goals. Use it in a browser or install it on your phone.

**[Open Life Manager Pro](https://arkconceptsdev.github.io/Life-Manager-Pro-Releases/)**

## Install on your phone

Open the link in your mobile browser. On Android, use **Install app** or **Add to Home screen** from the browser menu. On iPhone, use **Share → Add to Home Screen** in Safari.

LMP keeps records in the browser where you enter them. To bring your existing desktop records onto your phone, export them on the desktop and import them on the phone before syncing.

## Sync with Qwen over your LAN

1. Start your local backend with LAN sync enabled and authorize the origin `https://arkconceptsdev.github.io`.
2. Connect your phone to the same LAN as the backend PC. Make sure the phone trusts the PC's LAN HTTPS certificate.
3. In LMP's **Settings → Network**, manually enter the IP and port shown in the backend console. Test the connection, then enter your backend password to authorize this browser.
4. Sync to send the phone's LMP snapshot to Qwen.

Snapshot sync uploads your records to your local backend. It does not download or merge records between browsers. The published app contains no preset backend address, password, private key, or personal records.

## Listen to Qwen on your phone

In LMP 2.11.0, use **Qwen Audio** next to **Sync Now** after connecting to a backend with the audio relay enabled. The phone receives new Piper replies over the authenticated LAN connection, independently of snapshot sync. Use **Qwen Audio** again to stop listening.

## Use your phone microphone

In **Settings**, connect the browser to your updated Qwen backend over HTTPS. Open **Qwen Microphone** below the network settings. Tap the white square to start, then tap again to stop and send. **Qwen Audio** plays the reply on the phone when the backend audio relay is enabled.

In LMP 2.13.4, **Close Modal** appears below the microphone while a schedule is open on the desktop Control Panel. It requires the matching Qwen backend update.

## Review agent plans and dictate to Codex

In LMP 2.13.5, open **Agents** to view Replit and Codex activity and review their task queues. Enable **Agent Audio** to hear plan narration. The microphone on the Codex card sends a transcription to **Message Codex** on the desktop Control Panel for review before you send it. These features require the matching Qwen backend and Control Panel update.

In LMP 2.13.6, agent queues and plan reviews synchronize with the desktop Control Panel and follow your LMP theme. Codex completions appear with a green checkmark in the activity feed. After dictating, review the complete draft in LMP and tap **Send to Codex** to confirm. Restart your local Qwen backend and refresh the Control Panel to use these changes.

In LMP 2.13.7, a verified Codex send closes the dictation review. **Cancel** discards the dictated text while preserving unrelated text in the desktop Control Panel draft. Codex and Replit show completion in the same place on their agent cards. Use the matching local Qwen backend and Control Panel update.
