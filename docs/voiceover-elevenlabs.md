# Voiceover ElevenLabs — Apollo-26 (target 2:45, hard limit 3:00)

VO dalam bahasa Inggris karena seluruh materi submission berbahasa Inggris (Rules: semua materi harus bahasa Inggris atau disertai terjemahan). Production notes dalam bahasa Indonesia.

## Ringkasan produksi

| Item | Nilai |
|---|---|
| Durasi target | 2:45 (jangan lewat 3:00) |
| Bahasa | English (US atau UK, konsisten) |
| Voice | Narrator dokumenter, low-mid, tenang, tidak teatrikal. Filter Voice Library: English, narration, calm/authoritative. Tes 3 voice, pilih yang paling jelas pada kata teknis. |
| Model | **Eleven Multilingual v2** untuk pass pertama (stabil, mendukung `<break>`), atau **Eleven v3/v4** kalau mau prosodi lebih natural (v3/v4 tidak mendukung `<break>`; pakai tanda baca/audio tag). |
| Settings awal | Stability **50**, Similarity **75**, Style **0**, Speaker Boost **on**, Speed **1.0** |
| Output | WAV 44.1 kHz atau MP3 320 kbps, 7 segmen terpisah |
| Loudness | VO −14 LUFS integrated, true peak −1 dBTP; system audio (FSK) di-duck di bawah VO |

## Script — clean, siap paste ke ElevenLabs

Setiap segmen digenerate terpisah. Jangan paste seluruh file sekaligus; timing tiap segmen harus bisa digeser di editor.

### Segmen 1 — 0:00–0:20 — Hook / problem

**Visual:** title card, lalu `/console`.
**Target:** 20 s · **Kata:** 46 · **Karakter:** ~290

> AI agents are leaving the chat window and getting buttons on real machines: robots, lab equipment, industrial controllers. Right now, the safety rule is often just a sentence in a prompt. Apollo twenty-six asks: what if the agent orchestrates, but code decides what it may do?

### Segmen 2 — 0:20–0:35 — Test bench

**Visual:** DSKY close-up di `/console`.
**Target:** 15 s · **Kata:** 32 · **Karakter:** ~190

> Our test bench is a nineteen sixty-nine Apollo guidance computer. It has a real control panel, a critical engine burn, and an input channel with no network stack at all. Just sound.

### Segmen 3 — 0:35–1:00 — Ground station / frame

**Visual:** `/ground`; isi P40 burn, tunjukkan inspector 34-byte, transmit; baris audit menjadi ACCEPTED.
**Target:** 25 s · **Kata:** 42 · **Karakter:** ~260

> The ground station signs a thirty-four byte command and plays it as three hundred baud modem audio. The laptop hears it, checks the C R C, the message authentication code, and the sequence number. Only then does the frame reach the agent.

### Segmen 4 — 1:00–1:35 — Kiro / refusal

**Visual:** chat Kiro: Flight Watch; await → inspect → plan; execute ditolak `AUTH_REQUIRED`.
**Target:** 35 s · **Kata:** 50 · **Karakter:** ~300

> Kiro connects over M C P. It waits for a frame, inspects the computer's state, and asks for the one canonical key plan. Then it tries to execute. The burn is critical, so the safety gate, which is code, not a prompt, refuses. No operator authorization means no key presses.

### Segmen 5 — 1:35–2:05 — AUTH / execution

**Visual:** `/ground` AUTH untuk seq itu; agent awaits AUTH, re-plan, execute; DSKY menunjukkan P40, R1–R3.
**Target:** 30 s · **Kata:** 41 · **Karakter:** ~270

> The operator sends a separate authorization, bound to that exact command and usable once. Only then can the agent press the keys. Thirty-six of them, one hundred milliseconds apart. The DSKY lands on program forty, and the registers match the plan.

### Segmen 6 — 2:05–2:25 — Abuse cuts

