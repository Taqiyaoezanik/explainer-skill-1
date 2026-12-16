# Core Module: High-Retention Explainer Scriptwriting (`scriptwriting`)

Write calm, credible, high-retention spoken scripts optimized for TTS/human voiceover (e.g., Gemini TTS `Schedar`) and kinetic subtitles — works for both **short 15–45s hooks/vlogs** and **60–120s deep explainers** (TikTok, Reels, YouTube Shorts, YouTube 16:9).

---

## 1. Voice, Tone & Spoken Rhythm Rules

- **Persona:** Calm, grounded, objective, and helpful — like a smart friend who actually checked the numbers, rules, and mechanisms before talking.
- **Language Style:** Natural, everyday conversational phrasing (e.g., casual `lo/gue` in Indonesian or direct `you` in English).
- **Zero Clickbait / Zero Preachiness:**
  - Never yell, guilt-trip, or accuse an entire profession (*say* "An honest technician won't mind", *not* "All technicians are scammers!").
  - Never open with generic filler ("Hey guys! You need to know this!", "Halo semuanya, di video kali ini..."). Drop straight into the scenario at **second `0.0`**.
- **TTS & Subtitle Rhythm:**
  - Keep sentences short and punchy: **5–12 words per sentence**.
  - Write for the ear, not an essay: use commas and periods to force natural breath pauses.
  - In the VO-ready text, spell numbers/abbreviations naturally as spoken (e.g., *dua puluh lima ribu*, *dua juta*), while keeping crisp digits (`25K`, `2 JUTA`) in the on-screen subtitle/visual notes.

---

## 2. The 7-Part Master Architecture (Full Explainer: 60–120s | ~160–300 words)

For short 15–30s clips, compress to **Hook (Part 1) → Stakes/Context (Part 2) → Payoff/CTA (Part 7)**. For full explainers, use all 7 parts:

### Part 1 — Relatable 2nd-Person Hook + Concrete Stakes (0–8s)
Drop the viewer directly into an urgent everyday scenario paired with a **specific cost, risk, or sharp contrast**:
- *Financial contrast:* "AC kamar lo cuma keluar angin? Teknisi lihat bentar, kompresornya jebol, ganti dua juta. Padahal bisa jadi yang lemah cuma kapasitornya — harganya tiga puluh ribuan."
- *Emergency / Risk:* "Kalau lo pingsan di jalan sekarang, orang yang nolongin nggak tahu harus nelpon siapa. HP lo kekunci."
- *Unfair loss:* "Bapak lo masuk rumah sakit, apotek bilang obatnya habis, lo beli di luar 1,7 juta — padahal itu udah lo bayar tiap bulan."

### Part 2 — Credibility Anchor (8–20s)
Ground the hook immediately in **verifiable reality** using one of three anchors:
1. **Real-world case** (time + place + consequence).
2. **How the system actually works** (billing structure, technical mechanism, workflow).
3. **Specific regulation, spec, or measurable fact** (verify before citing — never invent laws or fake statistics).

### Part 3 — Retention Lock: Open Loop OR Numbered Roadmap (20–28s)
Tell the viewer clearly why watching to the end pays off:
- **Open Loop:** *"Makanya, sebelum bayar jutaan, ada satu kalimat yang harus lo omongin ke teknisinya. Gue kasih tau di akhir."*
- **Action Roadmap:** *"Tiga langkah, semuanya dari HP, bisa lo kerjain malam ini. Gini caranya."*

### Part 4 — Numbered Operational Core (28–80s)
Use clear spoken signposts (**"Pertama..."**, **"Kedua..."**, **"Ketiga..."**, **"Terakhir..."**). Every step must be **immediately executable**, never vague advice:
- Exact UI menu paths, exact documents/checklists, exact tools/hotlines.
- **Copy-paste real-life phrase (highest Save trigger):** Give the viewer word-for-word sentences they can actually say in real life.

### Part 5 — Guardrails & Nuance (Anti-Overclaim)
Include 1–2 honest limits or safety caveats to earn trust and comment-section immunity:
- Scope boundary (*"Ini buat tipe standar ya, bukan inverter."*).
- Safety warning (*"Cukup dilihat sama didengerin, jangan dibuka sendiri."*).
- Honest caveat (*"Gejala ini bisa dari A, bisa juga dari B."*).

### Part 6 — Organic Soft-Sell Bridge *(Optional, 8–12s)*
Include only when a product/affiliate tie-in is requested. Never hard-sell — bridge from a **residual gap or real-world risk**:
- *Formula:* `[Limitation of free solution / real risk]` → `[Specific product that closes that gap]` → `[1 short CTA]`.

### Part 7 — Protection-Based Share CTA (Last 5–8s)
Never end with a generic *"jangan lupa like, komen, subscribe"*. Name the **exact person the viewer wants to protect**:
- *"Kirim video ini ke grup keluarga lo, biar nggak ada yang bayar dua juta cuma gara-gara satu komponen kecil."*
- *"Kirim ini ke orang rumah lo, terutama yang tinggal sendirian."*

---

## 3. Anti-Patterns (Strictly Avoid)

- Generic greetings or filler intros at second `0.0`.
- Long academic sentences (`> 18` words) that choke TTS pacing or wrap into 3+ subtitle lines.
- Vague advice (*"hati-hati ya"*, *"cek dengan teliti"*) without concrete actions, numbers, or exact words.
- Unverified fake statistics or fabricated laws.

---

## 4. Standard Output Format (Ready for Production)

When writing a script with this module, deliver:
1. **Metadata:** Target duration, word count, hook type, VO tempo (`1.00×` vlog vs `1.15×` explainer).
2. **Clean VO Script:** Short paragraphs ready to feed directly into TTS (`gflow voice tts --provider gemini --voice Schedar`) with zero stage directions inside the spoken text.
3. **Beat-to-Module Map (Optional):** `Time` | `Beat` | `Key Line` | `Module / Subtitle Choice` (e.g. `gflow-talking-head` + `subtitle-kinetiq-1` → `v1-list-carousel-3d` → `gflow-talking-head`).

---

## 5. Pre-Production Script QA Checklist

- [ ] Second `0.0` starts straight inside a relatable scenario with concrete stakes (no greeting).
- [ ] At least 1 concrete credibility anchor (number, mechanism, rule, or verifiable case).
- [ ] Clear retention lock (open loop or numbered roadmap) within the first 25–30 seconds (for >45s scripts).
- [ ] Every core step is operational (exact menu, checklist, number, or copy-paste phrase).
- [ ] At least 1 honest guardrail/nuance/safety caveat.
- [ ] Closing CTA targets a specific person/group to share with (or a concrete series hook).
