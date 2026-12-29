---
name: cockroach-whatsapp-story-reels
description: Cockroach WhatsApp Story Reels — original Urdu/Roman Urdu WhatsApp-chat scam/funny story videos (dark table background, chat screenshots, money counter, Roman Urdu captions, dramatic male narrator, voice-note twist, end question). Use when user asks for WhatsApp story video, chat story reel, faradi/baba/scam story video, or says es style ki video bnao referencing this format.
---

# Cockroach WhatsApp Story Reels

Original skill by Cockroach Cyber. Style reference only: a watched reference video
(3m20s, WhatsApp chat scam story) — never copy its story, script, characters,
names, amounts sequence, or captions. Every video = new original story.

## Format Spec (locked)

- Vertical 1080x1920, 30fps, H.264 + AAC, target 2:30–3:30 minutes.
  Short version allowed 60–90s only if user asks.
- Background: dark wooden table / dark desk texture, slightly blurred,
  vignette. Same background whole video (continuity), subtle slow zoom
  100% -> 104% over full duration, no cuts in background.
- Center: WhatsApp chat screenshot card (rounded corners, drop shadow),
  occupies ~78% width, ~55% height. Chat scrolls/reveals message by message
  in sync with narration.
- Top-right: PAISA COUNTER pill (black pill, white/yellow text):
  `HISAB: -Rs 1,500` red when money lost, `+Rs 3,500` green when money gained,
  updates with a pop/scale animation + cash-register SFX each change.
- Top-left: small label chips when needed, yellow bg black text or red bg
  white text, ALL CAPS Roman Urdu, e.g. `FARADI KA JHOOT`, `NAKLI TASVEER`,
  `AB TWIST AYEGA`. One chip at a time, pop in, hold 2–3s.
- Bottom: Roman Urdu captions, 1–2 lines, bold white with black outline/
  shadow, key words (amounts, twist words) in yellow. Caption = exact spoken
  line, synced word-group by word-group.
- Character images (optional, AI-generated original): small circular/rounded
  portrait cards left/right of chat when a character is introduced.
  Never real people's photos, never reference-video characters.
- End card (last 5–8s): big question in Roman Urdu + `HAAN / NAHI`
  two buttons + `Comments mein batao`. Channel name small at bottom.

## Intake (ask only what's missing, one message)

1. Topic/niche: faradi baba, online shopping fraud, job scam, loan app,
   parcel scam, rishta fraud, crypto fraud, lottery, etc. If user says
   "apni marzi se" pick a fresh scam type not used in last 5 videos.
2. Length: full 3 min (default) or short 60–90s.
3. Ending type: narrator phansa deta hai (twist, default), police pakadti
   hai, paisa wapas milta hai, ya sabak (lesson) ending.
4. Any exact names/amounts user wants included. Default: invent original
   desi names, realistic amounts (Rs 500 – Rs 2,00,000 range, round numbers).

Do not ask about theme/colors/UI — format above is locked unless user
explicitly changes it.

## Story Structure (7 beats, timings for 3:00)

1. HOOK (0:00–0:08): Shocking first line, amount + danger.
   Pattern: "Sirf [amount] se shuru hua tha, aur aakhir mein [bigger amount]
   ka chakkar par gaya." Chat card shows first suspicious message.
2. SETUP (0:08–0:40): Victim/narrator intro, problem, first contact.
   Faradi ka pehla message, free offer. Counter: `HISAB: Rs 0`.
3. PEHLA JHOOT / PEHLI PAYMENT (0:40–1:15): Free cheez paid ho jati hai.
   Choti amount jati hai. Counter red `-Rs X`. Label chip: `FREE KA JHASA`.
4. ESCALATION (1:15–2:00): Faradi bari rakam/lalach dikhata hai
   (parcel, hadiya, inaam, double paisa). Ek aur fee mangta hai.
   Narrator ko shak hota hai. Chips: `LALACH`, `SHAK HO GAYA`.
5. TWIST (2:00–2:35): Narrator ulta jaal bichata hai / sach pakadta hai.
   Counter palat-ta hai green. Chip: `AB TWIST AYEGA` then `HISAB BARABAR`.
   Ye beat video ka sab se mazboot hissa hai — pause + drum SFX before reveal.