**Visual:** quick cuts di `/demo` (caption “browser simulation”): Replay last frame → `REPLAY`; Execute tampered plan → `PLAN_MISMATCH`.
**Target:** 20 s · **Kata:** 38 · **Karakter:** ~230

> Replay the same burst: rejected. Forge a frame without the link key: it never reaches the agent. Change one digit in the plan: the gate refuses. Every layer fails closed. Try it in the browser demo, no install.

### Segmen 7 — 2:25–2:46 — Kiro evidence / close

**Visual:** `.kiro/` tree: specs, steering, hooks; `docs/evidence-matrix.md`.
**Target:** 21 s · **Kata:** 51 · **Karakter:** ~296

> Kiro specs drove each subsystem. Steering holds the safety rules. A hook locks the agent's shell during flight, and property tests cover the codec, the modem, and the gate. Over the air, we measured nineteen of twenty frames on one laptop. The phone test is next. The agent flies. Code decides.

## Pronunciation dictionary (ElevenLabs)

Tambahkan lewat **Pronunciation Dictionary** atau inline IPA. Tes dengan voice yang dipilih; tiap voice bisa sedikit berbeda.

| Kata | IPA | Ejaan bantu untuk tes |
|---|---|---|
| Kiro | /ˈkɪəroʊ/ | KEER-oh |
| DSKY | /ˈdɪski/ | DIS-kee |
| Apollo | /əˈpɒloʊ/ | uh-POL-oh |
| MCP | /ˌem siː ˈpiː/ | em see pee |
| CRC | /ˌsiː ɑːr ˈsiː/ | see are see |
| AGC (jika muncul di caption) | /ˌeɪ dʒiː ˈsiː/ | ay gee see |
| Politeknik (tidak dipakai di VO) | /ˌpoʊliˈtɛknɪk/ | po-li-TEK-nik |

Catatan: “DSKY” sering salah dibaca “D-S-K-Y”. Kalau dictionary tidak tersedia, tulis `Diskey` **hanya** di text TTS untuk tes, lalu ganti kembali di caption. Jangan mengubah teks final.

## Audio tags opsional (hanya Eleven v3/v4)

Jangan masukkan tag ke teks clean di atas. Kalau memakai v3/v4, tambahkan satu tag di awal segmen, lalu tes:

| Segmen | Tag awal |
|---|---|
| 1 | `[serious, measured]` |
| 2 | `[matter-of-fact]` |
| 3 | `[clear, technical]` |
| 4 | `[serious]` … `[firm]` sebelum “refuses” |
| 5 | `[calm, precise]` |
| 6 | `[brisk]` |
| 7 | `[confident, reflective]` |

Aturan: satu tag per klausa; jangan menumpuk tag; voice harus sudah cocok dengan delivery yang diminta. Tag tidak menggantikan penulisan yang baik.

## Pause: beda model, beda cara

- **Multilingual v2 / Flash v2.5:** boleh pakai `<break time="0.6s" />` di batas kalimat. Maksimum 3 detik; jangan berlebihan.
- **Eleven v3/v4:** **tidak** mendukung SSML break. Pakai tanda baca: titik untuk jeda penuh, koma untuk jeda pendek, elipsis (…) untuk jeda berat, em dash (—) untuk potongan pendek. Capitalization menambah penekanan, jadi pakai hemat (maksimal satu kata per segmen kalau perlu).
- Jangan mengandalkan tag/break untuk sinkronisasi; sinkronisasi tetap dilakukan di editor video.

## Cara generate di ElevenLabs

