---
name: pollo-gta-film
description: "Create a Pollo Stories GTA Film from a topic. Vertical third-person mission comedy with original HUD and pursuit staging. Use for planning, directing, editing and rendering this style."
---

# GTA Film

Accept a topic alone. Use [the five-film review](references/review.md) for variations and a worked example. Create original characters, settings, dialogue and sounds. Avoid reproducing scenes, logos or recognizable game assets.

## Direct the episode

The examples range from 30.0 to 45.2 seconds, with 0 landscape and 5 portrait. Default to 30 seconds at 24 fps and 1080×1920. Preserve an explicitly requested format. Check factual claims against primary sources where needed. Choose one central question or desire, one visible change and one final image that answers the opening.

Build an original sunlit street or institutional corridor with readable depth. Place a small custom route indicator low left, a counter high right and one terse objective. Do not import game maps, fonts, sounds or icons.

Keep the protagonist centered low in a trailing camera. Ease the camera around corners a fraction after the turn. Establish the route, interrupt it twice and land on a deadpan consequence. Plant feet, preserve wheel contact and give collisions a recovery beat.

### Timing and continuity

Give the objective two seconds to read before the first obstacle. Update the counter only after contact. Hold the result for at least a second and verify the route graphic turns with the character. The goal must remain clear without bystander speech.

**Sound direction** — Pan bystanders past the camera. Anchor motion with shoes or wheels, use a short original cue when the objective changes and interrupt the action pulse for the result. Brief in-world reactions can punctuate the chase.

The five mixes span -27.8 to -16.1 LUFS integrated. Start near -18.8 LUFS, then check the destination requirements and listening comfort.

## Plan for review

Present the premise, hook and payoff followed by a table. Give every shot a start and end, framing and lens move, subject pose, action and contact point, exact visible words, transition, musical change and timestamped effect. Mark which camera moves and title changes deserve an audible cue. Let routine cuts and subtitle changes pass quietly. Include silence. Budget enough time for a first viewing and make adjacent boundaries meet.

**Voiceover recommendation — NOT SUPPORTED**. The route, HUD and outcome explain the mission. The five films use short in-world remarks, so keep those as incidental reactions and omit an explanatory narrator.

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
