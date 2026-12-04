# Apollo-26 VO timeline — ElevenLabs 0.92

Master: `apollo-vo-guide-2m47.wav`
Durasi **2:47.500**, 48 kHz stereo 16-bit, **−16,8 LUFS**, true peak **−4,5 dBFS**.
VO sudah ditempatkan di timecode visual; jeda di antaranya disengaja untuk FSK tones, Kiro, dan DSKY.

| Mulai | Segmen | File | Durasi | Visual |
|---:|---|---|---:|---|
| 0:00.000 | Hook / problem | `segments/vo-01-hook.wav` | 20,043 s | Title card, `/console` |
| 0:20.000 | Test bench | `segments/vo-02-bench.wav` | 12,043 s | DSKY close-up |
| 0:35.000 | Ground station | `segments/vo-03-ground.wav` | 14,935 s | `/ground`, inspector, transmit, ACCEPTED |
| 1:00.000 | Kiro / refusal | `segments/vo-04-kiro.wav` | 19,957 s | Kiro chat, `AUTH_REQUIRED` |
| 1:35.000 | AUTH / execution | `segments/vo-05-auth.wav` | 17,130 s | `/ground` AUTH, DSKY P40 |
| 2:05.000 | Abuse cuts | `segments/vo-06-abuse.wav` | 15,348 s | `/demo`: `REPLAY`, `PLAN_MISMATCH` |
| 2:24.000 | Kiro evidence / close | `segments/vo-07-evidence.wav` | 22,859 s | `.kiro/` tree, evidence matrix |

## Pakai

1. Import `apollo-vo-guide-2m47.wav` ke timeline di **0:00**. Jangan potong per segmen kecuali perlu adjust.
2. Import `apollo-vo-guide.srt` sebagai caption; sudah dialign ke guide.
3. Tambahkan system audio dari screen recording di bawah VO. Duck FSK tones **−6 sampai −9 dB** saat VO bicara; naikkan lagi saat jeda.
4. Final mix: **−14 LUFS integrated**, true peak **−1 dBTP**. Jangan normalisasi guide sendirian ke −14 kalau system audio ikut—mix dulu.
5. Tanpa musik. Kalau ada musik, pastikan lisensinya; rules melarang musik berhak cipta.

## Kalau mau ganti take

- Ini take asli yang di-*time-stretch* **0,92×** (146 wpm). Untuk kualitas native, regenerate di ElevenLabs dengan **Speed 0.92**, voice/model/settings sama, lalu potong per segmen dan ganti file dengan durasi sedekat mungkin.
- Kalau hanya satu segmen yang terasa cepat, regenerate segmen itu saja; jangan stretch seluruh master.
- Jangan menggeser guide tanpa menggeser SRT; caption akan meleset.

## Isi pack

- `apollo-vo-guide-2m47.wav` — master dengan VO di timecode.
- `apollo-vo-guide.srt` — 29 caption, sudah dialign.
- `apollo-vo-guide-preview.mp3` — preview 192 kbps.
- `segments/vo-01…vo-07.wav` — potongan per segmen.
- `README.txt` — ringkasan ini.
