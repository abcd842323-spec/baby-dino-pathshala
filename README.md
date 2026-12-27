# Baby Dino Pathshala v3 🦖

Class 1–5 ke baccho ke liye free learning app — English, Hindi, Maths,
Dino Sir ki chalkboard class, quiz game, stickers, report card, aur naya
**Dino Assistant** (chat + voice + mic). Ek hi `index.html` file hai,
koi internet/CDN/font dependency nahi — file khulte hi offline chalta hai.

## App me kya-kya hai

- **Splash screen** — Tap to Start (mobile par voice/sound unlock ke liye)
- **Class band** — Class 1–2 (asaan) / Class 3–5 (thoda mushkil)
- **Dino Sir ki Class** — chalkboard par step-by-step lesson, awaaz ke saath
- **Seekho (Learn)** — English/Hindi/Maths flashcards, tap = suno, ◀ = pichhla card
- **Khelo (Quiz)** — 3 dil ❤️, streak 🔥, XP ⭐, difficulty khud badhti/ghatti hai, galat par hint
- **Progress** — stickers, 7-din streak calendar, accuracy
- **Report Card** — grade ke saath
- **Controls** — mute 🔊, speed 0.75×/1×, captions CC, replay 🔁, voice diagnostics
- Progress isi device ke browser (localStorage) me save rehta hai

## Dino Assistant se kya bol sakte hain

Neeche-daaein 🦖 button dabao. Type karo, quick chip dabao, ya 🎤 dabakar bolo.

| Bolo / likho | Dino kya karega |
|---|---|
| `Maths quiz shuru karo` | Maths quiz khol dega (English/Hindi/Mixed bhi) |
| `7 ka table sunao` | 2–20 tak ka pahada (table) |
| `25 + 17 kitna hota hai` | Hisaab ka jawab |
| `8 guna 7` / `100 me se 35 gaye` | Guna / ghata ke sawal |
| `Elephant ki spelling` | Spelling letter-by-letter |
| `Apple ka matlab` | Hindi arth (70+ common words) |
| `Big ka opposite` / `दिन का विलोम` | Opposite / vilom shabd |
| `Child ka plural` | Plural form |
| `Swar batao` / `Vyanjan batao` | Hindi varnamala |
| `Hafte ke din` / `Mahine` / `Rang` / `Shape` | Common Class 1–5 topics |
| `English sikhao` | Learn flashcards khol dega |
| `Dino Sir ki class kholo` | Chalkboard lesson |
| `Mera progress batao` | Asli XP/streak/stickers (device se) |
| `Mera naam Aarav hai` | Naam set kar dega |
| `Class 3-5 karo` | Mushkil sawal wala band |
| `Awaaz band karo` / `Awaaz chalu karo` | Mute / unmute |
| `Ek kahani sunao` | Chhoti moral kahani (4 ready) |
| `Joke sunao` | Baccho wala joke (6 ready) |

Jo sawal Dino ko nahi aata, wo saaf bol deta hai aur dusri cheezein
suggest karta hai — jhootha jawab nahi deta. Assistant sirf padhai ke
liye hai; personal jaankari (address, phone, school) kabhi mat likho.
Sab kuch isi device par rehta hai, kahin bahar nahi jaata.

## GitHub Pages par host karne ke steps

1. GitHub par ek naya repository banao (jaise `baby-dino-pathshala`).
2. Is folder ki `index.html` file repo me upload karo
   (Add file → Upload files → `index.html` chuno → Commit).
3. Repo me **Settings → Pages** kholo.
4. **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` → Save.
5. 1–2 minute me link ban jayega:
   `https://<tumhara-username>.github.io/baby-dino-pathshala/`
6. Wahi link WhatsApp par share kar sakte ho. File phone me save karke
   bina internet ke bhi khulti hai.

## Known limits (sachchi baat)

- **Mic (bolkar poochhna)** sirf un browsers me chalta hai jahan
  SpeechRecognition hai — aam taur par **Chrome / Edge (Android/desktop)**.
  Baaki browsers me Dino saaf bol deta hai "mic nahi hai, type karo" —
  app crash nahi hota. Mic ke liye browser permission maangega.
- **Voice** device par nirbhar hai: jis phone me Hindi/English voice hai,
  Dino waisa bolega. Voice na ho to halki Web Audio tones bajti hain aur
  jawab chat me likha hamesha dikhta hai.
- Assistant **offline rule-based** hai (internet AI nahi) — upar wale
  padhai ke sawalo ke jawab deta hai, har sawal ka nahi.
- Progress sirf usi browser/device me rehta hai; browser data clear
  karne se XP/stickers mit jayenge.

— Mahesh Kumar
