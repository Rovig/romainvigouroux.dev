---
title: "I invited my friends over to do the cleaning"
description: "My Roborock S7 can be driven from my guests' phones: a web page on a Raspberry Pi 4, no app or account, that works around the robot's limits."
date: 2026-12-13
slug: friends-cleaning-roborock-s7
tags: [Connected devices, Software architecture, Agentic coding]
keywords: [Roborock S7, Roborock remote control, drive a robot vacuum, Raspberry Pi 4, python-roborock, agentic coding, home automation]
tldr: "I made my Roborock S7 drivable from my guests' phones: a web page served by a Raspberry Pi 4 on the home Wi-Fi, with no app and no account. It works around the robot's limits, since it doesn't vacuum while remote-controlled, and it already takes a game controller."
problem: "Driving a Roborock S7 like a remote-control car from any phone in the house, even though the robot doesn't vacuum in remote-control mode."
context: "Personal project at home: a Roborock S7, a Raspberry Pi 4 and the home Wi-Fi."
constraints:
  - "Nothing for guests to install: no app, no account"
  - "The S7 doesn't vacuum in remote-control mode and tops out at 0.29 m/s"
  - "The robot stops on its own if the phone drops out"
  - "No password on the page, so local network only"
stack: [Roborock S7, Raspberry Pi 4, Python, aiohttp, python-roborock, evdev, JavaScript, systemd, pytest, Playwright, Claude Code]
outcome: "A Roborock S7 that can be driven from any phone, keyboard or USB controller in the house, covered by 351 tests and 100% coverage."
faq:
  - q: "Can the Roborock S7 vacuum while you drive it?"
    a: "No. In remote-control mode the S7 moves without vacuuming, even in the official app. The page works around this with “Vacuum here”, which starts a 1 to 3 meter clean around the robot, and with zones drawn on the map with a finger."
  - q: "Do you need to root the robot or install an app?"
    a: "No. The robot stays stock, paired in the Roborock app. A Raspberry Pi 4 serves a web page on the home Wi-Fi, and guests open it in their browser."
  - q: "Does driving go through the Roborock cloud?"
    a: "Only partly. The account and the map go through Roborock's servers. Driving and cleaning orders travel locally, over the home Wi-Fi."
  - q: "What happens if the phone loses Wi-Fi while driving?"
    a: "The robot stops in under a second. Each move order lasts 0.6 seconds at most and is only renewed while someone is pushing the joystick."
  - q: "Which game controllers work?"
    a: "Controllers that Linux recognizes, plugged into the Raspberry Pi over USB: Xbox, PlayStation or 8BitDo. Buttons are read by position, whatever the brand. A wireless controller is the next step."
draft: false
---
Housework is something humanity has done since prehistoric times without ever learning to enjoy it. My solution:
invite my friends to do it at my place. My Roborock S7 can now be driven like a remote-control car, from a phone, a
game controller or a keyboard, through a web page served by a Raspberry Pi 4 and built with agentic coding.

Don't worry, I don't hand them a broom. That would be rude. I hand them a controller.

Agentic coding means building software by steering a coding agent: I write the specification and set the
guardrails, the agent writes the code, and the tests have the final word. Here is the setup.

## The concept: Tom Sawyer, smart-home edition

In Mark Twain's novel, Tom Sawyer has to whitewash a fence. He convinces his friends it's a privilege, and they pay
him for the chance. I simply swapped the fence for a living room, and the paint for crumbs.

The setup has three parts:

- **A Roborock S7**: the employee.
- **A Raspberry Pi 4**, a computer the size of a credit card: the foreman. It hosts a web page on the home Wi-Fi.
- **The guests**: the workforce, equipped with their own phones.

No app to install, no account to create. The Wi-Fi password doubles as the party invitation: connect, open the page,
take the wheel.

When one guest is driving, everyone else sees “Someone is driving from another screen”. A button lets them take
over. Without meaning to, I have invented a brand-new way for friends to fall out.

## The kit handed to every guest

A good boss provides the tools. Here is the kit, available as soon as you join the Wi-Fi:

- **A floor plan of the flat.** Each room has its own color. Tap the kitchen and the hallway, and the big button
  becomes “Clean Kitchen and Hallway”. Even the guests who can never find the bathroom find their way.
- **A joystick on the phone.** Slide it to move, let go to stop. Purists get WASD or the arrow keys.
- **A controller plugged into the Pi**, for those who grew up with a console.
- **The “Vacuum here” button.** Drive the robot to the scene of the crime, and it cleans a 1 to 3 meter square
  around itself.
- **Zones drawn with a finger.** A rectangle under the sofa, and the robot heads there on its own.
- **“Vacuum everything, no water”.** For the evenings when nobody wants to own the mop.
- **Voice and volume**, picked from Roborock's official voices.

## Under the hood, a single service talks to the robot

The whole thing has three tiers: the home and its screens, the Raspberry Pi, and Roborock. At the center, a single
service talks to the robot. Ten connected guests put no more load on it than one.

