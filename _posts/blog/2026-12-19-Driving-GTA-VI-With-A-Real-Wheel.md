---
layout: post
title: "Driving GTA VI With a Real Wheel"
modified: 2026-12-19
categories: blog
excerpt: "Four weeks of reverse engineering GTA VI's cars so a MOZA wheel, pedals, clutch and H-shifter actually work."
tags: [GTA VI, MOZA, reverse engineering, force feedback]
image:
  feature:
date: 2026-12-19
comments: true
share: true
---

Here's what it looks like:

<video src="{{ site.baseurl }}/videos/gtamoza-vi-clip.mp4" controls playsinline preload="metadata" style="width:100%"></video>

# Backstory
I have a MOZA R5 base, an ES wheel, SR-P Lite pedals, and a lot of free time in December. GTA VI is out on consoles only, and the PC scene has been getting the Xbox version running through community runtimes. I dumped my own copy and wanted to drive it with a wheel. How hard could that be.

One rule going in: everything gets built from source. Runtimes, loaders, plugins, the force feedback helper. Every prebuilt DLL I pulled in had to get looked at and approved one at a time. Old console scene habits. I'm not loading some random .dll a Discord user uploaded into a process that has my whole GPU.

Getting the game to run took two weeks by itself. I went through about five runtimes. The first one gave me 5 fps, then 13.8, and at one point everyone's faces stopped loading except hair, eyes and mouths, which was something. I ended up on VODKA, built from source, and left it running overnight. It didn't crash. Good enough.

Then I found GTAMOZA, a force feedback app someone wrote for GTA V. It talks to the wheel just fine. It just has no idea GTA VI exists.

# Finding the car
GTA VI is not GTA V with a new map. It's an ECS. Vehicles are entities with components hanging off an id at `vehicle+0x9c`. None of the GTA V offsets mean anything, and searching the exe for the GTA V material names (`TARMAC`, `SAND_LOOSE`) got zero hits.

I didn't have a decompiler set up, so it was llvm-objdump, a little xref scanner, and a probe plugin. The probe (MozaProbe) hooks the physics and gearbox updates and dumps six 0x1300-byte wheel blobs every frame. A Python script then lines up every float against steering, speed, yaw and pedals to figure out which field is which. I'd drive around and hit F10 to drop markers in the log: "just did road and then sand", "just did grass", "marker, grass, marker, dirt road".

The first plugin injected steering and pedals through the game's own control natives. It was "waaaaaaaay too sensitive." Turns out the app was sending steering as exactly +1 or -1. Bang-bang steering. After that the gas and brake did nothing, then the steering was inverted, and then, finally, it worked.

My brake also read 100% with my foot off it the whole first week. I assumed it was a calibration thing, or a software thing, or the pedal curve. It was mechanical. The pedal was physically stuck.

# Porting ikt
GTAMOZA only ever did force feedback. The good stuff for GTA V, the real gearbox with a clutch, stalling, engine braking, and the assists, lived in ikt's Manual Transmission mod. So the plan became "port everything from ikt." The result is MozaVI, a ViceHook plugin that does what that mod did, but against GTA VI's structures.

It went about how you'd expect:

- The hazards both flickered on for a split second.
- Neutral made the car drive forward.
- The overlay kept disappearing. It was alt-tab the whole time.
- The H-shifter showed up and "everything is fucked up now." Stuck in first. "This was just working yesterday."

I'd also never driven a manual before. Took me one clutch recalibration in Pit House to stop stalling at every light, and now I kind of get why people like it. Also I can't shoot while driving anymore, because I need a hand off the wheel for the controller. Realistic, I guess.

