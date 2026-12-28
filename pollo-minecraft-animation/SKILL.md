---
name: pollo-minecraft-animation
description: "Create a Pollo Stories Minecraft Animation from a topic. Voxel adventures with spatial setups, rigid movement and a surprise finish. Use for planning, directing, editing and rendering this style."
---

# Minecraft Animation

Accept a topic alone. Use [the five-film review](references/review.md) for variations and a worked example. Create original characters, settings, dialogue and sounds. Avoid reproducing scenes, logos or recognizable game assets.

## Direct the episode

The examples range from 30.0 to 30.1 seconds, with 3 landscape and 2 portrait. Default to 30 seconds at 24 fps and 1920×1080. Preserve an explicitly requested format. Check factual claims against primary sources where needed. Choose one central question or desire, one visible change and one final image that answers the opening.

Use original square-headed figures, pixel-scale textures and consistent grid units. Pick a bright destination against a dark obstacle or a warm horizon behind a quiet encounter. Keep emissive accents tied to one object.

Show the terrain before the attempt. Swing limbs from rigid pivots. Plant feet on block tops, follow a jump in an arc and hold the landing before the twist. Cut between a readable wide, a square-on face and the revealed hazard. Limit type to a short result if useful.

### Timing and continuity

Use the first quarter to teach the geography and the middle half to cross it. Hold apparent success for half a second before changing one rule. Validate every landing against the same grid, including after reverse cuts.

**Sound direction** — Give each surface its own footfall. Move a low hum with the active object. Thin the rhythm at apparent success and land one brittle hit or soft sparkle on the final change. Short character exclamations may stay in scene.

The five mixes span -25.0 to -21.1 LUFS integrated. Start near -22.6 LUFS, then check the destination requirements and listening comfort.

## Plan for review

Present the premise, hook and payoff followed by a table. Give every shot a start and end, framing and lens move, subject pose, action and contact point, exact visible words, transition, musical change and timestamped effect. Mark which camera moves and title changes deserve an audible cue. Let routine cuts and subtitle changes pass quietly. Include silence. Budget enough time for a first viewing and make adjacent boundaries meet.

**Voiceover recommendation — NOT SUPPORTED**. One film is wordless and the others use varying amounts of character reaction. Keep the geography and reversal readable without a narrator.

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
