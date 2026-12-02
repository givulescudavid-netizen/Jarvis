# J.A.R.V.I.S.

My personal Iron Man–style voice assistant.

**Open it:** https://givulescudavid-netizen.github.io/Jarvis/ (Chrome or Edge), click **Initialize**, then just say **"Jarvis"**.

- Talks back, keeps a conversation going until you say "that's all"
- Reads Gmail, Google Calendar and Drive; drafts emails and books meetings **only after you say yes**
- Searches the web, remembers things about you, gives you a morning briefing
- Settings (⚙): API key, Google connection, voice, "About you", memory, **Report a problem**

Your API key and Google access are stored only in your own browser, never in this code.

## On your phone
Open the same link on your phone and add it to your home screen: **iPhone** Safari → Share → *Add to Home Screen*; **Android** Chrome → *Install*. Then open ⚙ on the phone, paste your API key and Connect Google (each device keeps its own settings). Full steps in ⚙ → *Jarvis on your phone*.

## Something broken or missing?
Say **"Jarvis, log a bug: …"** or open ⚙ → **Report a problem** → **Send to GitHub**.
A Claude session reviews reports every week and proposes fixes as pull requests for approval.

## One-time setup
1. **Anthropic API key** from console.anthropic.com → paste in ⚙.
2. **Google**: in Google Cloud, your OAuth client's *Authorized JavaScript origins* must include
   `https://givulescudavid-netizen.github.io` (and `http://localhost:8000` if you use the local launcher).
   Then ⚙ → **Connect Google** and tick every box.

## Finance setup (optional)
- **DCFs:** put your DCF template in Google Sheets, enable the **Google Sheets API** in your Google Cloud project, then ⚙ → Connect Google again (tick every box). Say "Jarvis, let's do a DCF on Nvidia".
- **Markets:** free key from finnhub.io → ⚙ → Markets. Then "Jarvis, watch Nvidia and tell me if it drops below 110".

For developers / Claude sessions: see `CLAUDE.md`.
