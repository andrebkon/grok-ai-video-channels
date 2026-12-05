# AI video channels with Grok

A solo creator in Brazil runs two AI video channels with [Grok Bot](https://grok.com) agents: scheduled routines, prompt iteration, publishing, and a daily learnings loop. This repository shares the sanitized prompt templates, caption examples, and operating notes behind that setup.

It is a record of a real production pipeline, not a framework or a claim of viral success. The numbers below come from Meta Insights and internal logs as of 5 December 2026 (America/Sao_Paulo). Where a figure was unclear, it was left out.

## The two channels

### Sand Giants (Facebook Reels)

[facebook.com/profile.php?id=61596769136561](https://www.facebook.com/profile.php?id=61596769136561)

Daily AI Reels of giant sand-sculpture animals coming to life, usually beside a recurring capybara (red scarf) and a construction-site driver. In early December 2026 a second format entered the mix: a short daily story with a baby capybara and a little girl.

- Language: short English captions, at most five hashtags
- Every Reel is published with Facebook's AI label
- Typical length today: about 14.9 seconds (8 s generation + a 7 s extension)
- Cadence as of early December 2026: two Reels a day, at 12:00 and 17:00 (America/Sao_Paulo). A third 21:00 slot ran in November and is planned to return from 12 December.

**What the logs actually show (trailing 28 days ending 4 December 2026, read on 5 December):**

- 58,900 views, 37,600 viewers, 263 interactions, 42 new followers
- About 42 total followers as of 3 December 2026
- Roughly 99.8% of views came from people who do not follow the page
- Best single-day total in the log: 24,888 views on 1 December 2026
- Stronger individual Reels in the log include a crocodile (9,315 views), an elephant seal (8,138), a king cobra (7,207), and an anaconda (5,260 in the 17–30 November recap)
- First two weeks (17–30 November): 30,600 views, with week two up 79% versus week one (10,970 → 19,595)
- After the 1 December peak, later Reels often stalled around 230–280 views. Comments have stayed near zero. That gap is part of the work, not something this repo hides.

### Trator Explica (YouTube Shorts)

[youtube.com/@tratorexplica](https://www.youtube.com/@tratorexplica)

Portuguese 3D explainer Shorts, 40–55 seconds, on how heavy machinery, trucks, and farm equipment actually work. Daily idea packets are drafted automatically at 05:00. Each idea is built around a curious question, a hook in the first second, sourced facts (often Brazilian traffic rules or manufacturer specs), and a clear "do not claim" list so the narration stays honest.

This repository does not include Trator Explica view counts. Those numbers were not in the production files used here.

## Daily pipeline

All times are America/Sao_Paulo.

| Time | What happens |
| --- | --- |
| 05:00 | Draft the day's Trator Explica script ideas (usually three, with hooks, narration, and sources) |
| Morning | Read yesterday's Facebook Insights and append notes to a learnings log |
| 08:00 | Generate the day's Sand Giants Reels from those notes |
| 12:00 and 17:00 | Publish, always with the AI label, then share to Stories |
| After publish | Reply to comments when they appear |
| Next morning | Learnings feed the next prompts: which animal, what hook, what to avoid |

```mermaid
flowchart TD
  ideas["05:00 — Trator Explica script ideas"]
  insights["Morning — read yesterday's Insights"]
  log["Update the learnings log"]
  gen["08:00 — generate Sand Giants Reels"]
  frame["Start frame — Grok Imagine"]
  flow["Google Flow — Veo 3.1 Lite, 8s, 9:16"]
  ext["Extend to about 14.9s"]
  clean["ffmpeg — audio cleanup and splice if needed"]
  queue["Posting queue: caption, hashtags, slot"]
  noon["12:00 — publish with AI label"]
  eve["17:00 — publish with AI label"]
  comments["Reply to comments"]
  next["Next day's prompts"]

  insights --> log
  log --> gen
  ideas --> ideasOut["40–55s explainer scripts"]
  gen --> frame
  frame --> flow
  flow --> ext
  ext --> clean
  clean --> queue
  queue --> noon
  queue --> eve
  noon --> comments
  eve --> comments
  noon --> insights
  eve --> insights
  log --> next
  next --> gen
```

### Tools

- **Grok Bot routines** — the daily schedule, the queue, and the learnings loop
- **Grok Imagine** — still start frames; sometimes a short continuation clip when a Flow extension fails
- **Google Flow** — frames-to-video with Veo 3.1 Lite (8 s), then Flow's extend step (~7 s)
- **ffmpeg** — loudness and hiss cleanup; splice a continuation if the extension has to be rebuilt; replace the audio when a continuation adds music. The original Flow ambience is kept. No commercial music.

## Lessons learned

These come from the Sand Giants learnings log, not from theory.

1. **The hook has to land in the first second.** The main drop-off is between 0:01 and 0:03. An empty riverbank or a static truck shot loses people. The sculpture should already be recognizable and already moving.
2. **Leave the payoff unresolved at the start.** Incomplete curiosity ("wait for the splash…") gives a reason to stay until the last frame.
3. **Never end on a still frame.** Motion and sound have to hold through the final frame, at the peak of the action. Early Reels that froze in the last seconds lost the ending.
4. **Daylight, water, and a heavy animal worked better than night, fireworks, or cute-only payoffs.** A night-and-fireworks test (24–26 November) underperformed the daytime formula and was stopped. Christmas-night Reels were weak. Giant predators in water, already acting at 0:00, were the strongest pattern in late November and 1 December.
5. **14.9 seconds beat 8 seconds** once Facebook's monetization floor of 10 seconds was in view. The working method is 8 s in Veo 3.1 Lite plus a 7 s extension. A texture change near the end (sand washing off to reveal real scales) became part of the formula after late November.
6. **Repeating the exact same composition can stall distribution.** After 1 December, even reptile Reels often stopped around 250 views. A test that removed the driver and had the capybara look at the camera did not fix this and hurt average watch time (about 5 s versus 7–8 s on the previous reptile Reels).
7. **Generation constraints have to be written into the prompt.** Models will duplicate the capybara, stand it on two legs, or dissolve the sculpture into a sand cloud. Prompts now say: exactly one of each character, natural four-legged anatomy the whole time, the figure must remain in frame, no on-screen text, no music, no speech.
8. **Captions are short, in English, with a question or a "send this to…" line, and at most five hashtags.** A large on-screen text hook was tested once and did not help in that single sample.
9. **Emotion can increase distribution but can also hurt retention** if the ending is slow. When emotion is used, the first two seconds can be soft; the ending still needs a physical payoff.
10. **The 21:00 slot was consistently weaker** than 12:00 and 17:00, so it was paused in early December to conserve generation credits, with a plan to resume three Reels a day from 12 December.
11. **Always label AI content. Never use copyrighted characters or real people.** Keep the original generated ambience; do not add third-party music.

## Prompt templates and examples

- [`prompts/sand-giants-classic-reel.md`](prompts/sand-giants-classic-reel.md) — the standard giant sand-sculpture Reel
- [`prompts/sand-giants-extend.md`](prompts/sand-giants-extend.md) — the 7-second extension, including the texture-change ending
- [`prompts/sand-giants-series-episode.md`](prompts/sand-giants-series-episode.md) — the cute daily story with the baby capybara and the girl
- [`prompts/trator-explica-daily-ideas.md`](prompts/trator-explica-daily-ideas.md) — the daily Shorts idea packet
- [`examples/sand-giants-captions.md`](examples/sand-giants-captions.md) — real published captions and hashtags
- [`examples/trator-explica-ideas.md`](examples/trator-explica-ideas.md) — sample idea entries, translated into English

Personal data, box file paths, logins, and internal account identifiers were removed. Only public channel links remain.

## Roadmap

- Run the 12:00 slot as a daily episode of the baby-capybara series and keep the 17:00 slot on the classic formula, then compare them in the learnings log
- If the series clearly wins, move more slots to it
- From 12 December 2026, return to three Reels a day if generation credits allow
- After 12 December, and only with an explicit go-ahead, consider a separate page for construction timelapses (a different audience and language than Sand Giants)
- Work on comments and follows — the current gap, not just raw views
- Facebook monetization for this page is invite-only. The page will be past the 30-day mark around 17 December 2026. There is no revenue to report yet
- Keep changing the composition enough that recommendation does not treat every Reel as the same video

## License

MIT. See [LICENSE](LICENSE).
