# Sentinel: Swedish TikTok (A/B)

| File | What |
|---|---|
| `sentinel_sv_A.mp4` | **Main version.** Hook: *"FBI varnar: …"* · 15.1 s |
| `sentinel_sv_B.mp4` | A/B version. Hook: *"Det här är mitt kontrollrum …"* · 14.6 s |
| `sentinel_sv_cover.png` | **Cover (recommended).** The helmet with "Jag har handen på nödbromsen." Nothing on it ties the FBI warning to the helmet. |
| `sentinel_sv_cover_helmet_fbi.png` | Same helmet, headline "FBI varnar för ett AI-vapen." Stronger hook, but placed over the helmet it can read as the FBI warning about Sentinel. |
| `sentinel_sv_cover_stop.png` | Alternative using the STOP shot. |

All covers are 1080×1920 with the text inside the 3:4 crop the profile grid shows.

Both videos are 1080×1920, 30 fps, H.264 High (yuv420p, BT.709, about 20 Mbit/s), with AAC 320 kbit/s 48 kHz audio. Loudness is −14 LUFS integrated, −1 dBTP. There are no watermarks. All imagery comes from your original teaser plus the FBI's own PDF.

---

## 1. Final Swedish narration script

### Version A: authority first (recommended)

| t (s) | Swedish VO (on-screen text is identical) | Picture |
|---|---|---|
| 0.0 | **FBI varnar:** | FBI FLASH document, punch-in |
| 1.2 | **hackare har gjort ett AI-verktyg till ett vapen.** | "ARTEX" and "weaponized" get highlighted in the FBI text |
| 4.2 | **Jag byggde ett system som håller det i kort koppel.** | Glitch, then the Sentinel operations center |
| 6.5 | **Jag granskar bevisen.** | Evidence page |
| 8.1 | **Jag fattar besluten.** | Approvals: "Decisions waiting for you" |
| 9.5 | **Och jag har handen på nödbromsen.** | STOP marker, red hit |
| 11.3 | *(beat of silence)* ● PAUSAD | "Paused. Safety brake on." |
| 11.9 | **Jag döpte det till Sentinel.** | Helmet ignites, wordmark, loop |

End card: **Sentinel.** · KONTROLLERAD AI-SÄKERHETSFORSKNING · FÖLJ BYGGET

### Version B: ownership first

> Det här är mitt kontrollrum för ett AI-verktyg som FBI varnar för.
> Hackare har gjort det till ett vapen.
> Jag granskar bevisen. Jag fattar besluten.
> Och jag har handen på nödbromsen.
> *(beat: ● PAUSAD)*
> Jag döpte det till Sentinel.

---

## 2. Caption and hashtags

**A**

```
FBI varnar: hackare har gjort ett AI-verktyg till ett vapen. 🛑
Sentinel är mitt system för kontrollerad, AI-driven säkerhetsforskning. AI:n jobbar – men jag granskar bevisen, fattar besluten och har handen på nödbromsen.
Skulle du låta en AI jobba utan nödbroms? 👇

Källa: FBI FLASH-20261113-001 (13 nov 2026, ic3.gov). Inspelat labbfall från mitt eget projekt.

#cybersäkerhet #AI #hackare #techtok #sverige
```

**B**

```
Mitt kontrollrum för ett AI-verktyg som FBI varnar för. 🛑
Sentinel är mitt system för kontrollerad, AI-driven säkerhetsforskning. AI:n jobbar – men jag granskar bevisen, fattar besluten och har handen på nödbromsen.
Skulle du låta en AI jobba utan nödbroms? 👇

Källa: FBI FLASH-20261113-001 (13 nov 2026, ic3.gov). Inspelat labbfall från mitt eget projekt.

#cybersäkerhet #AI #hackare #techtok #sverige
```

- **Optional hashtags:** #programmering #utvecklare #itsäkerhet #fbi #sidoprojekt. Keep the total to about 3–6.
- **Optional extra fact** for a pinned comment or a follow-up video. It comes from the same FLASH: *"Enligt FBI gick vissa intrång från första måltavla till privilegierad åtkomst på under tre timmar."*

---

## 3. Creative decisions and how they address the retention problem

**What the data said.** The original got 308 views, a 4.0 s average watch time, 16 % retention and 4.28 % completion, and the biggest drop was at 0:01. The original opened on a static FBI seal with English text cards ("THE FBI ISSUED A WARNING." → "AI IS AUTOMATING CYBERATTACKS."), so nothing moved, and nothing was personal or Swedish, in the exact second people left.

1. **No runway, which fixes the 0:01 drop.**
   - The voice starts on frame 0.
   - "FBI varnar:" is on screen from the first frame, 168 px and yellow, with an impact hit and a camera punch-in.
   - There is no logo and no fade-in.
   - The first frame works as a claim even with the sound off.
2. **Curiosity before context.**
   - The first 4 seconds raise the stakes: an AI tool has been turned into a weapon.
   - The proof is shown immediately: the real FBI text, with "ARTEX" and "weaponized" highlighted.
   - The pivot comes at 4.2 s with "Jag byggde ett system …". The viewer now wants to see what you built.
3. **Personal, not corporate.**
   - Five sentences start with "Jag" (I).
   - There are no sales words and no slogan, only what you do: review, decide, brake.
   - It sounds like a creator showing their build, not a product ad.