![My ES wheel's button map]({{ site.baseurl }}/images/gtamoza-vi/wheel-map.png)

The button layout went through a lot of revisions. At one point Y was opening and closing my car door. First thing I asked was whether there were two plugins loaded again (ViceHook loads every .asi in the folder, backups included, and that had bitten me before). Not this time. MOZA's diagram has X and Y swapped from the physical buttons.

# The material table
The surface under each tyre matters for force feedback. Gravel should feel different from asphalt. My first pass guessed material ids from drives, and some guesses were bad. Dirt read as asphalt, and dead grass was labeled as kerb.

Turning on the materials overlay crashed the game. So the next idea was: teleport to each unknown surface, point a camera straight down, screenshot it, classify it by eye. That actually worked. We were 75 unknowns in when the game's full material table turned up. 653 materials, keyed by a hash of the name. Every guess got replaced with the real name and the survey got deleted.

# First person, wipers, and the steering wheel
VODKA has a first-person toggle on F7, but it needs the window focused, and it's VODKA's feature, not mine. I wanted the mod to work without patching the runtime. The game keeps its view mode in a u32 at `+0x98` of an object returned from one accessor, and 2 means first person. MozaVI writes it directly now. The camera button on the wheel cycles four modes, and in first person, reversing makes your driver turn around and look out the back.

The in-car steering wheel follows my real rim. It's bone 187 of 371 on the car (`steeringwheel`). The game has no hand-over-hand animation though, so on full lock the hands just kind of stay put while the wheel spins under them.

Wipers have no input control at all. They're automatic in rain. What finally worked was a vehicle control-state enum where 60 is auto, 61 is off and 62 is on. The front ones work. I could park the rear blade, but the wet-glass smear still animates like it's wiping, so the rear one is a ghost. I gave up on that one.

# The wobble
This was most of the last week. On the highway at 55 mph, if I relaxed my hands, the car would drift, the wheel would correct, overcorrect, and then oscillate back and forth until I grabbed it.

![The FFB page in the app]({{ site.baseurl }}/images/gtamoza-vi/ffb-page.jpg)

I recorded drives and looked at the logs. It was about a 1 Hz swing growing from 16 degrees to 99 degrees with my hands off. That's a resonance, and the fix is damping. I added a viscous damper that scales with speed, raised the damper cap, and switched to 1000 degrees of rotation for cars and a 540 degree soft lock for bikes. The bikes were the scooter's fault. Scooter steering values are wild.

Then I went through every force feedback default and asked what a real car does. ikt's defaults are tuned for a fun GTA V, and I wanted realistic. Six numbers came down. Somewhere in there the app also learned to talk to the base directly using the reverse-engineered Pit House protocol, so I don't need Pit House eating CPU in the background anymore.

The crackle I'd been hearing in-game the whole time was SteelSeries Sonar, not the game. Routing the game straight to the headset fixed it. Nothing to do with any of this, but it took me long enough to figure out that it goes in the post.

# Odds and ends
- The handbrake dropped to zero at the very end of its travel. The axis math wrapped around. Then it was all-or-nothing, so it's progressive now.
- Traction control made it impossible to get up a grassy hill from a stop, so it backs off at low speed.
- Pressing the brake in first gear with the engine off started the car and desynced it. Now only the engine button starts the engine, like a real car.
- My old parking brake button is slow motion now. It presses both thumbsticks, which is the game's own toggle.
- I got very sidetracked designing a BLE horn button for the middle of the wheel, so I could palm the horn like a real car. There's a BOM. It's on hold.

# Shipping it
The app had a bunch of GTA V leftovers (cheats, an updater, Story Mode text) that came out. It has a first-run setup wizard now. It finds your mods folder, checks for ViceHook, installs MozaVI, detects your wheel parts, and picks a starting setup based on whether you have an H-shifter.

![The setup wizard]({{ site.baseurl }}/images/gtamoza-vi/setup-wizard.jpg)

It's all at [github.com/Relys/GTAMOZA-VI](https://github.com/Relys/GTAMOZA-VI). That's MozaVI's source, the app, the RE probes and scripts, and the in-game test list. Credit to Goblin_Thug for GTA Moza Drive, which this is built on, and to ikt, whose Manual Transmission mod is where most of the driving model comes from.

If you have a MOZA wheel and GTA VI running on PC, try it and tell me what breaks. I'm sure something will.

If it saved you some time, or you just want to see more weird projects like this, you can toss a few bucks my way on [Patreon](https://www.patreon.com/sylerthecreator) or [Venmo](https://venmo.com/u/sylerclayton). It keeps the hardware budget alive.
