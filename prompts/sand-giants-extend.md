# Sand Giants — extension prompt

After the 8-second Veo 3.1 Lite clip, use Flow's extend step for about 7 more seconds (target total around 14.9 s). Continue from the last good frame, same shot, same characters.

## Template

```
Continue seamlessly from the last frame, same handheld vertical shot, same {setting}, the same one man in the orange vest and white helmet and exactly one capybara with a red scarf on all four legs, the yellow truck still on the bank. The golden sand washes off the giant {animal} and reveals real {skin_or_scales} underneath while it keeps its exact shape. Then {extension_action}, ending at the peak of the motion, still moving, never static. The capybara stays a real four-legged capybara, never standing up, never duplicated. Natural, realistic, nothing bizarre. Clean audio, no music, no speech, no hiss: {creature_sounds}.
```

## Notes from production

- The texture change (sand washing off to reveal real skin or scales) was added after late November, following a pattern that performed well in the niche: the creature "graduates" from sculpture to living animal without changing shape.
- Flow's extend step can replace the original 8-second clip in the project, so a bad extension is not always cheap to retry from the short take. If the extension fails, a practical fallback has been: continue from the last good frame with a short Grok Imagine video, splice it with ffmpeg, and, if that continuation added music, replace the audio with the original Flow track.
- If the model duplicates the capybara or stands it up, cut the bad section or regenerate. Do not publish a take with two capybaras or broken anatomy.
- Keep motion going through the last frame. An extension that calms down or freezes loses the ending.
