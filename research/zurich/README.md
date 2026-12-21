---
title: "How far could I get rebuilding Zürich at 1:1 scale with AI and Blender MCP?"
description: "I wanted Astra to fill in the gaps in Zürich’s 3D scan using photos. Even a handful of landmarks needed more hands-on review than I’d expected."
date: 2026-12-20
tags: [AI, Blender, 3D]
---
Zürich had already scanned the city in 3D. I figured I could use the scan to get the buildings in the right place at the right size, then give GPT‑6.3 Astra photos and let it model the missing details in Blender through MCP. Eventually I'd be able to walk through the whole city or fly over it at 1:1 scale.

Up close, I wanted to see how deep the carvings went. That meant turning the details in the photos into editable geometry. St. Peter came out surprisingly well on the first try. Across the other landmarks, I had a much harder time getting consistent results.

## Where the models went wrong

Sometimes Astra generated far more geometry than a part needed. Elsewhere I found holes, entire sections missing and elements that didn't line up. Even when the shapes looked right, some of the material choices made no sense to me.

At Zürich Hauptbahnhof, for example, Astra got the stone sections with the round windows right. You could see the profile of the roof in them. The roof itself missed both the curve across the hall and the zigzag of the individual sections. At Fraumünster, Astra put a grey backing behind the clock face where the photo shows bare brick through thin metal supports.

The statues and ornaments gave me the most trouble. I'd give Astra a close-up expecting it to trace the shapes it could see. It often felt like a game of telephone, as if one person had seen the photo and described the statue to someone else who then had to model it. I could recognise the subject, but the closer I looked, the less the details resembled the original.

I was spending enough time comparing individual parts against photos that I couldn't see how I'd ever get through a whole city. I put that goal on hold to see how much of the checking I could build into the modelling process.

## How I build the first version now

I tried several versions of the [reconstruction skill](https://github.com/benedikt90/3D-Modeling-Process/tree/main/skills/reconstruct-building). For each test, I gave a fresh Astra agent one version of the skill and asked it to rebuild the Zürich Opernhaus from scratch. None of the agents saw the previous attempts.

One version did a much better job on the statues along the roof, but the shape of the roof itself was less accurate. I'd have picked the wrong version if I'd only compared the close-ups. I also reran the most promising version to see if I'd just got lucky.

I settled on the version that gave me the closest match overall and the most consistent results across runs. Here's how it breaks down the work.

1. **Find the measurements.** Start with the footprint and elevation data. Look for the most recent suitable survey mesh or 3D scan from the city. Check the date against the photos, especially if the building has been renovated.
2. **Block out the building.** Use the mesh to measure the main volumes, roof ridges and towers. Match Blender cameras to photographs from several sides. Check the silhouette from each one before spending time on ornament.
3. **Work towards the close-ups.** Count window bays, check the depth of the openings, then build the frames and trim. For a statue, trace the silhouette against a close-up and check it from another angle before adding the finer details.
4. **Check the light.** Match the direction of the sun in each photo and check where the model casts shadows. A dark strip under a ledge might be its shadow. Modelling it as a stripe of dark stone would make it stay there all day.

## How I review the next version

Just explaining which ornament I meant could take longer than describing what was wrong with it. Multiply that by all the little fixes on a single building and I couldn't see myself writing it all out.

I knew Astra worked well with visual references. Circling an ornament on the render would tell it where to look. Circling the same ornament in the original photograph would show it what to aim for.

I asked Astra to build Review Studio around that pair of images. What I found most useful was that we could both come back to the same photograph after each revision and check how close we'd got.

![Review Studio with a St. Peter photograph on the left and the Blender render on the right. Paired red circles mark the same windows.](review-studio.webp)

*Reference photo by [Diego Delso](https://commons.wikimedia.org/wiki/File:Iglesia_de_San_Pedro,_Z%C3%BArich,_Suiza,_2023-03-05,_DD_19.jpg), cropped and annotated. Screenshot licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

I start with the first render of a building, pick a camera angle and zoom in on both images together to place the marks. If the two views don't quite line up, I can move the marks independently. I can attach a better close-up and leave a note about what to change or preserve.

The studio uses a depth buffer from the Blender geometry to work out roughly where a mark lands in 3D. It can include the object and material in the review. That's particularly useful when there are twenty similar windows and only one is wrong.

When I finish a review, the studio packages the marked crops, notes and instructions for another agent. The agent copies the model into a new folder, makes the changes and renders the same views again. The parent model and its review stay intact.

That matters when a revision improves the roof figures but gets the roof shape wrong. I can put the photo, previous render and new render side by side, then point the next agent to the exact revision with the better roof. Each round also checks for floating parts and nearly coincident surfaces that flicker as the camera moves, known as Z-fighting.

## Would I do this for the whole city?

At this level of detail, I'm sticking to landmarks for now. Maybe a tool like Meshy would get me further, or maybe I'm making this harder than it needs to be. I'd love to hear from anyone who's found a faster way to build accurate, editable geometry at this scale.

If you're trying this yourself, I'd start by matching a second camera angle and keeping it fixed across revisions. That's how you catch a fix that looks great from the square and makes the building worse from the side street.

I've released the [Blender workflow, AI skill and Review Studio](https://github.com/benedikt90/3D-Modeling-Process). Follow [my Sketchfab profile](https://sketchfab.com/benedikt90) for new Zürich models as I publish them.
