---
title: "Agentic coding in Monkey C: a Hokusai watch face and a Morse transmitter for Garmin"
description: "Two Connect IQ apps built with agentic coding in a niche language, under tight constraints on power, screen and hardware APIs."
date: 2026-11-27
lastmod: 2026-11-29
slug: garmin-apps-monkey-c-agentic-coding
tags: [Agentic coding, Connected devices]
keywords: [Garmin, Connect IQ, Monkey C, watch face, Morse code, agentic coding, power budget]
tldr: "A coding agent is useful even in a niche language like Monkey C, as long as measurements and tests keep it on track: a power budget measured in the simulator, unit tests, a hardware prototype before any design. The result: a watch face showing tides and today's tasks, and a Morse transmitter using the watch's flashlight."
problem: "Building apps for a Garmin watch, in a poorly documented language, on hardware where every millisecond of computation and every pixel counts."
context: "Two personal Connect IQ projects for the fēnix 7, built in November 2026 with agentic coding."
constraints:
  - "Strict power budget for the watch face in low-power mode"
  - "Screens from 240 to 280 pixels, fonts rendered without anti-aliasing"
  - "Flashlight API missing on some models that do have a light"
  - "No sensitive data or key in the repository"
stack: [Monkey C, Connect IQ SDK, Python, Open-Meteo Marine, SwiftUI, Claude Code]
outcome: "A three-style watch face that uses about 7.7 ms of computation per second in low-power mode, against a limit of roughly 30 ms, with 10 automated tests; and a Morse transmitter with a catalogue of 75 CRR messages, an on-watch editor and an iPhone companion app. LED tested on the watch; iPhone companion still to build, Connect IQ Store release to come."
faq:
  - q: "Can you use a coding agent to program a Garmin watch?"
    a: "Yes, as long as it is kept on a short leash. For these two apps in Monkey C, the Connect IQ language, the agent worked with ways to check every step: builds for several watch models, unit tests, measurements in the simulator, and design documents written before the code."
  - q: "How do you show tides on a Garmin watch face?"
    a: "A watch face cannot call the internet every minute. A background task queries the free Open-Meteo Marine API every three hours and stores high and low tides; the watch face then computes the current level between two extremes. These tides are indicative and not for navigation."
  - q: "Can a Garmin watch send Morse code with its flashlight?"
    a: "On models whose flashlight is exposed to apps, yes, through the Connect IQ flashlight API. Not every watch with an LED offers it, so the app checks that the light really turns on and otherwise falls back to a white screen with the backlight. It complements regulatory distress equipment; it does not replace it."
---
A coding agent holds up even in a language almost nobody writes, as long as you give it guardrails. I designed two
Connect IQ apps in Monkey C for a Garmin fēnix 7, keeping the agent in check with measurements and tests: a watch face
showing tides, weather and today's tasks within a measured power budget, and a Morse transmitter that blinks the
watch's flashlight.

## One watch, two obsessions

The first idea: a watch face that tells you everything at a glance. Weather, pressure, sun, moon, tides and today's
to-do list, on a screen the size of a coin.

The second: sending Morse code with the watch's flashlight. An SOS, or one of the procedure messages from the French
maritime radio operator certificate, on a fēnix 7X Pro that happens to have an LED.

The playground is Monkey C, Garmin's in-house language. Scattered documentation, few examples, unforgiving hardware.
Exactly the kind of place where a coding agent left to itself starts improvising.

## The watch is watching you

**Every millisecond counts.** In low-power mode, the watch measures how long the face spends computing. Above roughly
30 ms per second on average, it switches off the seconds display, no discussion. Every line you draw has a price.

**The screen smooths nothing.** The fēnix 7 renders custom fonts without anti-aliasing: nice curves turn into
staircases. And it all has to fit three screen sizes, from 240 to 280 pixels.

**The internet is an occasional thing.** A watch face cannot hit the web every minute. Tides and tasks arrive through
a background task, at a fixed interval.

**The flashlight doesn't always obey.** The API that turns on the LED doesn't exist on every watch that has one. On
some models it politely answers "not supported". Designing the whole Morse transmitter before checking would have been
building on sand.

## The shortcuts I left alone

| Tempting shortcut | Why I didn't take it |
|---|---|
| Let the agent code without measuring | You blow the power budget without noticing, or break a screen model |
| Stick to the watch's built-in fonts | Goodbye Bauhaus and Hokusai styles |
| A regular keyboard to type Morse | Painful on a button watch: replaced by a word carousel |

## The "36 Views of the Hour" face: the sea rises with the real tide

```text
ServiceFond (background, every 30 min) ─► today's tasks (Gist); Open-Meteo tides (every 3 h)
                     │
Donnees ─► sensors, Garmin weather, sun, computed moon, tides, tasks
                     │
FaceView ─► chosen style: Tactical │ Bauhaus │ Hokusai (sea at the real tide level)
```

Three styles share the same data. The most delightful one is Hokusai: the drawn sea rises and falls with the real
tide, computed between the last and the next high or low water. The sun follows its course, and a shark creeps toward
a boat as the minutes go by. Today's tasks come from a Gist fed by an iPhone shortcut.

To fight the pixel staircases, two Python scripts generate the fonts and pre-smoothed digits for each palette.
Measured in the simulator: about 7.7 ms of computation per second in low-power mode, roughly four times under the
limit. Ten automated tests guard task parsing and tide computation.

## The Morse transmitter: first, check that the light turns on

```text
MorseCodec (text → on/off segments, tested) ─► Emitter (state machine, absolute deadlines)
                                                    │
                            SwitchingOutput ─► LED flashlight │ fallback: white screen + backlight
```

The very first deliverable wasn't the app. It was a prototype of a few lines, just to measure the flashlight's latency
and regularity. Once that question was settled, the rest could follow.

The codec follows the PARIS timing standard: 6 words per minute by default, i.e. 200 ms per unit. So the rhythm never
drifts, each signal targets an absolute deadline rather than a relative delay. And if the light doesn't really turn on,
the output switches by itself to a white screen with the backlight.

Inside: a catalogue of 75 messages from the CRR, the French restricted maritime radio operator certificate (distress,
single-letter signals, procedure), a token-based editor on the watch, settings synced with the phone, and an iPhone
companion app in SwiftUI. It comes on top of the VHF radio, the distress beacon and the regulatory lights, never instead
of them.

## On the wrist

A three-style watch face running on the fēnix 7, 7S and 7X with a measured power margin, and a complete Morse
transmitter on the watch side. Both repositories document their design and maintenance.

The LED was tried on the real watch, and it works very well. Next step: building the iPhone companion; the Connect IQ
Store release hasn't happened yet.
