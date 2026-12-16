# Kites After Rain: project rules

Kites After Rain is a non-devotional music artist (Hindi, English, Hinglish, ambience) for a Gen Z / young adult audience. It is separate from Harivacha: no devotional content or Harivacha branding here. Legal owner: Rashmi. Record label: "Kites After Rain" (same pattern as Harivacha). Not Venetian Hue.

## Map
| Path | What |
|---|---|
| `songs/<song>/` | Audio and Audition sessions per song (approved master at top level, old versions in `masters-old/`) |
| `content/posts/` | Social post copy, quotes, image prompts |
| `brand/` | Logo and brand assets |
| `notes/open-items.md` | Open questions and decisions still to make |

## Rules
- **Production framework (strict): read `notes/FRAMEWORK.md` before any image, video, edit, Reel, Suno or mastering task, and follow it as written.**
- Accounts: Mozart, Suno, DistroKid on info.harivacha (second artist slot); kitesafterrain@gmail only for the artist's own channels. Never print secrets.
- GitHub: this project pushes only to `kitesafterrain-ops/reels` as the `kitesafterrain-ops` account (repo-local credential config, not the global `gh` login). Never push Harivacha, Venetian Hue or other projects here, and never add their accounts as collaborators.
- Masters: −14 LUFS, true peak ≤ −1 dBTP, 24-bit (check with Harivacha's `audition-master` skill script).
- Say "coming soon" until a release date is scheduled.
- Images: no text baked in by AI; add quotes in Canva/Photoshop.
- Tone: humour is aimed at the situation, the rain, or ourselves, never at a gender. Don't cast one gender as the liar or flake; if someone is being teased, it's the narrator.
- Audio and large media are not committed to git.

## Songs
- **Der Se Aana, Jaldi Jaana** (first single): Master v3 approved 9 Dec 2026. Cover still needs 3000×3000 Precision upscale and kite-string fix.

## Saving tokens
- Keep this file short; put long notes in `notes/` and read them only when the task needs them.
- Use `grep -n` or a line range instead of reading whole files.
- Never open audio, images or Audition sessions (`songs/**`, `generated_images/`, `brand/`, `ref/`) unless the task is about that file.
- One task per session; long work keeps a handoff file in `notes/` so a fresh session starts from it, not from old chat.
- For a broad search across many files, use one subagent and ask only for the conclusion.
