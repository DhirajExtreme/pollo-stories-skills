---
name: pollo-fruit-story
description: "Create a Pollo Stories Fruit Story from a topic. Fruit-headed 3D characters in short dialogue-led reversals. Use for planning, directing, editing and rendering this style."
---

# Fruit Story

Accept a topic alone. Use [the five-film review](references/review.md) for variations and a worked example. Create original characters, settings, dialogue and sounds. Avoid reproducing scenes, logos or recognizable game assets.

## Direct the episode

The examples range from 30.1 to 36.8 seconds, with 3 landscape and 2 portrait. Default to 30 seconds at 24 fps and 1920×1080. Preserve an explicitly requested format. Check factual claims against primary sources where needed. Choose one central question or desire, one visible change and one final image that answers the opening.

Keep recognizable peel texture, leaf orientation, wardrobe and height stable. Light the human setting naturally. Use a two-shot for relationships and close singles for a misunderstanding. Choose portrait for intimate exchanges or wide for ensemble comedy.

Open on a loaded question. Cut on eyelines, not every syllable. Put the evidence in a brief hand insert, then hold the listener before revealing the answer. Stems lag behind turns. Caption exchanges below chins, leaving the decisive prop clear.

### Timing and continuity

By second four establish who wants what. By the midpoint show the clue without explaining it. Leave the final quarter for the answer and a silent reaction. Check the clue remains readable on a phone and the fruit identity survives every angle.

**Sound direction** — Let room tone establish the location. Lower a small dramatic pulse before the evidence, isolate its physical sound and delay the closing chord until the expression changes.

The five mixes span -21.4 to -18.6 LUFS integrated. Start near -20.4 LUFS, then check the destination requirements and listening comfort.

## Plan for review

Present the premise, hook and payoff followed by a table. Give every shot a start and end, framing and lens move, subject pose, action and contact point, exact visible words, transition, musical change and timestamped effect. Mark which camera moves and title changes deserve an audible cue. Let routine cuts and subtitle changes pass quietly. Include silence. Budget enough time for a first viewing and make adjacent boundaries meet.

**Voiceover recommendation — SUPPORTED**. Write short exchanges with distinct roles. Character speech creates the initial assumption and changes its meaning. Avoid an outside narrator.

Write the complete script in spoken beats with speaker names, pauses and emphasis. Read it against the board. Ask “Would you like to record and upload your own voiceover for this video?” If yes, wait for the recording and identify any missing takes. If declined, use an approved local voice when available or explain which recording or voice tool is needed. Respect existing takes and project voice defaults. Never imitate a reference performer.
   
Transcribe the final take locally, check wording and mark line starts, stresses and breaths. Uploaded speech overrides the draft. Move cuts, expressions, captions, music dips and effects to those markers. Extend holds or regenerate short shots instead of squeezing words.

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