6. VOICE NOTE / FINAL DHAMAKA (2:35–2:50): Faradi ki gussay wali voice note
   chat mein chalti hai (neeli voice-note patti, waveform animation).
   Alag voice, unchi pitch, tez. Narrator has ke comment karta hai.
7. END QUESTION (2:50–3:00): Sawal + HAAN/NAHI + comments CTA.
   Pattern: "Kya aap ke sath kabhi online [scam type] hua hai?"

Rules:
- Har 15–20 second mein ek naya message, amount, ya twist-info. Kahani
  kabhi ruke nahi.
- Amounts hamesha counter se match karein. Script likhte waqt counter
  table banao: time, amount change, running total.
- Comedy narrator ke comments mein hai, victim ka mazak nahi urana.
  Sabak halka sa, lecture nahi.
- Koi asli number, asli naam, asli account detail nahi. Numbers hamesha
  nakli format `03XX-XXXXXXX`. Payment screenshots par bhi nakli details.
- Faradi ke tareeqay itne detail mein na batao ke koi copy kar sake —
  sirf kahani jitna, step-by-step fraud guide kabhi nahi.

## Script Writing

- Language: spoken Urdu, written in Roman Urdu for captions; TTS input in
  Urdu script (better pronunciation) — maintain both versions line by line.
- Narrator: mard, dost ko kahani sunane wala andaz, dramatic + mazahiya,
  paiso wali baat par zor, twist se pehle chota pause.
- Lines choti: 4–9 words per caption line, ek line = ek saans.
- Har beat ke liye likho: [time] NARRATOR line / CHAT message(s) /
  COUNTER value / CHIP text / SFX.
- Total words: 3 min ≈ 420–480 words Urdu (tez pace ~150 wpm).
  90s ≈ 210–240 words.
- Hook line aur end question sab se pehle likho, phir darmiyan.

Script file format (story.json):
```json
{
  "title": "...",
  "beats": [
    {"t": 0, "narrator_ur": "...", "narrator_roman": "...",
     "chat": [{"from": "faradi|narrator|system", "text": "...", "type": "text|image|voice|payment"}],
     "counter": 0, "chip": null, "sfx": null}
  ]
}
```

## Voice (TTS)

- Route: edge-tts Urdu male `ur-PK-AsadNeural` (verified working) or
  better available Urdu male voice; never silent video.
- Narrator: rate +8% to +12% (tez, kahani rukti nahi), pitch normal.
- Faradi voice note: alag settings — pitch +15–25Hz / higher, rate +15%,
  gussa wala andaz; agar dusri Urdu male voice available ho to woh use karo.
- Har line alag MP3 generate karo (line_001.mp3...) taake timing exact mile;
  phir ffmpeg concat with 120–250ms gaps. Twist se pehle 600ms pause.
- Loudness: final mix -14 LUFS, true peak -1.5 dB. Voice hamesha music se
  upar saaf sunai de phone speaker par.
- Pronunciation check: amounts Urdu script mein words mein likho
  (پندرہ سو، ایک لاکھ اسی ہزار) taake TTS sahi bole; captions mein digits.

## Chat Screenshot Generation

