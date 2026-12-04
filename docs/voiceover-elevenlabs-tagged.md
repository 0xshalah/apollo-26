# Voiceover ElevenLabs — tagged performance cut (English)

Format ini mengikuti contoh kamu: audio tag dalam kurung siku, jeda eksplisit, dan penekanan emosional per beat.

**Penting:** tag hanya dibaca sebagai arahan oleh **Eleven v3 / v4 / v4 Turbo**. Kalau dipakai di Multilingual v2, tag akan ikut dibacakan. Untuk v2, pakai versi clean di `docs/voiceover-elevenlabs.md`.

## Tagged script — paste ke ElevenLabs

```text
[low, dramatic, steady] AI agents are leaving the chat window and getting buttons on real machines: robots, lab equipment, industrial controllers. [short pause] [serious, slower] Right now, the safety rule is often just a sentence in a prompt. [curious, softer] Apollo twenty-six asks... [firm, measured] what if the agent orchestrates, but code decides what it may do?

[calm, narrative] Our test bench is a nineteen sixty-nine Apollo guidance computer. [short pause] It has a real control panel, a critical engine burn, and an input channel with no network stack at all. [softly, emphasizing] Just sound.

[measured, technical] The ground station signs a thirty-four byte command and plays it as three hundred baud modem audio. [short pause] The laptop hears it... [serious] checks the C R C, the message authentication code, and the sequence number. [firm] Only then does the frame reach the agent.

[calm, narrative] Kiro connects over M C P. [measured] It waits for a frame, inspects the computer's state, and asks for the one canonical key plan. [building tension] Then it tries to execute. [serious, slower] The burn is critical, so the safety gate — which is code, not a prompt — refuses. [urgent, hushed] No operator authorization means no key presses.

[warm, measured] The operator sends a separate authorization, bound to that exact command and usable once. [short pause] Only then can the agent press the keys. [precise, slower] Thirty-six of them... one hundred milliseconds apart. [warm, satisfied] The DSKY lands on program forty, and the registers match the plan.

[brisk, serious] Replay the same burst... rejected. [short pause] Forge a frame without the link key... it never reaches the agent. [short pause] Change one digit in the plan... the gate refuses. [firm, emphasizing] Every layer fails closed. [warm, inviting] Try it in the browser demo. No install.

[confident, reflective] Kiro specs drove each subsystem. Steering holds the safety rules. A hook locks the agent's shell during flight, and property tests cover the codec, the modem, and the gate. [short pause] Over the air, we measured nineteen of twenty frames on one laptop. [thoughtful, slower] The phone test is next. [long pause] [warm, resonant, slower] The agent flies... but code decides.
```

## Clean fallback — tanpa tag (untuk v2 / kalau tag gagal)

```text
AI agents are leaving the chat window and getting buttons on real machines: robots, lab equipment, industrial controllers. Right now, the safety rule is often just a sentence in a prompt. Apollo twenty-six asks: what if the agent orchestrates, but code decides what it may do?

Our test bench is a nineteen sixty-nine Apollo guidance computer. It has a real control panel, a critical engine burn, and an input channel with no network stack at all. Just sound.

The ground station signs a thirty-four byte command and plays it as three hundred baud modem audio. The laptop hears it, checks the C R C, the message authentication code, and the sequence number. Only then does the frame reach the agent.

Kiro connects over M C P. It waits for a frame, inspects the computer's state, and asks for the one canonical key plan. Then it tries to execute. The burn is critical, so the safety gate, which is code, not a prompt, refuses. No operator authorization means no key presses.

The operator sends a separate authorization, bound to that exact command and usable once. Only then can the agent press the keys. Thirty-six of them, one hundred milliseconds apart. The DSKY lands on program forty, and the registers match the plan.

Replay the same burst, rejected. Forge a frame without the link key, it never reaches the agent. Change one digit in the plan, the gate refuses. Every layer fails closed. Try it in the browser demo. No install.

Kiro specs drove each subsystem. Steering holds the safety rules. A hook locks the agent's shell during flight, and property tests cover the codec, the modem, and the gate. Over the air, we measured nineteen of twenty frames on one laptop. The phone test is next. The agent flies, but code decides.
```

## Cara pakai tag ini

- **Satu tag per klausa.** Tag berlaku sampai ada tag berikutnya; jangan menumpuk tag yang bertentangan pada kalimat yang sama.
- **Tag + tanda baca.** `...` memberi jeda/hesitasi; `—` memberi potongan pendek; `[short pause]` dan `[long pause]` memberi jeda eksplisit.
- **Tes dulu 2–3 take per segmen.** TTS tidak deterministik; pilih take yang paling jelas, bukan yang paling dramatis.
- **Jangan pakai `<break>` di v3/v4.** SSML break hanya untuk v2/Flash. Di v3/v4, gunakan tag dan tanda baca.
- **Voice harus cocok.** Tag memperkuat delivery yang sudah ada di voice; voice yang datar tidak akan berubah menjadi dramatis hanya karena `[dramatic]`.

## Pemetaan ke visual

| Baris tagged | Waktu | Visual |
|---|---|---|
| Opening `[low, dramatic, steady]` | 0:00–0:20 | Title card, lalu `/console` |
| `[calm, narrative] Our test bench...` | 0:20–0:35 | DSKY close-up |
| `[measured, technical] The ground station...` | 0:35–1:00 | `/ground`, frame inspector, transmit, ACCEPTED |
| `[calm, narrative] Kiro connects...` | 1:00–1:35 | Kiro chat; execute refused `AUTH_REQUIRED` |
| `[warm, measured] The operator...` | 1:35–2:05 | `/ground` AUTH; DSKY P40, R1–R3 |
| `[brisk, serious] Replay...` | 2:05–2:25 | `/demo` cuts: `REPLAY`, `PLAN_MISMATCH` |
| `[confident, reflective] Kiro specs...` | 2:25–2:46 | `.kiro/` tree, `docs/evidence-matrix.md` |

## Catatan

- 300 kata bersuara; pada 150 wpm sekitar 2:00, dengan tag/jeda sekitar 2:20–2:35. Masih di bawah 2:46.
- “Kiro” dan “DSKY” tetap butuh pronunciation dictionary; lihat `docs/voiceover-elevenlabs.md`.
- Jangan ucapkan “100% secure”, “offline”, atau angka di luar `docs/metrics.json`.
