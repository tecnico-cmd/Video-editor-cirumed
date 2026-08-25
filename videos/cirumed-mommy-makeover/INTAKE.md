# Intake — Cirumed "Mommy Makeover Marbella" video (prepared remotely, to finish locally)

This is **not** `BRIEF.md` — HyperFrames writes that itself as the first action
of its workflow Setup, right after `hyperframes init`, and refuses to run in a
non-empty directory. This file just carries forward everything already
confirmed in the remote session, so the local run doesn't have to re-ask.

## Why this exists

The source video lives in Google Drive and is too large (167MB) to pull into
the remote Claude Code session (network egress there is restricted, and the
Drive MCP connector can only return file content base64-encoded inline, which
would blow the context budget for a file this size). Finish this one locally,
where you have normal network/filesystem access.

## Source

- Google Drive file: `1bPCCY5r_MMl0NtvY52AUi_DgNsoc5uSf`
  https://drive.google.com/file/d/1bPCCY5r_MMl0NtvY52AUi_DgNsoc5uSf/view
- Title: "Mommy makeover marbella with tummy tuck and BBL"
- ~167MB, MP4, owner aaslani@cirumed.es
- **Action:** download it and place it at `videos/cirumed-mommy-makeover/source/video.mp4`
  (create the `source/` folder; don't run `hyperframes init` until the file is
  there and you're ready to start — init refuses a non-empty target dir, so
  init the project dir *before* copying the video in, or init one level up
  into this same folder before adding the source subfolder — whichever your
  local HyperFrames CLI version prefers; `hyperframes doctor` will tell you if
  something's off).

## Confirmed answers (from the remote session's intake)

| Field | Value | Notes |
|---|---|---|
| Source audio language | English | Original narration/dialogue is in English. |
| Target captions | English **and** Spanish | Bilingual — both languages need to be selectable/shown. Confirm with `/embedded-captions` or `/talking-head-recut` conventions whether that means dual burned-in tracks, a toggle, or side-by-side — ask the user which if the workflow needs to know. |
| Aspect / destination | `1080x1920` (9:16 vertical) | For Reels/TikTok/Stories per the user. |
| Transitions | Zoom transitions between scenes/cuts | User specifically asked for "transiciones zoom". |
| Illustration/graphic style | Photographic backgrounds, **not icons** | User was explicit: "quiero que las ilustraciones tengan fondos, sean fotografías, no iconos". This is an upgrade from a prior (icon-based) version of this video that isn't in this repo. |
| Intro | Replace the current opening — explicitly **not** "the typical black cloth" intro | User's words: "cambiar ya de una vez la entrada que no sea la típica tela negra". Needs a genuinely different opening treatment, not a variation on the same idea. |
| Framing | This is meant to be the **final/definitive version** | User: "Vamos a crear el último vídeo y espero ya la versión definitiva." Treat revisions as high-stakes — this is the polish pass, not another draft. |

## Suggested route

This combines existing-footage editing (cuts/transitions), designed graphic
overlays, and bilingual captions — routes through `/hyperframes` to
`/general-video` (companion flow) rather than a single specialized workflow,
per the multi-domain creator-edit table in the `/hyperframes` skill. Let the
intent layer confirm this itself; don't force it — this is a recommendation,
not a locked-in decision, since the local agent should read the actual
footage before finalizing scope (length, number of scenes, whether a
storyboard review pass makes sense given the "final version" framing).

## Recommended starter prompt (paste into local Claude Code, in this repo)

```
Using /hyperframes: I have the source video at
videos/cirumed-mommy-makeover/source/video.mp4. Read
videos/cirumed-mommy-makeover/INTAKE.md first — it has everything already
confirmed (language, captions, aspect, transitions, illustration style, new
intro requirement). Don't re-ask those; only ask what INTAKE.md leaves open.
```
