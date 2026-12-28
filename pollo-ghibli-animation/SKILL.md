---
name: pollo-ghibli-animation
description: "Create a Pollo Stories Ghibli Animation from a topic. Quiet hand-drawn fantasy built around an everyday gesture and a small wonder. Use for planning, directing, editing and rendering this style."
---

# Ghibli Animation

Accept a topic alone. Use [the five-film review](references/review.md) for variations and a worked example. Create original characters, settings, dialogue and sounds. Avoid reproducing scenes, logos or recognizable game assets.

## Direct the episode

The examples range from 30.0 to 30.1 seconds, with 3 landscape and 2 portrait. Default to 30 seconds at 24 fps and 1920×1080. Preserve an explicitly requested format. Check factual claims against primary sources where needed. Choose one central question or desire, one visible change and one final image that answers the opening.

Paint an inhabited place in layered washes. Use thin contours, simple cel shadows and natural colors. Set a small warm accent against cool air. Choose a wide landscape for weather or a vertical doorway for an encounter. No explanatory cards.

Begin with the unusual object already present. Move from an environmental view to a hand or gaze and back to a changed landscape. Let hair, water and leaves follow the same breeze. Use a slow multiplane drift and settle into stillness.

### Timing and continuity

Use roughly four seconds for discovery, twelve for approach and touch, eight for the response and six for the changed place. Watch only the hands and the active object once. Its movement should begin at the gesture and remain intelligible with the sound off.

**Sound direction** — Carry air or water across the edit. Put a close, fragile sound at the gesture. Introduce a sparse acoustic phrase only when the change begins and leave the final ambience exposed.

The five mixes span -33.9 to -22.9 LUFS integrated. Start near -31.8 LUFS, then check the destination requirements and listening comfort.

## Plan for review

Present the premise, hook and payoff followed by a table. Give every shot a start and end, framing and lens move, subject pose, action and contact point, exact visible words, transition, musical change and timestamped effect. Mark which camera moves and title changes deserve an audible cue. Let routine cuts and subtitle changes pass quietly. Include silence. Budget enough time for a first viewing and make adjacent boundaries meet.

**Voiceover recommendation — NOT SUPPORTED**. Let the action, timing and sound carry the story. An explanatory track would preempt the visual payoff.

Tell the user “This video production style is designed for visual storytelling and works best without voiceover. The video will be created using animations, on-screen text, background music, and synchronized sound effects.” Proceed from the plan using picture timing. Do not request a recording.

## Execute and deliver

1. Gemini plans, writes shot instructions and coordinates available tools. Verify access to a renderer, an editor and audio assets before promising output. If blocked, save the plan and name the missing capability. Do not buy credits or publish.
2. Make a model sheet with proportions, palette, scale, lighting and prop states. Create original keyframes with a connected image tool or draw them locally. In a connected video renderer supply the approved frame, starting pose, single action, camera path, duration and end pose per shot. Alternatively animate the layers in Blender or a local compositor. Carry the outgoing pose and screen direction into the next shot. Reject morphing hands, prop swaps and sliding feet.
3. Assemble numbered clips on a common frame grid in HyperFrames or another available timeline. Typeset text separately inside the central 80% width, clear of faces and platform controls. Check spelling and two-line readability at phone size. Review the mute cut for cause and effect.
4. Build separate ambience, effect and original or licensed score tracks. Place transients at contact, pan toward the source, preserve room tails across cuts and automate gain under foreground cues. Check mono and headphones. Target a true peak below −1 dBTP.
5. Render the timeline with its mix to master.mov. With FFmpeg available, export and inspect using

```sh
ffmpeg -i master.mov -map 0:v:0 -map 0:a:0 -c:v libx264 -crf 17 -pix_fmt yuv420p -c:a aac -ar 48000 -b:a 192k -movflags +faststart final.mp4
ffprobe -v error -show_streams -show_format final.mp4
ffmpeg -v error -i final.mp4 -f null -
```

Watch the export through the last frame. Check framing, continuity, text, lip or action sync, missing frames, abrupt tails and clipping. Fix and rerender failures. Deliver the verified MP4 with runtime and editable timeline location. Label incomplete work explicitly.