Build chat UI as HTML/CSS and screenshot (headless Chromium) OR draw with
PIL — HTML route preferred for real WhatsApp look:
- WhatsApp dark/light chat bg (#0b141a dark / #ece5dd light), header bar
  with faradi ka nakli naam + "online", back arrow, profile circle with
  initials (no real photo).
- Bubbles: faradi left white/dark-grey, narrator right green (#005c4b dark
  / #dcf8c6 light), timestamps, double blue ticks on narrator messages.
- Message types: text, image (AI/original generic image), voice note
  (play icon + waveform bars + duration), payment card (amount, nakli
  details, "Payment Successful" green), document/location if story needs.
- Reveal animation: har beat par naya screenshot state; nayi message
  slide-up + fade 250ms, typing indicator (teen dots) faradi ke bare
  message se pehle 800ms.
- Render each state as PNG 1080px wide, transparent outside card radius.
- Roman Urdu chat text, desi spelling natural (assalamualaikum, bhai jan,
  tension na lo), emojis kam (1 per 3-4 messages max).

## Money Counter

- Pill top-right, black 80% opacity, radius full, padding 14x28.
- Text: `HISAB: -Rs 1,500` (red #ff5252 negative, green #4caf50 positive,
  white zero). Font bold, tabular numbers.
- Change animation: scale 1 -> 1.15 -> 1 (300ms) + amount count-up/down
  roll 400ms + cash SFX (cha-ching loss par low, gain par bright).
- Counter kabhi script se alag na ho — QC mein har change verify karo.

## Captions

- Roman Urdu, bold sans (DejaVu Sans Bold / Noto Sans Bold), 54–62px at
  1080 width, white, black outline 6px + shadow, bottom safe area
  (y ≈ 1620–1780), center aligned, max 2 lines.
- Key words yellow (#ffd600): amounts, `TWIST`, `FARADI`, `JHOOT`.
- Render via pango-view PNG overlay per line (never ffmpeg drawtext —
  Roman Urdu shaping/outline unreliable). One PNG per caption line,
  timed to its TTS line start/end.
- Caption text = narrator_roman exactly; chat messages captions mein
  repeat nahi hote jab tak narrator unhe parh na raha ho.

## Music & SFX

- Background: halki suspense/comedy instrumental loop, -28 to -24 LUFS
  under voice, ducking voice ke neeche. Copyright-free/original only.
- SFX set: WhatsApp message pop (har nayi message), typing, cash register
  (counter), drum roll / record scratch (twist se pehle), voice-note beep,
  end question ding. SFX short, voice se neeche.
- Lambi khamoshi kabhi nahi; music poori video chale, end card par fade.

## Render Pipeline (ffmpeg)

1. Assets folder per video: `~/workspace/whatsapp-story/<slug>/`
   story.json, voice/line_*.mp3, chat/state_*.png, captions/cap_*.png,
   bg.png, music.mp3, sfx/.
2. Background: bg.png scaled 1080x1920, zoompan slow zoom, dark vignette.
3. Overlay chat states at beat times (fade/slide), counter PNGs (render
   per counter value), chips, captions — all timed from story.json +
   measured TTS line durations (ffprobe each MP3, build timeline in code,
   never guess timings).
4. Audio: concat voice lines with gaps -> voice.wav; mix music ducked +
   SFX at beat times -> loudnorm -14 LUFS.
5. Encode: libx264 crf 20 preset medium, aac 160k, movflags +faststart.
   Output `<slug>.mp4`, also 720x1280 small copy if file > 25MB for
   in-chat sending.
6. Thumbnail: hook frame + big Roman Urdu title text + counter pill,
   1080x1920 JPG.

## QC Checklist (sab pass, phir bhejo)

- [ ] Kahani original hai, reference story/names/amounts copy nahi
- [ ] Voice har line mein hai, silent hissa nahi, phone speaker par saaf
- [ ] Captions voice se sync, Roman Urdu spelling theek, amounts digits mein
- [ ] Counter har amount se match, rang sahi (red loss / green gain)
- [ ] Chat messages beat ke sath reveal, naam/number nakli
- [ ] Twist pause + voice note alag awaz mein saaf
- [ ] End question + HAAN/NAHI + comments CTA hai
- [ ] Loudness ~-14 LUFS, music voice ke neeche
- [ ] 1080x1920, faststart, file size in-chat limit ke andar
- [ ] Frames nikaal kar khud dekho: hook, pehli payment, twist, voice
      note, end card — text cut/overlap nahi

## Delivery

- Video hamesha choti MP4 attachment in-chat bhejo, sirf link kabhi nahi.
- Sath: title + description + hashtags ek block mein (Title line, blank,
  description, blank, hashtags line — labels nahi). WhatsApp channel post
  ho to hashtags nahi.
- Upload/post sirf user ke explicit kehne par, har video alag ijazat.
- Failed generation: report karo, prompt/script rakho, auto-retry nahi.

## Safety / Limits

- Original stories only; kisi creator ki kahani, script, voice, ya
  characters copy nahi — style/format reference theek hai.
- Fraud ke step-by-step tareeqay nahi sikhane; kahani awareness/comedy hai.
- Asli logon ke naam, number, tasveer, chat screenshots kabhi nahi.
- Mazhabi shakhsiyat ka mazak nahi; faradi character hamesha nakli
  dhongi ke tor par dikhao, asal peer/ulema ki tauheen nahi.
