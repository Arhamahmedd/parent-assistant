# Parent assistant: Day 1 starter

Voice note in on WhatsApp, Saaras transcribes it, Bulbul answers in voice. Day 1 only proves the loop; the task router, consent and reminders come on Days 2 and 3.

```
WhatsApp voice note -> webhook -> Saaras (STT) -> echo text -> Bulbul (TTS, WAV) -> ffmpeg (mono OGG/Opus) -> WhatsApp voice reply
```

## Setup (Windows: do all of this inside WSL2 Ubuntu)

```bash
sudo apt install ffmpeg python3-venv
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then fill it in
python -m pytest -q         # 19 tests, mocked HTTP, should all pass
```

## Gate 1: the voice pipeline, no WhatsApp

1. Put your `SARVAM_API_KEY` in `.env` (dashboard.sarvam.ai).
2. Record 10 voice notes on your phone, send them to yourself, save them in `notes/` (see the list below).
3. `python scripts/pipeline_test.py notes/*`
4. Listen to `out/*.reply.ogg`. Open `out/results.csv` and mark each transcript y/n.

Gate 1 passes when you can say what the transcript accuracy is on medicine names and Hinglish, and the replies sound acceptable.

 
## Gate 2: WhatsApp echo

1. developers.facebook.com: create an app (type Business), add the WhatsApp product. The API Setup page gives a free test number, a Phone number ID and a temporary access token (it expires, roughly daily).
2. Add your phone, and up to 4 others, as recipients; each confirms a code. Send the `hello_world` template once.
3. Fill `.env`: `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN` (any long random string), `WHATSAPP_APP_SECRET` (App settings, Basic), and `ALLOWED_NUMBERS` (your numbers, digits only).
4. `uvicorn app.main:app --port 8000`
5. Expose it: `cloudflared tunnel --url http://localhost:8000` (or `ngrok http 8000`).
6. In Meta's WhatsApp Configuration: callback URL `https://<your-tunnel>/webhook`, the verify token from `.env`, then subscribe to the `messages` field.
7. From an allowed phone, send a voice note to the test number. You should get a voice note back. The server log prints per-step timings.

Menu names in Meta's dashboard change; follow the intent if a label differs.

## If it breaks

| Symptom | Likely cause |
| --- | --- |
| Saaras returns 422 | Check `STT_MODEL`, `STT_MODE`, `STT_LANGUAGE` against docs.sarvam.ai; try `CONVERT_INPUT=1` |
| Bulbul returns 422 | Field names or speaker name changed; check the text-to-speech reference. Speakers are lowercase |
| Reply arrives as a file, not a voice note | The audio is not mono OGG/Opus, or `voice: true` was lost. Run `ffprobe` on `out/*.ogg` |
| Meta rejects the media upload | Check `OPUS_MIME` in `app/whatsapp.py` |
| Meta never calls the webhook | Tunnel URL changed, `messages` not subscribed, or the sender is not a verified recipient |
| 403 on every POST | `WHATSAPP_APP_SECRET` is wrong (or temporarily leave it empty to confirm) |
| Graph API returns an auth error | Temporary token expired; make a system-user token |
| No reply to a message sent a day later | Outside the 24-hour window, only approved templates can be sent |

## What is and is not verified

Verified here: the code's logic, with mocked HTTP (19 tests), and the webhook handshake and signature checks against a running server.
Not verified, because I could not reach the live APIs: real Saaras and Bulbul calls, whether Saaras accepts WhatsApp's raw ogg/opus (it lists OGG and OPUS), whether `language_code=unknown` works with `saaras:v3` + `codemix`, and whether Meta accepts the `audio/ogg; codecs=opus` upload type.

Limits to know: Sarvam's REST speech-to-text is meant for audio under about 30 seconds. WhatsApp only allows free-form replies within 24 hours of the user's last message.