```text
HOME, ON THE WI-FI
┌─────────────────────────┐  ┌────────────────┐  ┌┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┐
│ Phone or computer       │  │ USB controller │  ┆ Bluetooth     ┆
│ map, joystick,          │  │ Xbox, PS,      │  ┆ controller,   ┆
│ settings                │  │ 8BitDo         │  ┆ soon          ┆
└────────────┬────────────┘  └────────┬───────┘  └┄┄┄┄┄┄┄┬┄┄┄┄┄┄┄┘
             │ HTTP                   │ evdev            ┆
RASPBERRY PI 4, SYSTEMD SERVICE       │                  ┆
┌────────────▼────────────┐  ┌────────▼──────────────────▼───────┐
│ Web server (aiohttp)    │  │ Controller reader                 │
│ page and API: /robot/   │  │ reads buttons and sticks          │
│ rejects outside         │  │ each order lasts 0.6 s at most    │
│ domain names            │  │                                   │
└────────────┬────────────┘  └─────────────────┬─────────────────┘
             ▼                                 │
┌─────────────────────────┐◄───────────────────┘
│ ROBOT SERVICE           │──► PNG map, one color per room
│ only path to the robot  │──► Voice catalog, kept 6 h
│ status every 3 s        │◄─► SD card: session, cache, settings
│ checks that runs start  │
└─────────┬─────────────┬─┘
ROBOROCK  │ local       │ cloud
┌─────────▼────────┐ ┌──▼─────────────────────┐
│ Roborock S7      │ │ Roborock cloud         │
│ orders, status   │ │ account and map (MQTT) │
│ on the Wi-Fi     │ │ voice list (HTTPS)     │
└──────────────────┘ └────────────────────────┘
```

Each tier can be swapped without touching the others. A new controller only concerns the controller reader. Another
Roborock model mostly concerns the robot service. The diagram therefore carries over to other robots and other
remotes.

On the technical side, the page is plain HTML, CSS and JavaScript, with no framework. The server runs on Python, with
aiohttp and the open-source [python-roborock](https://github.com/Python-roborock/python-roborock) library. The
controller reader uses evdev, the Linux interface for game controllers and keyboards.

Everything is covered by **351 tests**, 298 in Python and 53 in a real browser, with 100% coverage. I set the
project's rules in an instructions file that the coding agent applies on every change. The page also rejects outside
domain names.

## The safety briefing handed out at the door

Handing a robot to friends after drinks calls for a few guardrails. The golden rule: if nobody talks to it any more,
it stops.

- Each move order lasts **0.6 seconds at most**. While someone pushes the joystick, a new order goes out every
  200 milliseconds.
- Let go of the joystick: a stop order goes out at once.
- The phone loses Wi-Fi or switches off: no more orders, so the robot stops in under a second.
- After 2 minutes without movement, the page ends remote control.

The worst case is therefore a motionless vacuum in the middle of the living room. By the end of the evening, it
blends right into the décor.

## The S7's limits, and how the page works around them

The S7 is an excellent vacuum. As a racing driver, it is far less convincing. Here is what it refuses to do, and how
the page copes.

| Robot limit | What it changes | What the page does |
|---|---|---|
| It doesn't vacuum while driving | Remote control only moves the robot, even in the official app | “Vacuum here” and drawn zones take over |
| Capped speed | 0.29 m/s at most, barely 1 km/h: a highly motivated snail | “Fast” mode uses the whole budget |
| It gets bored quickly | It leaves remote control by itself after about forty seconds without orders | The page closes the driving panel |
| It takes a moment to leave remote control | Meanwhile, it ignores cleaning orders | The page waits until it has left, then checks that it starts |
| Fixed-size spot clean | The robot's own button cleans about 1.5 m, no more | “Vacuum here” sends a zone of 1 to 3 meters |
| Locked voices | Since the S6, Roborock signs its voice packs: no custom phrases unless you take it apart to root it, that is, gain full control of it | A choice of official voices, plus volume control |
| The cloud is still needed | The account and the map go through Roborock's servers | Orders, on the other hand, travel locally over the Wi-Fi |

## Next step: a proper wireless controller

For now, you drive with a phone, a keyboard, or a controller wired to the Pi. Soon, I will be driving with another
controller, a wireless one. The day it gets passed from hand to hand, cleaning officially becomes a party game.

The page is already ready. It recognizes on its own the controllers Linux knows, over USB or Bluetooth: PlayStation,
recent Xbox models, 8BitDo. That is the whole point of the “controller reader” tier in the diagram: you change the
controller without touching anything else.

Controls follow button positions, whatever the brand:

- **The bottom button** starts and stops driving.
- **The left stick or the D-pad** drive the robot.
- **Holding a trigger** switches to fast mode.
- **Start**, while driving, triggers “Vacuum here”.
- **The top button** sends the robot back to its dock, **the left one** makes it ring.

All that will be left is to find guests. That will be, by far, the hardest part of the project.

## How to host the same party at your place

No need to root anything or open up the robot. The shopping list:

- **A Roborock paired in the Roborock app** (not Xiaomi Home). Tested here with an S7.
- **A Raspberry Pi 4**, with Python 3.11 or newer.
- **The open-source [python-roborock](https://github.com/Python-roborock/python-roborock) library**, unofficial,
  the one Home Assistant uses.
- **Friends with a smartphone.** A USB controller as a bonus.

One serious detail: the page has no password. It is made for the home Wi-Fi and must never be exposed to the
Internet. Otherwise, it won't be your friends doing the cleaning any more.
