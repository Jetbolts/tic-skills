# tic-skills

Claude skills for producing **The Industry Chronicle** (TIC): business documentaries under one minute.

```
idea  ->  script + storyboard  ->  kinetic-type video  ->  thumbnail + SEO
          industry-chronicle-    documentary-type-       video-thumbnail-seo
          script                 identity
```

## Skills

| File | What it does | Trigger it with |
|---|---|---|
| `industry-chronicle-script.skill` | Turns a title into a researched, fact-checked package: ~120-word voice-over, 10-scene storyboard with timings and on-screen text, sound plan, facts-to-check list and an Instagram hook. | A company, founder or product name, e.g. "Kodak", "Dyson" |
| `documentary-type-identity.skill` | Applies the channel's visual style, copied from a Shopify founder-story video: huge tight grotesque captions arriving word by word, archival photos punched in to extreme close-ups, hard cuts, blueprint-slit wipes, a continuous low pulse of sound. | "documentary look", "kinetic typography", "copy that video's style" |
| `video-thumbnail-seo.skill` | From a finished video, makes a YouTube thumbnail (1280x720), an Instagram Reels cover (1080x1920) and paste-ready SEO copy (titles, description, tags, caption, hashtags, alt text, pinned comment). | Attach the video and type "SEO" |

`documentary-type-identity.skill` is about 6 MB because it bundles the style reference video.

## Channel rules

- Videos run 50-58 seconds, never over 60.
- Every number and date comes from a source; disputed details go to a "Facts to check" list instead of being guessed.
- Neutral, factual tone with no unsupported hype.
- Only images the channel owns or can license; no company logos or footage without permission.
- Brand look: black background, heavy lowercase grotesque type, white text with one orange accent (`#FF6A13`).

## Usage

1. **Script:** tell Claude the company or idea. It researches, then returns the script and storyboard.
2. **Voice-over:** record it from the script (episode 1 used ElevenLabs).
3. **Video:** gather licensed reference images and ask for the video in the documentary kinetic-type style.
4. **Publish assets:** attach the finished video and type "SEO" for the thumbnail, cover and copy.

## Installing

Upload each `.skill` file in Claude settings (Skills). Each is self-contained and is matched by the `name` and `description` in its `SKILL.md`.

## Episodes

| # | Topic | Hook | Status |
|---|---|---|---|
| 1 | Kodak | "Invented in 1975. Bankrupt in 2012." | Script, storyboard and voice-over done |
