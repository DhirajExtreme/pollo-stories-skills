# Pollo Stories production

For each video, read the chosen style’s SKILL.md and references/review.md. Use the five contact sheets for pacing, framing and visual direction. Create original characters, art and audio. The numbered source videos are excluded.

Use advanced-video-editor when installed. Preserve approved footage and audio. Prepare a timed storyboard, keep dialogue, music, ambience and effects separate, and verify the exported video with FFprobe, a full decode and a listening pass. Save revisions separately. Do not publish or purchase credits without authorization.

## Narration

Follow the style’s voiceover recommendation and offer the recording choice. Respect user overrides. For English, default to Voicebox Studio with Kokoro Heart and adaptive pacing. Use UTF-8 scripts with one spoken beat per line.

For adult Hindi narration, use Sarvam Roopa or Aditya with existing credits. When exhausted, use local Supertonic 3 F1 or M1 if available. Preserve existing character voices. For Hotspot family comedy, use the approved Edge character presets.

### Expressive Hindi anime example

For a story like Three Blinks, try Sarvam Suhani (`suhani_hi_social`) with conversational Hindi. Let the narrator speak directly to a friend. Vary pace between 0.91 and 1.04, hold after a question, and leave recognition beats quiet. Listen to the complete mix before delivery. Match cues to the actual recorded lines.

Example with Voicebox Studio installed and configured locally

```sh
python voicebox_studio.py --script beat.txt --output beat.wav --engine sarvam --voice suhani_hi_social --speed 0.98
```

Voicebox, rendering tools and credentials are external dependencies. Keep keys out of source control.