4. **Plain Swedish.**
   - No *pentest*, *agentic*, *LLM* or *penetrationstestning*.
   - Everyday words and idioms instead: "AI-verktyg", "vapen", "i kort koppel" (on a short leash), "bevisen", "besluten", "nödbromsen" (emergency brake).
   - The three-beat rhythm ("granskar / fattar / har handen på") pulls the viewer to the end.
5. **Pace.**
   - A new shot every 1.1–2.3 s, each one a real page of your dashboard.
   - Captions appear word by word in sync with the voice, so the eye always has something to track.
   - There is exactly one deliberate pause.
6. **Sentinel early, the name as the payoff.**
   - SENTINEL is visible in the labels and the UI from 4.2 s in A, and from 0 s in B.
   - The *spoken* name is held back for the helmet ignition at the end, so the reveal is the reward for finishing the video.
7. **The pause.**
   - After "nödbromsen" the sound drops away for about half a second, and only ● PAUSAD (Sentinel's own "Paused.") shows on screen.
   - The silence *is* the brake, and it sets up the reveal.
8. **The loop.**
   - The end collapses to a point of light, then black.
   - The start hits immediately with "FBI varnar:", so rewatches feel seamless and add watch time.
9. **Length.** It runs 15 s instead of the original 24 s, which helps completion rate and rewatches.
10. **The audio mix.**
    - The voice always sits on top, at least 10 LU over the effects while speaking.
    - The effects are carved out of the speech band rather than just turned down.
    - Hits land on cuts, highlights, STOP and the reveal.
    - The master is −14 LUFS for TikTok.
11. **Safe zones.**
    - Captions are centered slightly left (x ≈ 522) at y ≈ 1280–1400, clear of the right-hand icon rail and the caption area at the bottom.
    - Labels sit below the status bar.
    - Nothing important goes below y ≈ 1500.
12. **The premium look is kept.**
    - Original brand colors: white, lavender, yellow and red on near-black.
    - Inter Display and JetBrains Mono, grain, vignette and bokeh.
    - The English subtitles burned into the source footage are masked out.

**How to run the A/B test.**
- A borrows the FBI's authority in the first word and has the strongest visual proof (the highlight). B says "mitt" (my) in the first sentence.
- Post A first. If viewers still drop before 0:02, post B a few days later with its own caption. Don't post both on the same day, because near-identical videos compete with each other.
- Compare: % of viewers past 2 s, average watch time, completion rate, rewatches and profile visits.

**A cold-viewer read-through** (a Swede who knows nothing about Sentinel, ARTEX or pentesting):
1. "FBI warns" is serious and topical.
2. "Hackers have made an AI tool into a weapon": clear, and the highlight proves it.
3. "I built a system that keeps it on a short leash" is the twist. *Who are you, and how?*
4. "I review the evidence. I make the decisions. I have my hand on the emergency brake." are concrete, easy promises, each proven by a real screen.
5. The pause and then the name: "So it's called Sentinel." Then "kontrollerad AI-säkerhetsforskning" answers *what is this?*, and the caption answers *why run such a thing at all?*

The English UI text in the footage is fine for a Swedish audience, because the voice carries the meaning.

---

## 4. Fact check

**Primary source:** *FBI FLASH-20261113-001, "Threat Overview of ARTEX Autonomous Penetration Testing Framework"*, 13 Nov 2026, TLP:CLEAR, https://www.ic3.gov/CSA/2026/261113.pdf. I downloaded and read the full PDF.

| Claim in the video | Support |
|---|---|
| "FBI varnar" (the FBI warns) | "The Federal Bureau of Investigation (FBI) is releasing this FLASH to highlight the tactics, techniques, and procedures (TTPs) and indicators of compromise (IOCs) associated with the ARTEX autonomous penetration testing framework." |
| "ett AI-verktyg" (an AI tool) | "an open-source, large language model (LLM)-driven agentic platform" |
| "hackare har gjort … till ett vapen" (hackers have weaponized it) | "…that threat actors have **weaponized** to automate multiple phases of cyber intrusions" |
| Highlighted words on screen | Verbatim from the PDF ("ARTEX", "weaponized") |
| "Jag granskar bevisen" (I review the evidence) | Your Evidence page: hash-checked source excerpts, SHA-256 |
| "Jag fattar besluten" (I make the decisions) | Your Approvals page: "Decisions waiting for you" |
| "handen på nödbromsen" / PAUSAD (hand on the emergency brake / paused) | The STOP marker and "Paused. Safety brake on." on your dashboard |
| KONTROLLERAD AI-SÄKERHETSFORSKNING (controlled AI security research) | Your own description of Sentinel |

**Deliberately avoided:**
- **Implying the FBI warned about *Sentinel*.** The FBI label (KÄLLA = source) appears only on the document shots, and the Sentinel shots carry their own label, INSPELAT LABBFALL (recorded lab case).
- **Causal framing** such as "Så jag byggde …" (so I built …).
- **Capabilities the dashboard doesn't show**, such as "a button" or "stops all attacks".
- **Opening on the FBI seal alone**, because it can read as FBI endorsement.

---

## 5. Notes before you post

- **The voice-over is synthetic** (Eleven v3, Swedish, via Artlist). It speaks in the first person, so either turn on TikTok's AI-generated content label, or record the same script in your own voice. Your own voice is also more credible for a "personal achievement" piece. Send me the recording and I'll re-time the edit to it.
- **Listen on a phone before posting.** The mix was checked with loudness and spectral measurements, not by ear.
- **Choosing the cover:** in the TikTok upload flow, pick *Cover* and upload `sentinel_sv_cover.png` from your gallery where that option exists, or pick the STOP frame at about 10.5 s.
