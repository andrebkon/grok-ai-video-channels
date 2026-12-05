# Sand Giants — classic Reel prompt

Use this with a still start frame (Grok Imagine) in Google Flow, frames-to-video, 9:16, one output, Veo 3.1 Lite, 8 seconds. Then extend with [`sand-giants-extend.md`](sand-giants-extend.md).

Replace the `{placeholders}`. Keep the hard constraints; they exist because generations regularly broke them.

## Start frame brief (Grok Imagine)

Vertical 9:16 still, photorealistic handheld smartphone look, bright midday. A yellow dump truck is pouring golden sand onto a giant sand sculpture of a `{animal}` that is already clearly recognizable. On the bank, exactly one man (about 40, short beard, orange reflective vest, white helmet) and exactly one real capybara with a small red scarf, on all four legs. `{setting}`. No text, no logos, no extra people or animals, natural anatomy, nothing deformed.

## Video prompt template

```
Start from this exact frame. Vertical portrait handheld smartphone footage, one continuous shot, no cuts, no slow motion, no freeze frame, no on-screen text, no timer, no numbers, no captions, no music. {setting}, bright hot midday light. Exactly ONE man (the driver: about 40, short beard, orange reflective vest, white helmet), exactly ONE capybara with a red scarf who always stays a real four-legged capybara, never standing up, never duplicated, and exactly ONE giant sand {animal}. Natural realistic anatomy, nothing bizarre or deformed. There is exactly ONE man and exactly ONE real capybara in the whole video from start to end; no other people, no other animals appear.

From the very first frame the yellow dump truck keeps pouring golden sand onto the {animal} sculpture, already clearly recognizable, and it is ALREADY MOVING: {action_at_0s}. At about 0.5 second {early_life_sign}. Around 2 to 3 seconds {mid_event_1}; the man and the capybara react, and the capybara stays on all four legs. Around 5 seconds {mid_event_2}. From 6 seconds to the final frame {final_payoff}, ending at the peak of the action, still moving, never static.

Sound only, no music, no speech: clean crisp audio, deep low truck rumble, soft sand flow, {creature_sounds}, no hiss, no static, no distortion.
```

## Placeholder guide

| Placeholder | What to put | Why |
| --- | --- | --- |
| `{animal}` | One clear species (gharial, crocodile, anaconda, arapaima…) | Recognition in the first second |
| `{setting}` | A specific daytime place with water when possible | Daylight + water outperformed night and fireworks in the log |
| `{action_at_0s}` | Motion already happening (jaws snap, sand "breathes", a wake in the river) | The main drop-off is at 0:01–0:03 |
| `{early_life_sign}` | Eyes open, a hiss, a first splash | A "comes alive" beat around 0.5–1 s |
| `{mid_event_1}` / `{mid_event_2}` | New action that rises, not a pause or a rewind | Mid-clip drop-off appears when the action stalls around 4–6 s |
| `{final_payoff}` | A physical peak toward the camera (splash, lunge, death roll) | The video should end at the climax, not after it |
| `{creature_sounds}` | Species-appropriate sounds plus water and sand | Keep Flow's ambience; do not add a music track |

## Hard rules

- The sculpture must stay in frame. If it dissolves into a sand cloud and vanishes, reject the take and regenerate.
- "Exactly one capybara" and "never stands on two legs" have to be said explicitly.
- No copyrighted characters, no real celebrities, no on-screen text or captions.
- No speech and no music in the generation. Clean up peaks and hiss later with ffmpeg; do not replace the ambience with a commercial track.
