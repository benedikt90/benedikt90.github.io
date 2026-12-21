---
title: "OpenDAO: two days to get it running, three weeks of debugging"
description: "How I used saved games and Wine to test an AI-assisted Rust rewrite of the Dragon Age: Origins engine."
date: 2026-12-20
tags: [AI, reverse engineering, Rust]
---
I wanted to see how far Claude Opus 5.5 could get with reverse engineering. I picked *Dragon Age: Origins* because it's one of my favourite games and I knew I'd enjoy spending time in it again. The idea behind [OpenDAO](https://github.com/benedikt90/OpenDAO) was to rewrite the engine in Rust and run it against the original game assets.

I set Claude up with [REA](https://github.com/morluto/rea) and gave it [xoreos](https://github.com/xoreos/xoreos) as a reference. Special thanks to the **xoreos team** for inspiring OpenDAO. When I tried running *Dragon Age: Origins* in their C++ engine, I could barely get it working. What helped me most with the Rust rewrite was seeing which parts of the game they'd already identified and how those pieces fit together in their engine.

## Two days in, I could play

I was surprised the game even ran without crashing. Entire chunks of geometry were missing, characters stood around in T-poses and the animations that did play sometimes twisted them out of shape. Every so often a UI overlay would take over the screen and refuse to leave.

The hard part was getting a fix to hold up outside the scene where I'd spotted the bug.

I spent a lot of time playing the game to reproduce bugs. I'd go back through the same scene, take screenshot after screenshot and write down exactly what I'd done leading up to the bug. I also had to keep asking the agents to fix issues systematically. Left to their own devices, they'd often patch the one scene I'd shown them and leave the same bug everywhere else.

Early on, I'd downloaded a set of saves from a completed playthrough. That gave me a way to check the same behaviour at different points in the campaign, even in places I hadn't reached myself.

The original game was my test oracle. I set it up under Wine and gave the agents control of both versions. They could load the same save, line up the camera, take screenshots and compare them. That made it cheap to repeat a check that would otherwise have taken hours of play.

## What I wanted to add to Origins

After loading the same saves over and over, one of my favourite additions was a shortcut. I can pick a save in the desktop launcher and go straight to it. The engine also restores ammunition for both weapon sets when loading a save, even when the game left the projectiles out of the file.

I spent a lot longer thinking about what I'd change visually in a game I already loved. The new renderer uses **wgpu**, which I tested on Metal on macOS. It also gives me a route to Windows and Linux, though both still need more testing.

![In the Gnawed Noble Tavern, look at the character’s shadow on the floor and the bottle on the bar.](tavern.jpg)

The shadow follows the character's pose as they move past a local light. The bottle is easy to miss. It uses a new glass shader that handles transparency differently from the original game.

The easiest place to see what changed with reflections is the Eluvian. Look through the centre of the frame and you can make out the arch behind the camera in the second shot.

![Material reflections off. The centre of the Eluvian is a wash of blue.](mirror-off.jpg)

![Material reflections on. The arch on the opposite side of the room appears in the glass.](mirror-on.jpg)

In dialogue, skin gets subsurface scattering and the camera hides foliage that would block the speaker. Outside, the same gust moves vegetation and mist. There's also an optional audio mode that uses room size and surface materials to work out how quickly reverb dies away.

### Frame times before and after tuning

Soft shadows were the most expensive visual addition in two other scenes. I optimised the filter while keeping the sample count and quality setting the same. At 2560 × 1440 on an M1 Max, frame time went from **25.82 to 24.91 ms** in Eamon's dialogue and **17.59 to 17.24 ms** in the tavern. Each figure averages four run medians.

The biggest speedup I found over several rounds of tuning came from a different part of the engine. Reusing character appearances the engine had already parsed cut median CPU time per frame by more than half at Denerim City Gates.

| Scene | Median before | Median after | Reduction |
| --- | ---: | ---: | ---: |
| Denerim City Gates | 41.70 ms | 19.46 ms | 53% |
| Landsmeet | 39.56 ms | 25.36 ms | 36% |

Those are [comparisons between OpenDAO builds](https://github.com/benedikt90/OpenDAO/tree/main/showcase/performance). Wine measures timing differently, so I wouldn't use these numbers to claim a speedup over the original game.

## What three weeks of debugging taught me

I spent about three weeks chasing bugs. Claude ran almost continuously for two weeks, apart from repeatedly burning through my Pro allowance. I delegated a lot of investigation and implementation to smaller models to keep it affordable. My rough estimate so far is five million tokens, with the larger-model work split about 60/40 between Opus and Astra 6.2 and 6.3 combined.

I reviewed the changes myself and had Claude and the other models cross-check each other's work. The most useful thing I could give them was a test they could repeat. For a bug that shows up in several scenes, I’d now start with two saves, one to reproduce it and another to check whether the fix works elsewhere.

## Why I'd do it again

I'm proud of how OpenDAO turned out. When I started two different origin stories with different classes, both openings felt like the game I remembered. Even after all those tedious hours reproducing bugs, I'm still in awe of how much the models got working in the first two days.

I went in wondering how good they were at reverse engineering. Now I keep thinking about all the great games hardly anyone plays anymore. What could a handful of dedicated fans do with tools like these?

For some games, a mod or a community remaster might be enough to get people playing again. For others, the most worthwhile project might be recompiling the game for modern hardware so the next person who falls in love with it can still play it ten years from now.

## Trying OpenDAO

**You need your own installed copy of Dragon Age: Origins.** OpenDAO ships no game assets or saves.

[Build and run OpenDAO](https://github.com/benedikt90/OpenDAO#build-and-run) · [Screenshot gallery](https://github.com/benedikt90/OpenDAO/blob/main/showcase/README.md)

Based on the two origins I've started and the later saves I've tested, I'm fairly confident you can play through the main campaign with a few bumps along the way. I haven't done a full playthrough myself, though. Some quest branches, add-ins and saves still have bugs, so back up your saves. If you track down a bug and fix it, I'd love a [pull request](https://github.com/benedikt90/OpenDAO/pulls).

[Upstream contributors](https://github.com/benedikt90/OpenDAO/blob/main/UPSTREAM-AUTHORS)

Thanks also to Aleksei Tovkachev and the [Dragon Age Save Editor contributors](https://github.com/AlekseiTovkachev/dragon-age-save-editor) for the save-field and identifier reference.

The game and assets shown here belong to their respective rights holders. This independent project has no affiliation with or endorsement from BioWare or EA.
