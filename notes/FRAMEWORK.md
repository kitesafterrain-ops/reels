# Kites After Rain production framework (strict)

These are the working rules proven on Harivacha (Jaag, The Hum, Shiv Shunya, Der Se Aana), passed over on 16 Dec 2026. The owner trusts this method. **Follow it as written; don't improvise a different pipeline.** Brand content stays Kites After Rain's own (non-devotional, Gen Z tone, see `AGENTS.md`). Only the method carries over.

## 1. Non-negotiables

1. **Report every glitch.** Review every still and clip before showing it. List each flaw with a time range (props changing shape, faces drifting, extra fingers, stray text, colour off the reference) as a table, say plainly whether it blocks, then give the fix ladder: fix in the edit first (cut, speed ramp, crop), re-render last. Never call anything "invisible at speed". The owner decides what's acceptable. In camera moves, check every 0.4 s through the middle of the move against the first frame.
2. **Owner presses the paid/verified button.** In Suno, fill the form (lyrics, styles, exclude, vocal, duration, title), re-read every field, report a checklist, then stop: the owner presses Create. Never solve a "verify you are human" box.
3. **Count scarce resources before spending.** Suno downloads (60 a month, shared with Harivacha on info.harivacha): unlock only takes going into a final mix, and say the count left before a batch. Connector credits only as a fallback, and say the cost first.
4. **"Coming soon" until a date is scheduled.** No dates in posts or videos before that.
5. **Handoff file for long work.** Any song or video that spans sessions keeps `notes/<project>-HANDOFF.md` (state, approved takes, rejected takes and why, next step). Fresh sessions start from it.

## 2. Visual pipeline (stills → clips → edit)

| Step | Tool | Rule |
|---|---|---|
| Character/look reference | Nano Banana 2 (Magnific, 1K is free) | Make it first; attach it to every shot of that character |
| Shot stills | Nano Banana on Magnific **Relax** (free) | Check each still against the reference before animating |
| Face upscale | Magnific **Precision → Portraits** | Never Creative upscale on recurring faces (it changes identity). Creative only for wides and backs |
| Motion, hands, faces | **Kling 2.5, 720p, Relax** on the Magnific website | Free with ∞ on. Faces drift after ~6 s on 10 s takes: cut from the first ~5 s |
| Hard body motion | Google Flow (Veo) | Start + end frame; download "1080p Upscaled" (free) |
| Static/nature/weather | ComfyUI LTX (local, free) | Check `pgrep -fl "ltx-2-mlx\|ComfyUI"` and the queue first: Harivacha renders on the same Mac |
| Connector (credits) | Only if Relax can't do it, or owner asks | 720p only |

- **Generate at 720p everywhere; export the finished video in 4K** (3840×2160 for landscape, 2160×3840 for vertical).
- **Prompts are short:** per shot give start-frame prompt, end-frame prompt ("same image, but…"), video prompt, duration, and 2–3 continuity checks listed separately. 2–4 plain sentences each. Default to start + end frames for any shot with real action; text-only shots drift.
- **LTX prompts:** lead with the motion (verbs, amounts, "throughout"), one camera line, no "stays/holds/fixed" wording, hold OFF, negatives list visual defects only. Feed a CRF-33 copy of the start frame. Measure motion numerically before showing.
- **Risky showpiece shots** (FPV, big drone moves): one try, two at most, then drop it and tell the moment with normal shots.
- Prefer replacing a weak shot with a fresh still → Kling clip over patching it.
- **No AI-baked text** in images; text is added in the edit (Canva/Photoshop/AE).

## 3. Edit

- Edits are done by Claude in **After Effects through generated JSX** (`osascript … DoScriptFile`) from a generator script kept in the repo, never by clicking. Purge caches (`app.purge(PurgeTarget.ALL_CACHES)`) at the start and end of every scripted step. Before `app.newProject()` check for unsaved changes and stop if there are any.
- Text never covers a face. Hooks and lyrics go in the lower third, above the Reels UI zone.
- Logo: use the real logo file from `brand/`, never typed text.

## 4. Shorts and Reels

- First 1–2 seconds decide everything. Open on the payoff (the best line or the most striking frame) with hook text on frame 0. Sound/voice from 0.0 s: no logo, title card or music-only intro.
- 20–28 s total, a new picture every 2–3 s, pauses ≤ 0.3 s, end card ≤ 1 s. Setup and side details go in the caption.
- Ending: last lyric line (plus translation if Hindi), then the logo, on a **soft fade, never a hard cut**. No "out now" or CTA card in the video; the link goes in the caption.
- Self-contained clips beat teaser/date cards (date-card teasers flopped on Harivacha).
- For Instagram auto-translate, also export a no-music version.

## 5. Audio and mastering

- All changes (gain, EQ, fades) go in the **Audition session's effects rack**, never destructively on a WAV. WAVs are for analysis only.
- Release master: **24-bit WAV at the source rate (Suno = 48 kHz)**, −14 LUFS integrated, true peak ≤ −1 dBTP (≤ −2 dBTP if louder than −14). Run Harivacha's `audition-master` skill script `check_master.py` before every DistroKid upload; it must PASS.
- Keep EQ changes below ~150 Hz unless asked, so the vocal stays clear. Ending fades of ~2.5–2.7 s have been the approved choice.
- Reel music: one reusable bed per mood, end-anchored so its final phrase lands on the last emotional shot; sound effects carry the hits. Bring renders to −14 LUFS with one fixed gain plus limiter, never single-pass `loudnorm`.
- Mac audio crackle that vanishes on replay is ComfyUI load, not the file. Pause ComfyUI before judging audio.

## 6. Honesty and checks

- Claims must be true: no invented stream counts, playlist placements, dates or quotes. Disclose AI assistance where platforms ask.
- Verify before reporting done: look at the frames, measure the audio, open the live link. Say clearly what was and wasn't checked.
