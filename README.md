# new-house-short

"Every Night, A New House Appears" - a multi-scene procedural Blender short, rendered on GitHub Actions.

Structure follows the reference shorts: three separately built environments (snowy village, boy's
bedroom, elder's room), reusable characters and props, and 19 short directed shots whose durations
come from the narration (`shotplan.json`), so every cut lands on the voice.

- `make_video.py` builds every scene in code (no asset downloads) and renders one strided chunk of frames.
- `shotplan.json` holds the shot order and per-shot seconds derived from the narration.
- 20 workers render strided chunks in parallel; the merge job verifies no frame is missing and packs `frames.tar`.

Grade, captions and the audio mix are applied after download.
