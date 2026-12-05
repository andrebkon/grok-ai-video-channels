# Sand Giants — daily series episode

A softer format used for a daily story with the same two characters: a tiny baby capybara with a small red scarf, and a little girl in a sun hat. No driver, no speech, no giant creature attacking the camera. The point is a short, cute scene with an ending that makes people want the next episode.

This is the 12:00 format under test against the classic 17:00 Reel. Compare them in the learnings log before moving other slots over.

## Start frame brief

Vertical 9:16 still, photorealistic, sunny riverbank in the morning. Exactly one tiny fluffy baby capybara with a small red scarf, on all four short legs, and exactly one little girl in a sun hat. A still sand capybara sculpture can sit in the background. No adults, no other animals. No text.

## Episode prompt template

```
Start from this exact frame. Vertical portrait handheld smartphone footage, one continuous shot, no cuts, no slow motion, no freeze frame, no on-screen text, no captions, no music. Sunny riverbank beach in the morning. Exactly ONE tiny fluffy baby capybara with a small red scarf and exactly ONE little girl with a sun hat; no adults, nobody else. The baby capybara always stays a real baby capybara on all four short legs, natural anatomy, never standing up, never changing shape, never duplicated.

From the very first frame the baby capybara is already {action_at_0s}. Around 2 seconds {beat_2}. Around 4 seconds {beat_3}. From 6 seconds to the final frame {ending_that_invites_a_sequel}, still moving, never static. The sand capybara sculpture stays still in the background. Natural real-time movement, sweet, calm and believable.

SOUND: absolutely NO voice, NO speech, NO words, NO talking, NO narration, NO singing; only the little girl's soft giggles and laughter, gentle river water, light breeze, tiny footsteps on sand. Clean crisp audio, no hiss, no static, no distortion.
```

## Extension template

```
Continue seamlessly from the last frame, same handheld vertical shot, same sunny riverbank, exactly one baby capybara with a red scarf (always on four legs, natural anatomy) and exactly one little girl, no adults. {continuation_and_cute_button}. Still moving until the last frame, never static. SOUND: absolutely NO voice, NO speech, NO words, NO talking, NO narration; only the girl's laughter, gentle river water and soft breeze. Clean audio, no hiss.
```

## Episode rules

- One baby capybara only. If the model duplicates it, do not publish that take. Cut and splice from a clean section, or regenerate.
- No spoken words, even as "cute" dialogue. Laughter and ambience only.
- The ending should feel like a button, not a closed story: a look at the camera, a run toward the sculpture, a hug that is still in motion. Optional on-screen "Day N" was considered; if used, add it in edit, not in the generation prompt (the prompt forbids on-screen text).
- Keep characters visually consistent from day to day (red scarf, sun hat, same riverbank world).
- Caption style can drop the usual "Wait for the…" line and lean on a soft hook plus a question, still in English, with at most five hashtags. See the 5 December baby-capybara caption in [`examples/sand-giants-captions.md`](../examples/sand-giants-captions.md).