1. Buat/pilih voice narrator. Tes 3 voice dengan Segmen 1 dan Segmen 4; pilih yang paling jelas pada “Kiro”, “C R C”, “DSKY”.
2. Pilih model: Multilingual v2 (stabil) atau v3/v4 (lebih ekspresif). Jangan campur model antar segmen.
3. Set Stability 50, Similarity 75, Style 0, Speaker Boost on, Speed 1.0.
4. Generate **satu segmen per request**, bukan seluruh naskah. Download WAV/MP3 dengan nama `vo-01-hook`, `vo-02-bench`, dst.
5. Kalau satu segmen kepanjangan: naikkan speed ke 1.03–1.05 atau potong silence di ujung; jangan potong kata di tengah kalimat. Kalau kurang: beri jeda, jangan stretch audio.
6. Susun di editor video sesuai timecode di atas. Lock ke picture, bukan ke durasi TTS.
7. Campur dengan system audio: VO −14 LUFS, FSK tones di-duck sekitar −6 sampai −9 dB saat VO berbicara, naik lagi saat jeda. True peak −1 dBTP.
8. Export 1080p, lalu upload ke YouTube sebagai **public**; cek durasi < 3:00.

## Captions

- Buat SRT dari naskah ini, bukan dari auto-caption YouTube.
- Perbaiki: Kiro, DSKY, AGC, MCP, CRC, HMAC, P40, V37, Bell-202.
- Cantumkan “browser simulation” saat cut `/demo`, dan “sped up” saat bagian agent yang dipercepat.
- Caption bahasa Inggris; kalau ada istilah Indonesia, beri terjemahan di deskripsi.

## Prinsip yang dipakai (dan sumbernya)

1. **Voice selection > model > settings.** Voice yang sudah cocok dengan delivery target lebih penting daripada tag/setting. (ElevenLabs, Text to Speech product guide.)
2. **Tulis untuk telinga, bukan untuk mata.** Kalimat pendek, satu ide per kalimat, active voice, kontraksi, tanpa parenthetical. (ElevenLabs, “How to fix text to speech accuracy problems”.)
3. **Spell out numbers, dates, acronyms, symbols.** Jangan biarkan model menebak “34”, “300”, “P40”, “CRC”. (ElevenLabs, Text to Speech guide: hindari digit/simbol, terutama model multilingual.)
4. **Punctuation mengatur pacing.** Titik, koma, elipsis, em dash; capitalization untuk emphasis. (ElevenLabs Best practices, “Punctuation”.)
5. **v3/v4 tidak mendukung SSML break.** Gunakan audio tag, elipsis, struktur teks. v2/Flash mendukung `<break time="x.xs" />`. (ElevenLabs Best practices, “Pauses”.)
6. **Segmentasi < 800–900 karakter** menjaga konsistensi aksen dan mengurangi degradasi audio pada generasi panjang. (ElevenLabs Troubleshooting.)
7. **Pronunciation dictionary/IPA** untuk kata yang sering salah; tes dengan voice final. (ElevenLabs Best practices, “Pronunciation”.)
8. **Setting umum:** stability ~50, similarity ~75, style 0. (ElevenLabs Text to Speech guide.)
9. **Jangan menilai dari satu take.** Generate 2–3 kali per segmen, pilih yang paling jelas; TTS tidak deterministik.
10. **Audio mix:** VO -14 LUFS, true peak -1 dBTP, duck system audio; tanpa musik berhak cipta. (YouTube loudness best practice; Rules: no copyrighted music.)

## Larangan (dari `docs/video-script.md`)

Jangan ucapkan:

- “100% secure”
- “offline”
- angka yang tidak ada di `docs/metrics.json`, `docs/pbt-report.md`, atau `docs/evidence-matrix.md`

Angka yang aman dan sudah dipakai: 1969, 34 byte, 300 baud, 36 keys, 100 ms, 19 of 20, P40, V37.

## Cek konsistensi

- [ ] Tujuh segmen digenerate dengan voice dan model yang sama.
- [ ] “Kiro”, “DSKY”, “C R C”, “M C P” diucapkan benar di semua segmen.
- [ ] Tidak ada angka/simbol yang dibaca aneh.
- [ ] VO tidak menutupi FSK tones; tones tetap terdengar.
- [ ] Durasi final < 3:00; target 2:45.
- [ ] Video menunjukkan aplikasi berjalan end-to-end, bukan hanya slide.
- [ ] Tidak ada klaim “100% secure” atau “offline”.
- [ ] YouTube public, caption benar, deskripsi menyebut Kiroween 2026.
