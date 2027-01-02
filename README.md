<div align="center">

# Fractalis

**Fly through fractals. Land on planets. Drive where no road could be. Invent shapes nobody has seen before.**

[Downloads](https://github.com/VinceCrusty/Fractalis/releases) · [Discussions](https://github.com/VinceCrusty/Fractalis/discussions) · [Report a bug](https://github.com/VinceCrusty/Fractalis/issues/new)

</div>

<a href="docs/images/soft-mandelbox-torus.jpg"><img src="docs/images/soft-mandelbox-torus.jpg" width="520" alt="Soft Mandelbox Torus, a blue interior of nested, ribbed arches"></a>

*Inside **Soft Mandelbox Torus**. On PC, type the name of any gallery world pictured here into the search box to visit it.*

Fractalis turns mathematical formulas into places. Fly toward a tiny gap in a wall and **Auto Scale** shrinks you as you approach, until the gap opens into a canyon of its own. Land on a ledge, climb a ridge, or change the formula and watch the landscape rebuild around you. The fractals aren’t stored as 3D models. The graphics card works them out again for every frame, on your monitor or in your headset.

**What you can do**

- **Explore** hundreds of 3D fractals, or zoom into 2D sets such as Mandelbrot far beyond ordinary number precision
- **Travel** from a galaxy to a star system, down to a generated planet with oceans, forests and caves, and on to its moons
- **Invent** new shapes. **Formula Forge** writes and tests formulas of its own, and **Song fractals** lets your music write them. Or write one yourself in a small text file and watch it become a world
- **Move** by free flight, on foot, by climbing with your hands in VR, with a jetpack, or on a pair of wings. Under water, a jet pulls you along
- **Wear a body** in VR, with a suit, gloves, switches on your arms and a small display on the back of your hand
- **Get anywhere** with a grappling hook, a portal tool and magnetic boots that hold on walls and ceilings
- **Pilot** a spaceship from its cockpit. The instruments read your real flight, and in VR you take the stick and the throttle in your own hands. Or fly it from behind, land, step out and walk around it
- **Drive** a V8 buggy with afterburner and jump booster over fractals, planets and moons. Switch on its magnetic wheels and it drives up the wall and along the ceiling
- **Race** buggies through loops inside a fractal, or fly through glowing rings that Fractalis lays through the world you are in
- **Build** your own look with materials, plants, animals, weather, water and light. Turn a fractal into glass, wax or gemstone, let fur grow on it, set it on fire or call up a thunderstorm
- **Touch** it. Leave gold where your hand has been, clap to hear how large the cave is, or stroke a wall until it purrs
- **Keep** what you find as a saved world, a photo, a 360° panorama or a video. In VR, put a camera into the world and let it film you

| <a href="docs/images/ship-maelstrom.webp"><img src="docs/images/ship-maelstrom.webp" width="285" alt="A white and red shuttle, seen from behind, flies through a tunnel of blue, foaming waves"></a> | <a href="docs/images/buggy-caverns.jpg"><img src="docs/images/buggy-caverns.jpg" width="285" alt="A white and orange buggy with open wheels on the green, veined floor of a cave"></a> |
| :--- | :--- |
| **[The shuttle](#spaceship)**, flown from behind through **Maelstrom**. | **[The buggy](#buggy)** in Opaline Caverns. |

> **Free at launch · First public build coming soon**  
> Look for your platform under **Assets** on the [Releases page](https://github.com/VinceCrusty/Fractalis/releases). Fractalis loads **Community worlds** packs automatically. Neither those packs nor GitHub’s “Source code” archives install the app.

| <a href="docs/images/wings.webp"><img src="docs/images/wings.webp" width="285" alt="A flier in VR looks along a wing of brown leather on dark struts, with forest and snowy mountains below"></a> | <a href="docs/images/water-jet.webp"><img src="docs/images/water-jet.webp" width="285" alt="A swimmer holds the handles of a brass and teal water jet with both gloves and glides over a reef between glowing vents, corals and fish"></a> |
| :--- | :--- |
| **[Wings](#wings)** for both arms, in VR. | **[The water jet](#water-jet)** for both hands, in VR. |

| <a href="docs/images/cinder-nave.webp"><img src="docs/images/cinder-nave.webp" width="285" alt="Flames climb the columns of a dark hall and sparks drift through the air"></a> | <a href="docs/images/blacklight-reef.jpg"><img src="docs/images/blacklight-reef.jpg" width="285" alt="Blacklight Reef: rounded pillars and boulders with veins that glow turquoise and violet in the dark"></a> |
| :--- | :--- |
| **[Fire](#fire)** in **Cinder Nave**. | **[Colors that glow under black light](#new-skins-for-a-fractal)** in **Blacklight Reef**. |

> [!WARNING]
> **Fractalis is hard on graphics cards.** The cost changes enormously from world to world, and even between two viewpoints in the same world. A scene that runs smoothly on one card can crawl on another, especially in VR. Read [Before you fly](#before-you-fly) for the settings that help most.

**Start here** · [Before you fly](#before-you-fly) · [First flight](#first-flight) · [Finding your way around](#finding-your-way-around)  
**Explore** · [Worlds](#worlds-and-collections) · [2D deep zoom](#2d-deep-zoom-and-3d-exploration) · [Planets](#planets-moons-and-galaxies) · [Movement](#flight-walking-and-climbing) · [Your body](#your-body-in-vr) · [Wings](#wings) · [Water jet](#water-jet) · [Spaceship](#spaceship) · [Buggy](#buggy) · [Buggy race](#buggy-race) · [Controls](#controls)  
**Create** · [Generator](#generating-a-world) · [Formula Forge](#formula-forge) · [Own formulas](#own-formulas) · [Evolution](#fractal-evolution) · [Editing](#editing-the-fractal) · [Materials](#materials-and-wildlife) · [Skins and fire](#new-skins-for-a-fractal) · [Lighting](#light-weather-and-water)  
**Listen and record** · [Sound](#music-and-sound) · [Song fractals](#song-fractals) · [Photos and video](#photos-and-video)  
**More** · [Graphics](#graphics-and-comfort) · [Quest](#standalone-quest) · [Community](#community) · [Help](#help-and-feedback)

## Before you fly

### What to expect from your PC

Fractalis for Windows needs a 64-bit system and a graphics card with Direct3D 11 support. It is developed on high-end NVIDIA cards, and there is no tested minimum specification yet. The card matters most. On a laptop with two graphics cards, Fractalis picks the fast one by itself. Please treat the first sessions on your machine as an experiment.

- **Some worlds are far heavier than others.** Deep interiors, many iterations and fine detail close to the camera cost the most. Wild Mode and Formula Forge can produce formulas that bring even a fast card to its knees
- **VR costs more than the desktop.** The headset needs two images, many times per second. Try a new world on the desktop first if you are unsure
- **Full load means heat and noise.** Expect fans to spin up. On a laptop, plug in the charger and give it some air
- **The first launch takes longer.** Fractalis unpacks shaders and images during the intro. Keep about 1 GB free for this cache. Later launches reuse it, and what older versions left behind is cleaned up by itself
- **The first start asks two things.** Choose English or one of 16 other languages, then let the short graphics benchmark run. You can watch it measure your card, and it sets the graphics options to match. Everything can be changed later under **Settings**
- **Updates come to you.** At launch, Fractalis looks for a newer version and offers it together with a list of what is new. Only the parts that changed are downloaded, and damaged or missing files are repaired on the way. After an update the list is shown once in full. **What is new** on the **Settings → Language** page brings it back. You can switch the reminder off
- **New formulas start slow.** After you open a fresh find, a background process builds a faster version for your card. This can take from a few seconds to over a minute. Wait for **GPU optimized** before you judge the speed

### If it stutters

Work through this list from the top and change one thing at a time.

1. Back away from the surface or leave the narrow interior. If the frame rate recovers, the view was the problem
2. Lower the iterations under **Fractal → Shape**. Fewer iterations mean less fine detail and less work per pixel
3. Under **Settings → Graphics**, press the **A** beside **Detail level**, **Sun shadows** and **View distance**. Fractalis then balances the three and the size of the picture for your card. By hand, lower the detail level first, then the shadows
4. On supported NVIDIA cards, switch on **DLSS** and **Variable Rate Shading** there as well
5. In PC VR, set **Adaptive VR** to **Balanced** or **Performance**. The image gets softer under load and the motion stays smoother
6. Lower the plant density under **Environment → Flora & Fauna**, or keep **Auto detail** on
7. Turn off **Audio reaction** if it makes the shape swell. That effect can cost about 1.5 to 2 times the normal rendering time

Fractalis keeps a note of worlds that run badly in `Slow Worlds.log` inside `%LOCALAPPDATA%\Fractalis`. Attach it to a [bug report](https://github.com/VinceCrusty/Fractalis/issues/new) if a world is far slower than its neighbors.

### Comfort and safety

- **New to VR?** Begin with slow flight and short sessions. Fast turns, scale changes and the jetpack can cause motion sickness. Take the headset off as soon as you feel unwell
- **Sensitive to flashing or fast-changing images?** Fractal detail can shimmer, and **Song fractals** and **Audio reaction** change the picture in time with the music. Leave them off if such images affect you
- **Narrow the view.** **Settings → Movement → Comfort → Motion vignette** darkens the edge of the picture while you move or turn in VR. Raise it if fast flight unsettles you, or set it to zero if you never need it
- **Save before you experiment.** **Worlds → My Worlds → Save current world** keeps both the scene and your viewpoint

## First flight

Fractalis runs on **Windows desktop**, in **PC VR through OpenXR**, and in a separate **standalone Meta Quest 3** edition. This guide follows the PC menus. Menus, features and worlds differ on Quest. See the [Quest section](#standalone-quest).

1. Open **Worlds → 3D Worlds**. Try **Palladium Labyrinth** for a trip inside a structure. The magnifying glass in the title bar searches worlds and settings
2. Press the circle with a dot in the title bar (**Find interior in fractal**). The app searches for an opening with room for the camera and adjusts your scale. Press it again for a different starting point
3. Switch on **Auto Scale** and fly toward a small opening. Watch the features around its rim grow into structures large enough to fly through. Stop moving to inspect the details
4. Open **Scene → Sun orbit** and let the shadows move across the walls. For a completely different view, try **Dark Mode** and throw a light probe into the next chamber
5. Choose **Worlds → My Worlds → Save current world**. This saves the scene and your viewpoint, so you can return to the same opening

<a href="docs/images/auto-scale-dive.webp"><img src="docs/images/auto-scale-dive.webp" width="470" alt="A flight into the orange lattice of Basalt Constellation: ever smaller arches of the same pattern open up"></a>

*Auto Scale at work in **Basalt Constellation**. The camera flies at the lattice and shrinks to a thirty-second of its size on the way. The pattern never runs out.*

### Default PC controls

| Action | Desktop | PC VR with right-handed controls |
| --- | --- | --- |
| Move | W, A, S, D. Space and Ctrl change height in flight | Left stick for head-relative movement, or point the right controller and squeeze its trigger |
| Look around | Drag with the right mouse button | Look around naturally. Turn with the right stick |
| Speed up | Hold Shift | While moving with the left stick, squeeze the right trigger for up to 4× speed |
| Change scale | Mouse wheel | Hold the right grip and move the right stick up or down, in every way to move |
| Tilt and roll | Arrow keys: up and down tilt, left and right roll. With a game pad: right stick and the shoulder buttons | Hold the left trigger and move the right stick |
| Toggle Auto Scale | Y | Y on the left controller |
| Find your bindings | F1 or **Settings → Controls → Keyboard bindings** | **Settings → Controls → Controller bindings** |

On desktop, drag with the left mouse button to orbit and the middle button to pan. Tab or Esc shows or hides the panel. **Settings → Controls → Mouse** gives each button another job. There you also choose whether the wheel only changes your size or flies you closer as well. Under **Settings → Controls** you can bind a second action to a long press, switch the pointer hand, or display the labeled controllers in VR.

This is the short version. [Controls](#controls) has every key and button, with charts for VR controllers and game pads.

### Finding your way around

| PC menu | What lives there |
| --- | --- |
| **Worlds** | 3D worlds, 2D fractals, planets, journeys, your own worlds, favorites and Community |
| **Fractal** | Shape, formula, layout and animation |
| **Material** | Colors, patterns, textures and smart materials |
| **Scene** | Lighting presets, sun, light probes, skyboxes and Dark Mode |
| **Environment** | Weather and water, effects such as fire and glass, fog, flora and fauna, and the ocean on planets |
| **Generator** | New worlds from seeds, evolution and Formula Forge |
| **Recording** | Photos, camera moves and journeys |
| **Settings** | Graphics, interface, controls, movement, music, presets and language |

**Side Panel** opens a second, narrow panel beside the menu with 14 buttons for the things you use most. Press **Set buttons** to choose them. The magnifying glass finds settings as well as worlds, so you rarely need to remember where something is. A **?** beside a setting explains it.

**The menu in VR** stays where you put it and opens there again. To resize it, hold the left grip and push the left stick up or down.

## Worlds and collections

Browse hundreds of examples grouped by structure, pick a collection, or page through **All 3D worlds**. The star on a card, or beside the title of the world you are in, puts it under **Favorites**. Use **Sort** to order a gallery by newest, likes, name or fractal type. Fractalis remembers the order you chose. Save a copy in **My Worlds** to keep your own camera, lighting and edits.

- **3D worlds** include Mandelbulbs, Mandelboxes, Pseudo-Kleinian caverns, quaternion shapes, folded solids, branching structures, strange attractors and hybrids, among them sponges crossed with Kleinian halls and towers built from blocks. Try the **Living Realms** collection for worlds that change as you travel
- **Showcase** gathers scenes that were composed by hand. It has megastructures such as **Space Truss** and **Hanging City**, alien places such as **Hive Canyon** and **Whispering Stalks**, **Event Horizon**, a black hole whose glowing disc is bent around it by its own gravity, and **Christmas Eve**, a snowy night with a glowing tree. Nine controls on its **Shape** page change the tree, from its height to the lights
- **Endless Rooms** is a collection of seven worlds in which no room is like another, however far you go. See [Endless Rooms](#endless-rooms)
- **Structure Lab** keeps a gallery of its finds, among them strange attractors drawn as tubes you can fly along
- **Planets** have a section of their own, with oceans, forests, moons and a galaxy around them. See [Planets, moons and galaxies](#planets-moons-and-galaxies)
- **2D and 2½D** include classic escape-time sets and relief views. Some 2D worlds can also open a separate, freely flyable 3D interpretation of the current view
- **Higher dimensions** appear as slices through selected 4D formulas. Change the slice or rotate it through another plane to reveal parts of the shape that were outside your view
- **My Worlds** gives each saved view its own card. Use **…** to rename, update, share or remove it. Choose **Generate** on a compatible card to create a relative of that particular world
- **Import on PC** opens saved Fractalis worlds (`.fworld`) and supported Mandelbulber scenes (`.fract`) with Ctrl+O. Formula and renderer support varies between scenes

| <a href="docs/images/basalt-constellation.jpg"><img src="docs/images/basalt-constellation.jpg" width="285" alt="Basalt Constellation, an orange lattice suspended in a star field"></a> | <a href="docs/images/seahorse-coast.jpg"><img src="docs/images/seahorse-coast.jpg" width="285" alt="The Seahorse Coast, a 2D Mandelbrot zoom with dark coves and glowing filaments"></a> |
| :--- | :--- |
| **Basalt Constellation** · In 3D, fly toward one of the larger openings, then turn around and look back through the lattice. | **Mandelbrot · The Seahorse Coast** · In 2D, follow one glowing filament until it splits. Zoom around the split to find the next spiral. |

| <a href="docs/images/event-horizon.webp"><img src="docs/images/event-horizon.webp" width="285" alt="Event Horizon: a black hole with a bright disc of gas, seen from the rail of an observation deck"></a> | <a href="docs/images/hanging-city.jpg"><img src="docs/images/hanging-city.jpg" width="285" alt="Hanging City: towers with lit windows hang point down from a ceiling far above"></a> |
| :--- | :--- |
| **Event Horizon** · You arrive on an observation deck. The disc you see above and below the hole is one and the same ring, its far side lifted into view by gravity. | **Hanging City** · A megastructure from **Showcase**. Fly between the towers, then look up to see where they are fixed. |

| <a href="docs/images/attractor-aizawa.jpg"><img src="docs/images/attractor-aizawa.jpg" width="285" alt="The Aizawa attractor as a bundle of orange and yellow tubes that wind around a sphere"></a> | <a href="docs/images/whispering-stalks.jpg"><img src="docs/images/whispering-stalks.jpg" width="285" alt="Whispering Stalks: tall green stems with glowing heads under an aurora"></a> |
| :--- | :--- |
| **Aizawa** · A strange attractor from **Structure Lab**. One path that never closes and never crosses itself. | **Whispering Stalks** · One of the alien worlds in **Showcase**, at night, with mist in its hollows. |

| <a href="docs/images/bell-foundry.jpg"><img src="docs/images/bell-foundry.jpg" width="285" alt="The Bell Foundry: an egg-shaped tower with small square windows stands on beaded legs, more columns fade into brown haze"></a> | <a href="docs/images/glass-shell.jpg"><img src="docs/images/glass-shell.jpg" width="285" alt="Blown Glass Shell: a spiral of clear, pink glass that bends the colors behind it"></a> |
| :--- | :--- |
| **The Bell Foundry** · Every tower is a stack of bells. Look through one of the small windows, then fly in. | **Blown Glass Shell** · A shape from **Showcase** made of glass. What lies behind it bends as you move. |

### Ten new Kleinians

Each of ten new Kleinian formulas comes with a world of its own, among them **Mirage Orchard**, **Violet Pagoda**, **Diamond Cloister** and **Amber Works**. Find them under **Worlds → 3D Worlds**, or let the [Generator](#generating-a-world) mix them into something new. They run on PC only.

| <a href="docs/images/starfish-lagoon.jpg"><img src="docs/images/starfish-lagoon.jpg" width="285" alt="Starfish Lagoon: smooth pink arms with pale dots reach through a hollow in rainbow colors"></a> | <a href="docs/images/icefall-gorge.jpg"><img src="docs/images/icefall-gorge.jpg" width="285" alt="Icefall Gorge: pale blue ice hangs and stands in thick, smooth columns"></a> |
| :--- | :--- |
| **Starfish Lagoon** · Smooth arms cross a lagoon in every color. | **Icefall Gorge** · The light sinks into the ice before it comes back. |

| <a href="docs/images/candle-organ.jpg"><img src="docs/images/candle-organ.jpg" width="285" alt="Candle Organ: bundles of cream colored wax pipes and rings hang in front of a blue sky"></a> | <a href="docs/images/drifting-roses.jpg"><img src="docs/images/drifting-roses.jpg" width="285" alt="Drifting Roses: glossy, rolled shapes in rose and silver float in a grey haze"></a> |
| :--- | :--- |
| **Candle Organ** · Pipes and chains made of wax. | **Drifting Roses** · Every rose is a sponge that was folded in. |

**Pictures you can look into.** In PC VR, the picture on a world card has real depth, like a small box with the world inside. On the monitor it turns a little with the mouse. Worlds you save get the same.

**Leave a like.** The thumb in the corner of a built-in world shows how many people like it. You need a Community name to add yours. The app takes you to the registration if you don’t have one yet.

### Endless Rooms

Most endless fractals repeat one room forever. The seven worlds under **Worlds → Journeys → Endless Rooms** don’t. Each cell rolls its own size, shape and openings, and there is always a way on to the next one.

| <a href="docs/images/endless-menagerie.webp"><img src="docs/images/endless-menagerie.webp" width="285" alt="A slow flight past a striped shell in a hall with red and cream walls"></a> | <a href="docs/images/endless-cabinet.webp"><img src="docs/images/endless-cabinet.webp" width="285" alt="A slow flight toward a pale, porous body that floats in a dark green hall"></a> |
| :--- | :--- |
| **The Julia Menagerie** · A different body in every hall. | **The Unlike Cabinet** · Fly on, and the next room looks nothing like this one. |

**Pearlwright Cloisters**, **Garnet Pylon Deep**, **Menger Never Twice**, **Verdigris Hive**, **Rimefire Geodes**, **The Julia Menagerie** and **The Unlike Cabinet** are good places for a walk or a slow flight. **Fractal → Shape** has the controls that build them, such as **Seed** for another set of rooms, **Variety** and **Openness**. They are written as [own formulas](#own-formulas), cost a fair amount of GPU time and run on PC only.

### 2D deep zoom and 3D exploration

Explore Mandelbrot, Julia, Burning Ship, Tricorn and higher-power variants. **Fractal → Shape** offers four looks. **Relief** lights the pattern like a carved surface, **Silk** and **Opal** bring out soft bands and shimmering color, and **Classic** shows the familiar escape-time palette. Adjust the color cycles and shift the palette until a filament stands out.

On PC, hold the left mouse button to zoom in and the middle button to zoom out over the part you want to inspect. In PC VR, the 2D world fills your field of view, so you can turn your head to look around without aiming at a floating monitor. **VR detail** switches between **Native**, **Fine** and **Ultra**. Finer settings look sharper and cost more GPU time.

**How deep can you go?** The Mandelbrot set switches to higher-precision arithmetic as you descend. Its zoom limit is 2^16384, a number with nearly 5,000 digits. The other 2D formulas stop much earlier. Deep views need many iterations and can take a moment to settle. Save them in **My Worlds**.

<a href="docs/images/mandelbrot-sculpture.jpg"><img src="docs/images/mandelbrot-sculpture.jpg" width="470" alt="A Mandelbrot spiral rendered as a raised, metallic sculpture"></a>

**Turn the plane into a sculpture.** Press **3D view** in the same panel. Filaments become tubes and bulbs become domes, and you can keep zooming as before. In VR the relief has real depth.

Open **Fractal → Shape → Explore in 3D** to fly through one of three experimental interpretations of the current 2D view.

| Mode | What you can explore |
| --- | --- |
| **Relief · Hollow Reefs** | Perforated rock, arches and caves shaped by the orbit data |
| **Volumetric · Julia** | A quaternion Julia slice whose geometry and surface color draw on the current view |
| **Infinite Descent** | A twisting passage with side galleries and the 2D orbit pattern running through its walls |

**Return to 2D** restores the original zoom and viewpoint. These three modes are live previews. When you save a world or record a Journey, the scene is stored as the underlying 2D world.

## Generating a world

| What you want to keep | Where to start | What changes |
| --- | --- | --- |
| A reproducible starting point | **Generator → Generate from seed** | A number drives the choices for the selected generator and source |
| The overall character of the current world | **Mutate this world** | Adjust **Mutation strength** for small changes or a bigger departure |
| A particular formula or hybrid | **… → Generate** on its world card | Explore new variations based on the selected recipe |
| A collection you already like | Select **All 3D Worlds**, **Full gallery** or **My Worlds** as the source | Draw from the 3D catalog, include 2D and relief, or use your own saved worlds |
| A completely new formula | **Fractal Evolution → Formula Forge** | Let the app write, test and breed formulas of its own |
| A formula you wrote or found yourself | **Generator → OpenCL Formulas** | A text file becomes a world. See [Own formulas](#own-formulas). Choose **OpenCL Formulas** as the source to roll variations of the samples and your own files |
| The world you are in, as a new shape | **Roll parameters**, here and on the **Fractal** tab | Rolls the numbers behind the shape. Formula, material, light and your view of it stay as they are, and **Undo** brings the old shape back |
| The shape, in new colors | **Random material**, on the **Fractal** and **Material** tabs | Rolls a new look and leaves the shape alone |
| A new mathematical starting point | **Random formula**, **Experimental IFS** or **Equation Lab** | Try different formula combinations, repeated transformations, or reroll individual X, Y and Z expressions |

**Pull the formula apart.** In PC VR, hold the left grip and pull your hands apart. The shape turns into another one while you pull and back again when you push. Let go and it stays. One grip holds seven movements: both hands apart, up or forward, and either wrist turned or tilted. Press the right trigger to keep the shape and go on in a new way. Fractalis looks for other ways each time, so the next pull leads somewhere else. **Fractal → Animation** has a switch if you only want to bend the shape instead.

A seed is useful for repeating an experiment with the same settings. Save the **world** if you also want to preserve manual changes and the exact view you found.

**One find, three experiments.** Save a view you like, then open its **…** menu in My Worlds and choose **Generate**. This keeps the formula or combination that produced the view. For a smaller change, reopen the saved world and use **Mutate this world** with a low strength. For a third version, leave the geometry alone and load a look from **My materials**. Save each as a new world if you want to compare them side by side in the gallery.

### Scene Composer and Architecture

**Scene Composer** separates the ground, centerpiece and surroundings. Try **The Hanging Citadel**, then change the ground to **Silk dunes** or **Basalt coast**. Use **Centerpiece → From Worlds** to bring in a gallery favorite or one of your saved scenes. Adjust the center size and height independently of the surrounding forms. **Frame center** takes you back to the main object.

**Architecture** generates spaces you can enter. Pick a library, cathedral, machine hall or alien ruin, then choose **New variation** to keep the building type. **Random building** changes the type as well. Use **From seed** to revisit a layout.

### What each experimental generator changes

- **Random formula** varies the mathematical recipe. Compare it with **Generate** on a world card, which starts from that world's formula or combination
- **Experimental IFS** combines repeated transforms such as folding, scaling and rotation. A small change to a transform can change how branches connect or where openings appear
- **Equation Lab** builds recursive expressions for the X, Y and Z coordinates. Reroll one axis to see its effect on the shape, then keep the coordinates you like
- **Architecture** includes impossible stairways, temples, space stations and megacities. Use **Edit shape** to adjust features such as window rows, bridges, pillars and recursive inlays on compatible buildings

Record a seed with its generator and source settings when you want to reproduce the starting point. Use **Save current world** after hand-editing the result.

## Formula Forge

Most generators vary a formula somebody already knows. **Formula Forge** writes its own. Open **Generator → Fractal Evolution**, select **Formula Forge** and press **Start Formula Forge**.

| <a href="docs/images/formula-forge-halls.jpg"><img src="docs/images/formula-forge-halls.jpg" width="285" alt="A Formula Forge find with dark red beams and orange, star-shaped leaves"></a> | <a href="docs/images/formula-forge-rods.jpg"><img src="docs/images/formula-forge-rods.jpg" width="285" alt="A Formula Forge find with mirrored golden columns around a dark center"></a> |
| :--- | :--- |
| **Girders in a hall layout** · Four steps, two of them rotations and one a sphere inversion. | **Rods in endless space** · Only two steps, a sphere inversion and a rotation. |

*Both pictures come from the same search. Nobody designed these shapes.*

**How it works.** Each candidate gets its own loop of up to seven steps. The Forge picks them from 15 operations such as folds, inversions, twists and rotations. It then chooses one of eight basic bodies and one of eight ways to fill the space. A search tests 336 formulas over 14 rounds and looks at each one from 12 viewpoints, inside and out. About half of every later round is new. The rest are mutations and crossings of the best finds so far.

**What to do with a find.** Open a result and explore it right away. It runs on a general shader at first, while a background process builds an optimized one. The **GPU optimized** message tells you when it is ready. Adjust **Mutation strength** before the next search, open **Program** to change a single step, and save the good ones to **My Worlds**. Formula Forge worlds currently run on PC only.

> [!NOTE]
> Every search has duds and every search has monsters. Some finds are beautiful and very slow. Save a favorite, then try lower iterations before you take it into VR.

## Own formulas

If you know how to write a few lines of C, you can write a fractal. Open **Generator → OpenCL Formulas** and press **New formula**. Fractalis makes a small text file and opens it in Notepad. Any other editor works as well. Each time you save the file, the world in front of you follows, with its light, material and camera left alone.

<a href="docs/images/own-formulas.webp"><img src="docs/images/own-formulas.webp" width="470" alt="The OpenCL Formulas page in VR: a finger picks a sample and the world behind the menu changes"></a>

*Three of the samples that come with it, picked in VR.*

```c
__constant float power = 8.0f;     // slider 2 .. 16
```

- **Sliders come by themselves.** Fractalis finds the constants in your formula and puts them on the **Shape** page. Write `// slider 2 .. 16` behind one to choose its range. **Roll parameters** tries other numbers for you
- **Mistakes are harmless.** An error is shown with its line, and the picture stays as it was. A new formula needs about 3 to 20 seconds before you see it
- **Ten samples** are there to take apart, from a tower of burning ships to **Clifford Nouveau**, curling ribbons folded in four dimensions. **Edit text** copies a sample to your own folder first
- **Formulas from Mandelbulber 2.** Copy the text of one of its OpenCL files (`.cl`) and press **From clipboard**. Fractalis adds what the file leaves out and turns its most important settings into sliders. Two or more steps below each other take turns and make a hybrid. The files are not part of Fractalis
- **Share it.** A saved world holds the whole text and doesn’t need the file. When you share it in [Community](#community), the text becomes public too

Own formulas run on PC only. They can’t be crossed with other worlds or used in Scene Composer. Shadertoy code is GLSL and usually needs rewriting first.

## Fractal Evolution

Formula Forge is one of several search modes. The others change the calculation repeated inside a fractal and present a shortlist you can open, explore and edit. The candidates are tested locally on your graphics card. Open **Generator → Fractal Evolution**, choose a mode and press **Start**.

**What does the search look for?** Discover starts with 72 candidate programs and evaluates them from three viewpoints. A silhouette can look complex head-on and turn out to be almost flat from the side. The search compares outlines, depth and fine detail to help you find shapes worth entering. You make the final selection. Wild Mode tries 96 longer programs, so it can take more GPU time.

| Mode | How to use it |
| --- | --- |
| **Discover** | Start with a batch of short programs and open a promising result |
| **Mutate** | Change one step. Select a line under **Program** to keep the search focused on it |
| **Evolve** | Start with the current find and any compatible parents. Grow descendants over six generations |
| **Breed** | Combine two different Evolution programs in A and B, or pair a compatible DEC field with a 3D world |
| **Novelty Search** | Favor shapes that differ from gallery samples and recent finds |
| **Wild Mode** | Try longer programs with stronger feedback. Some are demanding to render |
| **Deep Search** | Keep searching until you choose **Stop and review**. Checkpoints retain up to 30 finds |

**Why does nothing move when I press Set parent?** A, B and C are saved slots. Open a result and press **Set parent A**, then open a different result and set **B**. Run **Breed** to see their offspring. Add a third candidate in **C** for **Evolve**. The slots survive a restart.

Prefer to pick the next generation yourself? **Survival Mode** presents nine candidates. Choose the ones worth keeping, grow another generation and revisit the lineage in **Family tree**. For more specific structures, open **Structure Lab** and search a family of sphere constructions or try **Search all families**. Its **Chaos** tab grows strange attractors (Lorenz, Aizawa, Thomas, Rössler and Halvorsen) and clusters that form the way frost and lightning do, by diffusion-limited aggregation.

## Planets, moons and galaxies

Fractalis can generate whole planets on PC and in PC VR. Open **Worlds → Planets** and press **New planet**, or choose **Enter planet seed**. A seed is a number between 0 and 4,294,967,295. The same seed always gives you the same planet. **2026** is a good first trip.

<a href="docs/images/ringed-planet.jpg"><img src="docs/images/ringed-planet.jpg" width="520" alt="A generated planet with ice caps, deserts, clouds and a broad ring system, seen from orbit"></a>

*Seed **2008**, seen from orbit. About one in four new planets has rings.*

Start in orbit and fly down. Auto Scale switches itself on for the approach. The clouds part, the coastline gains detail and the camera gradually lines up with the horizon. There is no loading screen between space and the forest floor. On foot, gravity points toward the center of the planet, so the ground stays beneath you wherever you land. The **Orbit**, **Cloud deck**, **High coast**, **Tidal gate**, **Grotto** and **Flooded hall** buttons take you straight to a first view.

### Climates and landscapes

| <a href="docs/images/tropical-forest.jpg"><img src="docs/images/tropical-forest.jpg" width="285" alt="A tropical forest with a palm, broad leaves and glowing orange flowers"></a> | <a href="docs/images/pack-ice.jpg"><img src="docs/images/pack-ice.jpg" width="285" alt="Pack ice broken into floes along a dark coast"></a> |
| :--- | :--- |
| **Tropics** · Palms, bananas, ferns and flowers. | **Pack ice** · The frozen sea along a northern coast. |

- **Climate follows latitude.** Many planets have ice at the poles, deserts and savanna farther down, and rain forest around the equator. Others are covered by a single climate
- **Fifteen biomes** range from woodland, taiga and desert to ice worlds and lava landscapes. Alien biomes add spiral trees, hanging canopies, acid marshes and violet dunes. Change them under **Biomes & forests**
- **Strange patches.** On about a third of the temperate planets, red, blue, yellow or violet vegetation interrupts the green. Look for the colors from orbit
- **Overhangs and rock arches.** Switch on **Overhangs** under **Biomes & forests** and the mountains may lean out, undercut and form arches. The change takes effect after a restart
- **Rivers, lakes and volcanoes** cut through the terrain. **Visit volcano** drops you beside a crater with lava running down its flanks
- **From Barren to Jungle.** **Fractal → Plants** has five steps from bare ground to dense jungle, and sliders for grass, undergrowth, flowers and trees. **Auto distance** draws them only as far as your card can keep smooth
- **Plants cast shadows** on the ground and on each other
- **Shortcuts** such as **Visit tropics**, **Visit grove**, **Visit waterline** and **Visit aurora** spare you the search

| <a href="docs/images/planet-savanna.jpg"><img src="docs/images/planet-savanna.jpg" width="285" alt="A savanna with golden grass, broad trees and termite mounds under a blue sky"></a> | <a href="docs/images/planet-desert.jpg"><img src="docs/images/planet-desert.jpg" width="285" alt="A desert by the sea with cacti, blue agaves and tufts of dry grass"></a> |
| :--- | :--- |
| **Savanna** · Plants set to **Lush**. | **Desert** · The same step, with far less rain. |

**Reshape the land.** **Terrain & sky** changes mountain height, sea level and cave width while you watch. The highest setting piles the mountains up far beyond anything on Earth. In PC VR you can do this by hand. Hold the left grip and move both hands apart to raise the mountains, lift both hands to raise the sea, or twist your left wrist to change the caves. A short notice in your view shows the value, and says **Max** or **Min** when you have reached the end. Your eyes keep their height above the ground.

<a href="docs/images/god-mode.webp"><img src="docs/images/god-mode.webp" width="470" alt="Two gloves pull apart over a green coast and the mountains rise, then both hands lift and the sea swallows an island"></a>

*Both hands at work in VR: first the mountains, then the sea.*

### Oceans and caves

Dive in at the **Flooded hall** or open **Environment → Ocean → Sea life**. Reefs, kelp, fish, jellyfish and hot vents share the seabed, and plankton lights up where you swim. Switch on Dark Mode to see the glow at its best. **Calm**, **Breeze** and **Storm** set the waves. Raise **Wave height** above 1 and a heavy sea sets in, with long rollers that slow down near the beach and break as surf. Set **Water plants** to **Natural**, **Glowing** or **Both**.

### Day, night and the sky

A day lasts 30 minutes by default and can be set between 1 and 60. Jump to **Sunrise**, **Noon**, **Sunset** or **Midnight**, or stay and watch the shadow line cross the land. Polar lights appear on the night side. About one planet in three has a bright galaxy band in its sky. On worlds with air, a shooting star crosses the night now and then. **Shooting stars** under **Shape → Day & sky** turns that up to a storm.

### Moons

<a href="docs/images/moon-view.jpg"><img src="docs/images/moon-view.jpg" width="470" alt="The home planet above the ochre surface of its inner moon"></a>

Two moons circle many planets. Under **Moon flights**, choose **Fly to inner moon** or **Fly to outer moon** for a guided flight of about 26 seconds, or steer there yourself. Both have craters, lava tubes and caves with glowing crystals. Gravity is much lower, so jumps carry you farther. **Look at planet** turns you toward home and **Fly back to planet** takes you there.

### Galaxies

Choose **Explore galaxy** to leave the planet behind. Fly toward a star and its system unfolds around you, with five to seven planets. The innermost is a sea of lava. Farther out come scorched, living and frozen worlds, and the last one is dead rock. Pick a planet and fly down, or use **Fly to forest** for a guided landing. **New galaxy** starts over with another map.

> [!TIP]
> Forests and caves are the most demanding places on a planet. If the frame rate drops near the ground, lower the tree and grass density first, then switch off **Plant shadows**.

Save a planet in **My Worlds** to keep its terrain, sky and your position. You can share it in [Community](#community) like any other world. Scene Composer can’t use planets yet, and the standalone Quest edition doesn’t include them.

## Editing the fractal

The available controls follow the current formula. A single formula may have extensive **Shape** controls without offering a hybrid block editor.

- **Shape** changes the geometry. Iterations determine how often the rule runs. Power, fold limits, Julia constants, offsets and rotations change what happens during each pass. Use the small **− / +** buttons for fine adjustments
- **Formula** exposes the individual steps of compatible hybrids. Select a block to see its parameters. A rotation inside the repeated calculation can turn a straight passage into a spiral
- **World Layout** controls repetition and mirroring for supported worlds. Compare a single structure with a repeating field
- **Sculpt** lets you work on a miniature in VR. Hold the model in one hand and position a **Slice** or **Fold** with the other. On desktop, set the axes and values directly
- **Animation** moves the shape while you explore. Try rotation, morphing and **Formula speed** on an animated world. Use [Recording](#photos-and-video) to plan a camera move or make a movie

<a href="docs/images/shape-editor.jpg"><img src="docs/images/shape-editor.jpg" width="470" alt="The Shape page of the menu beside the gold Mandelbulb of Aureate Citadel"></a>

**Try it in Aureate Citadel.** In **Fractal → Shape**, vary **Power** a little at a time and watch the large lobes reorganize. Return to the starting value, then increase **Iterations** while looking at the rim of a lobe. Power changes the rule itself. More iterations let the renderer follow the rule farther into fine detail, at a higher GPU cost.

### Living Worlds

Open **Fractal → Animation → Living Worlds** on a supported 3D scene. The geometry changes gradually as time passes. Watch from a familiar ledge to see a nearby passage widen, or follow a new route as the folds move. This controls the world itself. Use **Keyframe Animation** when you want to plan what the camera does over time.

## Materials and wildlife

Try the same view on each tab of **Material** to see how much of a landscape comes from its surface. Plants and animals have their own page under **Environment → Flora & Fauna**.

| Tab | What you can do |
| --- | --- |
| **Classic** | Start with a palette, use multicolor patterns or open **Distance colors** to make a custom gradient. Try **Earth to Canopy** to move from brown to green with distance |
| **Procedural** | Open **Edit procedural** to alter the pattern itself. Try glowing lava seams with the sun turned down |
| **My materials** | Save the current combination, apply it in another world, or update, rename and delete saved looks |
| **PBR** | Apply physical surface textures such as metal, stone or bark. Adjust brightness and blending, or use the texture alone. **Pick tiling** lets you point at a wall and set the scale from that distance. Far away the pattern grows, so distant walls stay readable |
| **Fractal loops** | Lay animated loops of fractal patterns over the surface |
| **Effects** | The same pages as **Environment → Effects**: gemstone, glitter, moss, glass, fire and more. See [New skins for a fractal](#new-skins-for-a-fractal) |

| <a href="docs/images/sporulating-canopy.jpg"><img src="docs/images/sporulating-canopy.jpg" width="285" alt="Tall green columns and shelves in Sporulating Canopy"></a> | <a href="docs/images/verdigris-reef.jpg"><img src="docs/images/verdigris-reef.jpg" width="285" alt="Pale ridged loops of Verdigris Reef against a turquoise horizon"></a> |
| :--- | :--- |
| **Sporulating Canopy** · Follow the columns down through the canopy. | **Verdigris Reef** · Fly under a ribbed arch to find a sheltered view. |

**Only this material.** The colors of a world can come from several places at once. This switch beside the title keeps the strongest one and silences the rest. **Also active** lists what else changes the colors.

### Smart materials

<a href="docs/images/field-of-chalices.jpg"><img src="docs/images/field-of-chalices.jpg" width="470" alt="Field of Chalices: white marble rings with golden rims around deep blue pools"></a>

*Gold on the edges, marble on the flats. **Field of Chalices** wears a smart material.*

Open **Material → Classic → Smart materials** and pick a look such as **Gold on Marble**, **Jewel Box** or **Terracotta and Moss**. Fractalis looks around and tells the parts of the fractal apart by their shape: spheres, flats, edges, crevices, fine detail and undersides. Each kind gets a material of its own, everywhere in the world. **Random** rolls a new set, and **Scan again** looks around once more after you have moved on. A few formulas don’t support it, and the page tells you so. PC only.

**Make a texture fit a wall.** Fly close enough to see the surface clearly and stop. In **Material → PBR**, select a texture and use **Pick tiling** on the wall. Choose **Pure PBR** to remove the underlying color treatment. Leave **Auto tiling** on to refit the texture as you explore different scales, or turn it off to keep your manual setting.

**Grow something.** Open **Environment → Flora & Fauna**. Plant grass, trees, ferns, moss or coral on the fractal itself and choose from 35 kinds of creatures. **3D Flora → Realistic on** uses the same trees, flowers and alien plants as the planets. With **Plant shadows**, they shade the rock around them.

**Try a reef.** Enable water under **Environment → Weather**, then add coral, fish and jellyfish. Dive below the surface and lower the ambient light. The glow on a passing fish and the light it casts on the rock are easiest to see in a narrow channel.

### Custom materials and inhabited scenes

- **Use your own textures.** Add a texture folder under `textures` beside the PC executable. A color map is enough to start. Add normal and roughness maps to control how the surface responds to light. The app builds a thumbnail for the material browser
- **Save the whole look.** A **My materials** entry can carry the palette, procedural parameters or PBR choices across worlds. Use **Update** to revise an existing entry after adjusting it in the scene
- **Dress a large scene.** Set the plant density and visible range independently. Try moss, grass or ferns at ground level, trees or vines around larger structures, and coral and sponges underwater. Supported models use different levels of detail with distance
- **Watch the wildlife.** Enable fish or jellyfish in a flooded cavern and use the range and density settings to fit the size of the room. Luminous creatures can illuminate nearby rock. The lighting strength is adjustable separately from the presence of the creatures

## New skins for a fractal

**Environment → Effects → Surfaces** changes what a fractal is made of. The skins work in every 3D world on PC, can lie on top of each other and are saved with the world.

<a href="docs/images/anemone-hollow.jpg"><img src="docs/images/anemone-hollow.jpg" width="640" alt="Anemone Hollow: a hollow of round tufts covered in long red, yellow and turquoise fur"></a>

***Anemone Hollow** wears [fur](#fur).*

| <a href="docs/images/mended-moons.jpg"><img src="docs/images/mended-moons.jpg" width="285" alt="Mended Moons: black porcelain spheres with cracks filled with gold"></a> | <a href="docs/images/bismuth-orchard.jpg"><img src="docs/images/bismuth-orchard.jpg" width="285" alt="Bismuth Orchard: spheres covered in stepped, square crystals in blue, violet and gold"></a> |
| :--- | :--- |
| **Kintsugi** · The cracks in **Mended Moons** are filled with gold. | **Bismuth** · Stepped crystals in **Bismuth Orchard**. |

| <a href="docs/images/lilac-quarry.jpg"><img src="docs/images/lilac-quarry.jpg" width="285" alt="Lilac Quarry: clear violet crystals with sharp facets stand in rows under an orange sky"></a> | <a href="docs/images/harlequin-moons.jpg"><img src="docs/images/harlequin-moons.jpg" width="285" alt="Harlequin Moons: spheres covered in patches of green, yellow, blue and pink that shine like opal"></a> |
| :--- | :--- |
| **Gemstone** · **Lilac Quarry** is cut from amethyst. | **Opal** · The colors in **Harlequin Moons** run as you move your head. |

| <a href="docs/images/mossbound-arcade.jpg"><img src="docs/images/mossbound-arcade.jpg" width="285" alt="Mossbound Arcade: long rows of stone arches covered in green moss"></a> | <a href="docs/images/samovar-halls.jpg"><img src="docs/images/samovar-halls.jpg" width="285" alt="Samovar Halls: round bodies of brushed copper and gold in a long hall"></a> |
| :--- | :--- |
| **Moss** · It has taken over **Mossbound Arcade**. | **Brushed metal** · **Samovar Halls** in copper and gold. |

| <a href="docs/images/midnight-lacquer.jpg"><img src="docs/images/midnight-lacquer.jpg" width="285" alt="Midnight Lacquer: thick, black lacquered loops with blue bands and sharp highlights"></a> | <a href="docs/images/stardust-shallows.jpg"><img src="docs/images/stardust-shallows.jpg" width="285" alt="Stardust Shallows: a blue, wavy ground covered in thousands of colored sparks"></a> |
| :--- | :--- |
| **Clear coat** · **Midnight Lacquer** shines like a piano. | **Glitter** · Every grain in **Stardust Shallows** flashes on its own. |

| Skin | What it does |
| --- | --- |
| **Glitter** | Snow sparkle and metal flakes that flash as you pass |
| **Clear coat** | Varnish, candy paint or a wet film over the material |
| **Brushed metal** | Steel, gold and copper with fine strokes |
| **Moss, frost & patina** | Grows in cracks and corners, or lies on top like snow |
| **Opal & hologram** | Colors that change with your view |
| **Fluorescence** | Glows under black light at night. Try it in **Blacklight Reef** |
| **Subsurface scattering** | Light sinks in and shines through wax, marble, jade and skin |
| **Gemstone** | Diamond, ruby or any color you pick, with facets and light split into rainbows |
| **Glass** | You look through the walls at what lies behind them, bent and tinted |
| **Mirror & energy rings** | Chrome, liquid metal and rings of light |
| **Bismuth** | Stepped crystals with a skin of rainbow colors |
| **Kintsugi** | Glazed porcelain, broken and mended with gold or silver |
| **Resin** | Amber, honey or clear, with bubbles, leaves and insects at real depth. Try it in **Amber Dovecote** |
| **Fur** | Real hairs that move in the wind, see below |

**Together** has ready mixes such as **Car paint**, **Old copper**, **Winter** and **Jungle ruin**. Each skin costs some GPU time. Gemstones that split the light cost the most.

### Fur

**Environment → Effects → Surfaces → Fur** covers a fractal with hairs, from a short **Teddy** to a **Tiger**, a **Leopard** or a **Panda**. Set the length, the curls, the wind and the colors.

<a href="docs/images/petting-fur.webp"><img src="docs/images/petting-fur.webp" width="470" alt="Two gloves stroke a leopard coat, a tiger coat and long, colorful tufts, and the hairs lie down where the hands go"></a>

*Recorded in VR: a leopard, a tiger and the tufts of **Anemone Hollow**.*

**Stroke it.** In VR, run your hand through it. The hairs lie down the way you went, and the fur purrs. On the desktop, switch on **Stroke with the mouse** under **Size & stroking** and hold the left button. **Stays combed** decides how long the trace is kept.

**Let it glow.** **Glow when stroked** sends light up the hairs where your hand went. **Glow at rest** makes all of them shimmer, and at 0 the fur stays dark until you touch it. **Glow color** takes you to the color. It looks best in Dark Mode.

The fur belongs to the world, so it grows around you when you shrink. **Fit to my size** makes it suit you again.

### Fire

<a href="docs/images/cinder-nave.webp"><img src="docs/images/cinder-nave.webp" width="640" alt="Flames climb the columns of a dark hall and sparks drift through the air"></a>

*The columns of **Cinder Nave** burn from the edges.*

**Environment → Effects → Fire** has three kinds. **Flames** stand tall on edges and walls, **Small flames** lick over the whole surface, and **Only heat** makes the air tremble without any fire. Decide what burns: the edges, the hollows, the upper sides or everything. The flames rise against gravity, throw flickering light on the walls around them and take any color, from **Copper fire** to **Violet fire**.

### Lightning

| <a href="docs/images/thunderhead-gorge.jpg"><img src="docs/images/thunderhead-gorge.jpg" width="285" alt="Thunderhead Gorge: a bolt of lightning strikes the floor of a pale gorge"></a> | <a href="docs/images/arcfall-pipeworks.jpg"><img src="docs/images/arcfall-pipeworks.jpg" width="285" alt="Arcfall Pipeworks: violet arcs crawl along dark, twisted pipes"></a> |
| :--- | :--- |
| A strike in **Thunderhead Gorge**. | Arcs in **Arcfall Pipeworks**. |

**Environment → Effects → Electric** has two kinds. Arcs crawl along edges and jump across gaps, from **Saint Elmo’s fire** to **Overload**. In VR they leap to your fingers when you come close. **Thunderstorm** sends bolts into the landscape, and the thunder follows later and duller the farther away they strike.

### Spheres

<a href="docs/images/soap-bubbles.webp"><img src="docs/images/soap-bubbles.webp" width="470" alt="Soap bubbles drift between two glowing, violet shells"></a>

*Soap bubbles in **Soap Film Atrium**.*

**Environment → Effects → Spheres** fills the space around you with floating shapes: soap bubbles, drops of mercury, glass beads, pearls, crystals or **Shapeshifters** that never keep their form. Choose the shape and the material separately. Reach out and push them away, squeeze one between two hands, press two together until they merge, or pop them with a quick poke. On the desktop, a click pops them.

### Touch

Three things your hands can do under **Environment → Effects → Touch**. All of them are off until you switch them on.

- **Midas hand.** Touch a wall and a new skin spreads from there: gold, frost, moss, embers, fur and five more. On the desktop, hold the left mouse button
- **Sonar.** Clap your hands, or press **K**. A ring of light runs over the walls and the echo tells you how far away they are. With **Only my echo** you see nothing else
- **Punch.** Hit a wall with your fist, or press **T**, and a shock wave runs through the rock

## Light, weather and water

- **Lighting presets** give you a starting point. Change the sun direction, exposure and color, then enable **Sun orbit** to move the sun. Set the shadow quality under **Settings → Graphics**
- **Background Glow** colors the space behind the fractal. **Skyboxes** puts a panorama around it. To add your own on PC, place a 2:1 equirectangular JPG or PNG in `%LOCALAPPDATA%\Fractalis\Skybox`
- **Environment → Weather** combines fog, rain, snow, wind, water, lava and waterfalls. Set the surface level from your current view. Adjust wave height and underwater visibility, then compare the **Lagoon**, **Cloud sea** and **Storm** presets
- **Rain makes things wet on PC.** Walls start to shine, and pools with rings and reflections grow on level ground. When the rain stops, they dry within about two minutes
- **Fog has a page of its own.** **Environment → Fog** separates **Ground mist** from **Distance fog**. Shrink and the fog grows around you like everything else, because it belongs to the fractal. Under **Weight & light**, heavy mist flows into hollows and pours over edges like dry ice, **Light shafts** let the sun fall through gaps, and the color can change from the ground to the top
- **Glass on PC.** **Environment → Effects → Surfaces → Glass** makes the fractal transparent. Start with **Clear glass**, **Stained glass**, **Bottle glass**, **Crystal** or **Rippled glass**, then set how much it bends the view and how deep the light gets. **General** has ready mixes such as **Liquid chrome**, **Liquid metal** and **Mercury swamp**
- **Shooting stars on PC.** **Environment → Effects → Shooting stars** sends meteors through the night sky of any world, from one now and then to a storm. Set the glow, the trails that hang in the air, the colors and how many turn into fireballs. A big one breaks apart and lights up the land. By day there are none
- **Diving on PC.** Choose **Environment → Weather → Water**. Watch small bubbles rise past you as you dive. Raise **Water distortion** for a subtle shimmer. You can turn either effect off independently. Bubbles start on and distortion starts off
- **Dark Mode** lets you take the ambient light down to black. Raise **Twilight** to bring the outline of the cave back. Explore with a flashlight, moving colored lights or **Living light**, a glow that follows the edges and hollows of the fractal. Adjust intensity, reach and pulse to suit the room
- **Your flashlight.** Open its **Settings** beside the switch on the **Scene** tab. Set the size of the cone, the edge, the range, the brightness and the color, or let it flicker like a candle. **Hot spot and rings** gives the beam the bright middle of a real lamp
- **Light probes** let you illuminate a passage before entering. In VR walking mode, reach over your shoulder, grip and throw. Set the color, brightness, range and lifetime under **Scene → Light probes**

| <a href="docs/images/turning-to-glass.webp"><img src="docs/images/turning-to-glass.webp" width="285" alt="The ribbed arches of Verdigris Reef turn from stone into clear glass"></a> | <a href="docs/images/liquid-metal.webp"><img src="docs/images/liquid-metal.webp" width="285" alt="A hall of columns turns into mirrors and rippling, liquid metal"></a> |
| :--- | :--- |
| **Verdigris Reef** turns to glass. | **Vaulted Column Hall** turns to liquid metal. |

| <a href="docs/images/rising-water.webp"><img src="docs/images/rising-water.webp" width="285" alt="Turquoise water rises between the red rock walls of a fractal"></a> | <a href="docs/images/shooting-stars.webp"><img src="docs/images/shooting-stars.webp" width="285" alt="Meteors fall through a starry sky above pale blue mushrooms and a red horizon"></a> |
| :--- | :--- |
| The water level goes up in **Red Planet Rift**. | A storm of shooting stars on a planet. |

<a href="docs/images/cinder-synapse.jpg"><img src="docs/images/cinder-synapse.jpg" width="285" alt="Cinder Synapse, with molten orange veins winding around connected spheres"></a>

| <a href="docs/images/hive-canyon.jpg"><img src="docs/images/hive-canyon.jpg" width="285" alt="Hive Canyon: honeycomb walls with lit cells, mist on the ground and light falling between the arches"></a> | <a href="docs/images/lantern-lake.jpg"><img src="docs/images/lantern-lake.jpg" width="285" alt="Lantern Lake: a red gate and paper lanterns above a dark lake covered in mist"></a> |
| :--- | :--- |
| **Hive Canyon** · Heavy mist on the ground and light shafts between the arches. | **Lantern Lake** · Mist lies on the water around the gate. |

**Try a lighting study in Cinder Synapse.** Save the starting view. Switch on Dark Mode, lower Twilight and turn off moving lights. Sweep the flashlight across the nearest sphere, then send a light probe into a gap beside it. The silhouette makes it easy to see how much of the space is hidden from the first viewpoint.

### Build an environment around your viewpoint

**Set below me** positions the water or lava from your current horizon and centers the level adjustment around that surface. Lower **water clarity** for a murky lagoon or raise it to see deep into a grotto. Waves, foam and spray are easiest to see from around the waterline. **Waterfalls** can be toggled separately, and placed waterfalls are stored with the scene.

For a dark cave, set **Twilight** near zero and use a flashlight or a thrown probe to reveal the nearby folds. For daylight, let **Sun orbit** move the sun and choose the shadow quality that suits your GPU. **Atmosphere density** adds distance haze and softens the transition into the skybox.

## Flight, walking and climbing

<a href="docs/images/ways-to-move.jpg"><img src="docs/images/ways-to-move.jpg" width="640" alt="The list of ways to move is open at the top right of the menu: Flymode, Walkmode, Jetpack, Cockpit and Buggy, beside the violet Mandelbulb Vesper Bloom"></a>

The button at the top right of the PC menu opens the list of all ways to move: flying, walking, the jetpack, the cockpit and the buggy. **Settings → Movement** has a tab for each of them, and one each for **Tools**, **Comfort** and **Places**. **Use now** starts that way of moving, and **In the list** leaves out the ones you never use. Your size stays the same when you change from one to another.

**Free flight** is useful for finding an entrance. **Auto Scale** helps you follow it as it narrows. Distance-based speed changes how fast you move near a surface. To return to a particular ledge later, save a position under **Settings → Movement → Places**.

**Two ways to slow down.** To change how far from a surface Auto Scale responds, adjust **Auto Scale distance** under **Settings → Movement → Flight**. If you like your scale but overshoot the doorway, adjust your flight speed and distance response instead. You can also turn off Auto Scale and set the scale by hand, with the mouse wheel or with the right grip and the right stick in VR. That works in every way to move, on foot, with the wings and at the wheel of the buggy too.

**Know your size.** The scale display shows how far you are zoomed in, from 0 all the way out to 100 all the way in. It appears while your size changes, on the monitor and beside your hand in VR. **Settings → Controls → Scale display** sets when you see it.

**Tilt and roll.** In VR, hold the left trigger and move the right stick: up and down tilts the world, left and right rolls it. Let go of the trigger and the stick turns and climbs again. On the desktop, the arrow keys do the same in free flight. A game pad tilts with the right stick and rolls with its shoulder buttons.

**Settings → Movement → Walk** has sliders for walking speed, jump strength, jump speed and gravity. The switches for the tools below are on the **Tools** tab. Grip a surface with a VR hand and pull yourself up. Raise **Climb launch** to push away from it, or try **Arm locomotion** to move by pushing against the ground.

### Your body in VR

| <a href="docs/images/full-body.jpg"><img src="docs/images/full-body.jpg" width="285" alt="A figure in a brown suit with helmet, gloves and knee pads stands on a green slope"></a> | <a href="docs/images/hand-display.jpg"><img src="docs/images/hand-display.jpg" width="285" alt="A round display on the back of a brown glove shows 90 frames per second, the scale and the jetpack fuel"></a> |
| :--- | :--- |
| The suit, seen from outside. | The display on the back of your hand: frame rate, fuel and scale. |

Switch on **Settings → Controls → Full body** and you have a body in PC VR, with arms, legs, a suit and gloves. It walks, climbs, flies with wings and sits in the ship and the buggy, and it casts a shadow, in the sun and in the beam of your flashlight. In free flight you see only the gloves. It is off until you switch it on.

<a href="docs/images/arm-switches.jpg"><img src="docs/images/arm-switches.jpg" width="640" alt="Two arms with a band below each glove. The left band has an anchor and a boot, the right one a wing and a jetpack"></a>

**Each arm has two switches.** Tap them with the forefinger of the other hand. The arm that doesn’t point has the grappling hook and the magnetic boots, the arm that points has the wings and the jetpack. They glow blue while they are on. They are there without the full body too, on a short cuff behind the glove.

### Jetpack

<a href="docs/images/jetpack.webp"><img src="docs/images/jetpack.webp" width="470" alt="The jetpack lifts a player off a violet plain with turquoise spiral trees"></a>

Choose **Jetpack** in the list at the top right, or tap its switch on your arm in VR. Hold jump to rise, or push the turn stick up in VR. Move the walk stick to tilt the thrust. A light touch climbs while you drift forward, and a full push sends you almost straight ahead.

- **Fuel** lasts 90 seconds by default and refills in 10 seconds on the ground or in water. The gauge is on the back of your hand in VR and in the lower right corner on desktop
- **Thrust** goes from a gentle 2 m/s up to an unreasonable 500 m/s. Set thrust, burn time and fall speed under **Settings → Movement → Jetpack**
- **Where to try it.** Jump off a mountain on a planet, or cross a wide hall in a fractal without changing your scale

**Three ways to steer it in VR.** Choose with **Jetpack steering** on the same tab.

| Setting | The thrust goes |
| --- | --- |
| **Stick** | Up, tilted by the walk stick as described above |
| **Controller top** | Where the top of your controller points, as if the jet were strapped to the back of your hand. Turn the hand over and you dive |
| **Pointing direction** | Where the controller points, as if you held a rocket in your fist. Point ahead and you shoot ahead, which suits sitting players |

Start with low thrust in VR. Fast climbs and long drops are intense.

### Grappling hook

<a href="docs/images/grappling-hook.webp"><img src="docs/images/grappling-hook.webp" width="470" alt="Gloves with launchers on both wrists shoot ropes into a fractal and swing through it"></a>

Switch on **Grappling hook** under **Settings → Movement → Tools**, or with the switch on your arm in VR. There you can wear one hook or two. On the monitor there is one.

- **Shoot and hold.** Aim, then hold the trigger of that hand, **V** on the keyboard or **RB** on a game pad. The rope holds as long as you do. Let go in mid-swing and you fly on
- **Rope in and out.** Push the turn stick up to be pulled in, or down to let out rope. On the keyboard that is Shift and Ctrl, on a game pad RT and LT
- **Launch yourself.** In VR, pull your hand back sharply while the rope holds and you fly toward the hook
- **Swing.** The walk stick swings you, and jump pushes you off a wall. A second rope in the air catches you before you fall
- **Reach** is 150 meters and can be set from 15 to 400 on the same tab. A rope lies around the edges it meets, so the world can get in your way, and you can use that

It works in every 3D fractal and on planets.

### Portal tool

<a href="docs/images/portal-tool.webp"><img src="docs/images/portal-tool.webp" width="470" alt="A violet portal opens in a wall, the player walks through and steps out of a golden one"></a>

Switch on **Portal tool** under **Settings → Movement → Tools**. Shoot one portal at a wall, floor or ceiling and a second one somewhere else, then walk into either and step out of the other. You can see through them, so look before you go.

- **Shoot** with the trigger, the left mouse button or RB. The shot leaves when you let go. Hold it longer for a portal up to three times as large
- **Two sizes.** Each exit changes your scale to match it. Go in through a small one and out of a large one, and the world has shrunk around you
- The first portal is violet, the second golden. After that, the older one moves

Portals work on foot, with the jetpack and with magnetic boots in fractals, but not on planets.

### Magnetic boots

Switch on **Magnetic boots** and walk up the next wall, across the ceiling and down the other side. The view turns with you. Jump under a ceiling and you land on it. The switch is on the **Tools** tab, and in VR also on the arm that doesn’t point. The boots work in fractals, on planets and on moons, and together with the jetpack.

### Wings

<a href="docs/images/wings.webp"><img src="docs/images/wings.webp" width="640" alt="A flier in VR looks along a wing of brown leather on dark struts, with forest and snowy mountains below"></a>

*Low over a forest, with a look along the wing. This is what you see in the headset.*

<a href="docs/images/wings-autumn.webp"><img src="docs/images/wings-autumn.webp" width="470" alt="The other wing, lit from behind, over a slope of red and yellow autumn trees"></a>

*The sun shines through the leather. An amber grove on planet **902**.*

In PC VR with controllers, you can put on a pair of wings. They have no switch in the menu. **Tap the wing on the arm that points** with your other forefinger. It is copper while they are off and turns blue. Then walk to an edge and jump.

| You want to | Do this |
| --- | --- |
| Take off | Beat both arms twice, pull the trigger of your pointing hand, or step off an edge |
| Climb | Small strokes with both arms, or hold that trigger |
| Glide | Hold your arms still, wherever they are comfortable |
| Turn | Lower one hand a little, or use the walk stick |
| Dive, then pull up | Move your hands forward, then back |
| Drop | Draw your hands in to your chest |
| Brake and land | The other trigger, or the walk stick back |

There is no need to spread your arms. Fractalis learns where your hands rest and counts from there. A glide from 10 meters up carries you more than 200 meters, and a long dive ends at 34 m/s. The horizon stays level in a turn, so most stomachs stay calm too. The grappling hook works in flight. The jetpack and the wings take turns, and water folds the wings.

Wings work in every 3D fractal and on planets and moons. A mountain range is the best first flight.

### Water jet

<a href="docs/images/water-jet.webp"><img src="docs/images/water-jet.webp" width="640" alt="A swimmer holds the handles of a brass and teal water jet with both gloves and glides over a reef between glowing vents, corals and fish"></a>

*Sixty-five meters down on planet **2026**, with the lamp on. The dial shows the depth.*

Swim in PC VR and a water jet appears in your hand. Take hold of it with both hands. It goes where you point it.

- **Right trigger** is the throttle, up to 5 m/s. **Left trigger** is the afterburner, four times as fast
- **The lamp** comes on by itself a few meters down. **B** switches it off and on
- **The dial** in the middle shows your speed and your depth
- **Up and out.** Aim for the surface with the afterburner on and you leap out of the water

<a href="docs/images/water-jet-shallow.webp"><img src="docs/images/water-jet-shallow.webp" width="470" alt="The water jet in shallow, clear water, heading for a wall of yellow kelp"></a>

*In the shallows, a kelp forest ahead.*

It comes in the seas of planets and in water you have added to a fractal, on foot and with the jetpack. Let go with one hand and it carries you gently up to the surface. Don’t want it? Switch off **Water jet** under **Settings → Movement → Tools**.

### Three routes to try

| Under Worlds → Journeys | What to expect |
| --- | --- |
| **Flight Journey** | Fly through changing regions, from wide chambers to intricate folds. Adjust biome size and transition width to change the pace |
| **Walk Journey** | Follow bridges through eight realms. The route shrinks to a fraction of its original scale and grows again |
| **Jump Run** | Cross a course of 80 jumps. Try a new layout when you know the original route |

**PC VR options.** Choose gloves or luminous Astral hands. With a compatible OpenXR runtime, **Settings → Controls → Hand tracking** lets you pinch to select menu items and close a hand around a surface to climb. Look at the back of your hand to check frame rate, scale and jetpack fuel.

## Spaceship

Choose **Cockpit** in the list at the top right and you sit in the pilot's seat of a small ship, on the monitor or in VR. Outside is the same fractal or planet as before. The cabin is lit by the sun and the sky of the world you fly through, and by its own instruments when it gets dark.

<a href="docs/images/cockpit-dashboard.jpg"><img src="docs/images/cockpit-dashboard.jpg" width="760" alt="The dashboard of the ship from the pilot's seat: a large main display between two narrow wing displays, side consoles with switches, a golden fractal ahead"></a>

<a href="docs/images/cockpit-black-hole.webp"><img src="docs/images/cockpit-black-hole.webp" width="470" alt="A flight toward a black hole, seen over the dashboard. The ship banks left and right and the horizon on the main display tilts with it"></a>

*A slow weave toward **Event Horizon**. The horizon, the compass and the tapes on the main display follow every move of the ship.*

| <a href="docs/images/cockpit-hanging-city.jpg"><img src="docs/images/cockpit-hanging-city.jpg" width="285" alt="Towers with lit windows fill the windscreen above the dashboard"></a> | <a href="docs/images/cockpit-space-truss.jpg"><img src="docs/images/cockpit-space-truss.jpg" width="285" alt="A lattice of steel girders with strings of lamps, seen from the cockpit"></a> |
| :--- | :--- |
| Between the towers of **Hanging City**. | Inside **Space Truss**, a megastructure from **Showcase**. |

**The main display reads your real flight.**

- An **attitude ball** with horizon, pitch ladder and a marker for the direction you actually move in
- A **heading tape** and a **compass** that shows your heading as a figure
- Tapes for **speed** and **scale** with large figures. The scale runs from 0 at the smallest size to 100 at the largest
- **Proximity**: one ray along the nose measures what lies ahead. The fan shows the range, how fast it closes and the seconds to contact, and a warning lights up before it gets tight

The smaller displays around it run on their own. All of them are drawn by the processor, so the instruments cost the graphics card next to nothing.

### Flying by hand in VR

In the ship your hands wear gloves. Reach for the stick on the right or the throttle on the left and close your hand, with grip or trigger. The glove takes hold of the handle and stays there until you open the hand.

<a href="docs/images/controls-cockpit.png"><img src="docs/images/controls-cockpit.png" width="760" alt="Chart of the ship controls: throttle in the left hand, stick in the right hand"></a>

| <a href="docs/images/cockpit-throttle.jpg"><img src="docs/images/cockpit-throttle.jpg" width="285" alt="The left console with the throttle lever pushed ahead along its gate"></a> | <a href="docs/images/cockpit-stick.jpg"><img src="docs/images/cockpit-stick.jpg" width="285" alt="The right console with the stick pulled back"></a> |
| :--- | :--- |
| The throttle on the left console, pushed ahead. | The stick on the right console, pulled back. |

- **Throttle, left hand.** Push it ahead to fly, pull it back to reverse at up to half speed. It stays where you leave it, and a notch in the middle holds it at stop
- **Stick, right hand.** Tilt your wrist to pitch and roll, and twist it like a doorknob to turn the nose left or right. Let go and it springs back to the middle
- **Afterburner.** While your grip holds the stick, its trigger multiplies the thrust up to four times
- **Thumbsticks.** The left one slides the ship sideways and nudges it ahead and back. The right one turns it and makes it rise and sink

Keep your hands off both and the usual VR controls work as they always do. **Fly direction** on the **Cockpit** tab decides whether you then fly where you look or where your controller points. On the monitor, the stick and the throttle follow what you fly with the keyboard or a game pad.

**Three switches on the left console** work with a fingertip in VR. **LIGHT** is the searchlight and **DARK MODE** turns the world dark. **WARP** charges for a moment, stretches the stars into streaks and drops you into the next world of the collection. Over a planet it takes you to a new planet nobody has visited. Press it again while it charges to call it off. On the monitor, the same jump is **Jump to the next world** under **Settings → Movement → Cockpit**.

<a href="docs/images/shuttle-warp.jpg"><img src="docs/images/shuttle-warp.jpg" width="470" alt="White streaks of stars run out from a blue glow ahead of the dashboard during a warp jump"></a>

**Room to maneuver.** Auto Scale keeps four times its usual distance from surfaces while the cockpit is on, so the nose of the ship stays clear of the walls. The scale bar at your hand is hidden, because the main display shows your scale.

### Fly it from behind

<a href="docs/images/ship-maelstrom.webp"><img src="docs/images/ship-maelstrom.webp" width="640" alt="A white and red shuttle, seen from behind, flies through a tunnel of blue, foaming waves"></a>

*Through the waves of **Maelstrom**.*

| <a href="docs/images/ship-canyon.webp"><img src="docs/images/ship-canyon.webp" width="285" alt="The shuttle from behind, between walls of brown, layered rock with round openings"></a> | <a href="docs/images/ship-coast.webp"><img src="docs/images/ship-coast.webp" width="285" alt="The shuttle from behind, over a turquoise coast with colorful trees and a pink sky"></a> |
| :--- | :--- |
| In **Dawnfall Canyon**. | Along the coast of a planet. |

**Settings → Controls → Third person view** puts the camera behind the ship, the buggy or both, on the monitor and in VR. On the keyboard, **C** switches it. In VR the ship then drives much like the buggy. It has weight, slides outward a little in a bend and rights itself to the horizon.

| Action | PC VR, from behind |
| --- | --- |
| Throttle | Right trigger |
| Brake, then fly backward | Left trigger |
| Turn, nose up and down | Left stick |
| Afterburner | Click the left stick |
| Look around the ship | Right stick left and right |
| Camera distance, 9 to 34 meters | Right stick up and down |

### Step out and look around

| <a href="docs/images/shuttle-observatory.jpg"><img src="docs/images/shuttle-observatory.jpg" width="285" alt="The red shuttle hovers above rows of marbled spheres under a ceiling of stone plates"></a> | <a href="docs/images/shuttle-foundry.jpg"><img src="docs/images/shuttle-foundry.jpg" width="285" alt="The shuttle in white with red wing tips in front of pale towers under a violet sky"></a> |
| :--- | :--- |
| In **Nacre Observatory**, in Crimson Gold. | In **Meridian Foundry**, in the classic paint. |

<a href="docs/images/shuttle-coast.jpg"><img src="docs/images/shuttle-coast.jpg" width="285" alt="A red and gold shuttle with a glass canopy stands in shallow turquoise water below a cliff"></a>

*Parked in a bay.*

Switch to **Flight**, **Walk** or **Jetpack** and you stand beside your ship. It glides down to the ground below, sets its landing legs on the slope and waits there. Come back within 40 meters and choose **Cockpit** to board it. Where there is nothing to stand on, the ship is gone, and you get a new one the next time.

**Ten paints**, from **Classic** and **Midnight** to **Copper** and **Obsidian**, are under **Settings → Movement → Cockpit**. The same tab decides whether the ship lands when you get out.

### Ring race

<a href="docs/images/ring-race.jpg"><img src="docs/images/ring-race.jpg" width="470" alt="A green ring of light hangs between terracotta towers, seen over the dashboard"></a>

Open **Worlds → Journeys → Ring race**, pick **Easy**, **Normal**, **Hard** or **Extreme** and press **Lay a course here**. Fractalis feels its way through the world around you and hangs up to 28 rings along a route that is free to fly. The clock starts at the first ring. Bronze, silver and gold are waiting, and your best time for each course is kept. The ship holds one size and one speed for everybody: 20 m/s at full throttle, up to 80 with the afterburner.

No idea where to begin? **Fly this place** offers 24 prepared starts, from **The Long Nave** to **Vault Break**. Planets, 2D worlds and walking trails have no races.

## Buggy

Choose **Buggy** in the list at the top right. It lands on the nearest surface, in a fractal, on a planet or on a moon, and you sit at the wheel. With the magnetic wheels on, that can be a wall or a ceiling too. Four wheels on long suspension follow the ground, the V8 answers to the trigger, and the jump booster takes you over whatever is in the way.

<a href="docs/images/buggy-xeno.webp"><img src="docs/images/buggy-xeno.webp" width="640" alt="The buggy races over purple ground between glowing mushrooms and twisted trees, fires its afterburner and jumps"></a>

*Afterburner, then the jump booster, in the alien forest of planet **2026**, with **Xenoflora** chosen under **Biomes & forests**.*

| <a href="docs/images/buggy-amber.jpg"><img src="docs/images/buggy-amber.jpg" width="285" alt="The buggy in golden grass under red and yellow autumn trees"></a> | <a href="docs/images/buggy-shore.jpg"><img src="docs/images/buggy-shore.jpg" width="285" alt="The buggy among orange grass and spiral trees beside a pink sea"></a> |
| :--- | :--- |
| **Amber grove**, on planet **77**. | **Crimson steppe**, on the shore of planet **90210**. |

| <a href="docs/images/buggy-seat.jpg"><img src="docs/images/buggy-seat.jpg" width="285" alt="The view from the seat of the buggy: gloves on the steering wheel, the live display behind it and the lit magnet switch on the left"></a> | <a href="docs/images/buggy-lava.jpg"><img src="docs/images/buggy-lava.jpg" width="285" alt="The buggy on a slope of orange, flowing patterns"></a> |
| :--- | :--- |
| At the wheel. The display behind it shows your speed, revs and gear, and the switch on the left holds the magnets. | In a fractal, **Harmonic Pillars**. |

| Action | PC VR | Game pad | Keyboard |
| --- | --- | --- | --- |
| Drive | Right trigger | RT | W |
| Brake, then reverse | Left trigger | LT | S |
| Steer | Grip the steering wheel, or use a stick | Left stick | A, D |
| Afterburner | Click the left stick | Click the left stick | Hold Shift |
| Jump booster | A | A | Space |
| Magnetic wheels | The switch left of the wheel, or Y | RB | Y |

- **Take the wheel.** In VR, close your hand on the rim and turn it, with one hand or two. The gloves hold on
- **Read the dash.** The display behind the wheel is live. It shows speed, revs, gear, throttle and brake, the afterburner and the state of the magnets
- **Set it up your way.** **Settings → Movement → Buggy** has the top speed (5 to 80 m/s, more with the afterburner), jump strength, gravity, engine volume and six paints. The first one, **Trail Orange**, has seen some years of dust and gravel
- **Steady cam** on the same tab takes the small bumps out of your view. Hills, slopes and walls still come through, and the driving stays the same. Try it if a rough ride bothers you in VR
- **Third person view** shows the buggy from behind, on the monitor and in VR. On the keyboard, **C** switches it. **Camera distance** goes from 3.5 to 14 meters, and the camera comes closer by itself where it is tight. In VR, the right stick turns the view and sets the distance, and you steer with the left one
- **It gets you back.** Drive off an edge into nothing, or end up on your side, and a moment later you stand on the last safe ground. **Back to safe ground** on the **Buggy** tab does the same at once
- **It floats**, so a lake is no obstacle
- **Too small a world?** Where a full-size buggy finds no room, you and the buggy shrink until it does

### Buggy race

<a href="docs/images/buggy-race-tumbler.jpg"><img src="docs/images/buggy-race-tumbler.jpg" width="640" alt="Buggies race on a dark road with violet strips up the inside of a bronze shaft"></a>

*The Tumbler climbs the walls of a bronze shaft and crosses its ceiling.*

Open **Worlds → Journeys → Buggy race** and choose one of eight courses, each laid through a real fractal. Drive one to nine laps against up to seven opponents on **Easy**, **Normal** or **Hard**. There are loops, jumps and stretches on walls and ceilings where magnets hold you. Fall off, and three seconds later you are back on the road. Too slow in a loop, and you drop out of it.

Your best times are kept for each course. If loops upset your stomach in VR, **Loops from behind** shows you those parts from outside the car.

### Magnetic wheels

<a href="docs/images/buggy-magnets.webp"><img src="docs/images/buggy-magnets.webp" width="470" alt="The buggy drives once around a golden Mandelbulb in space, upside down on its lower half"></a>

*Once around a Mandelbulb. Nothing but the magnets holds the buggy.*

Flip the switch on the left of the steering wheel with a fingertip, or press **Y** (**RB** on a game pad), and the wheels hold on to whatever they touch. Drive up a wall, across the ceiling, or once around the whole shape. The switch lights up while they hold, and the dash shows it too. They are off by default. Jump, and you let go of the wall for a moment.

Fast driving with jumps is intense in VR, and driving on the ceiling even more so. Start with a low top speed.

## Controls

These are the defaults. Change them under **Settings → Controls**, where **Keyboard bindings**, **Mouse**, **Gamepad** and **Controller bindings** each have a page. Every button of a controller can also carry a second action on a long press.

### Keyboard and mouse

| Action | Key or button |
| --- | --- |
| Fly forward, left, back, right | W, A, S, D |
| Rise and sink | Space, Ctrl |
| Fly faster | Hold Shift |
| Look around | Drag with the right mouse button |
| Roll left and right, tilt up and down | Arrow keys, in free flight |
| Orbit the view, pan | Drag with the left button, drag with the middle button |
| Change scale | Mouse wheel, or E and Q |
| Zoom in a 2D world | Hold the left mouse button to zoom in, the middle button to zoom out |
| Auto Scale on or off, in the buggy its magnetic wheels | Y |
| Lamp | F |
| Third person view, in the ship or the buggy | C |
| Throw a light probe | G |
| Shoot the grappling hook and hold on | Hold V |
| Shoot a portal | Left mouse button, with the portal tool |
| Back to where you arrived | R |
| Show or hide the menu | Tab or Esc |
| Graphics quality | 1 to 6 |
| Screenshot | F12 |
| Full screen | F11 |
| Music on or off | M |
| List of bindings | F1 |
| Open a world file | Ctrl+O |

On foot, W, A, S and D walk and Space jumps. With the jetpack, hold Space to rise.

### VR controllers

<a href="docs/images/controls-vr.png"><img src="docs/images/controls-vr.png" width="760" alt="Chart of the default VR controller layout"></a>

- **Two ways to fly.** Push the left stick to move where you look, or point the right controller and squeeze its trigger to fly where it points
- **Speed.** Click the left stick for twice the speed. While you fly with the stick, the right trigger adds up to four times. While you point to fly, squeeze the left trigger as well for four times
- **Turn, rise and sink** with the right stick
- **Tilt and roll.** Hold the left trigger first, then move the right stick. Up and down tilts the world, left and right rolls it
- **Scale.** Hold the right grip and move the right stick up or down, in every way to move. Or hold both grips and pull your hands apart or push them together
- **Reshape.** Hold the left grip alone and pull your hands apart, and the [formula itself changes](#generating-a-world). On a planet, the same grip reshapes the land
- **Menu size.** With the menu open, hold the left grip and push the left stick up or down
- **On foot** the left stick walks and A jumps. Grip a surface to climb
- **Tools on foot.** A trigger shoots the grappling hook of that arm, and the trigger of the pointing hand fires the portal tool. The [switches on your arms](#your-body-in-vr) turn the hook, the boots, the wings and the jetpack on and off
- **B is the lamp**, also that of the [water jet](#water-jet)
- **Vibration.** Your controllers answer to the engine and the ground under the buggy, the ship, the jetpack, a climb and the menu. **Settings → Controls → Vibration (%)** sets the strength. Zero turns it off

**Left-handed controls** mirror the layout. With hand tracking, you pinch to select in the menu and close a hand around a surface to climb.

### Game pad

<a href="docs/images/controls-gamepad.png"><img src="docs/images/controls-gamepad.png" width="760" alt="Chart of the game pad layout"></a>

Fractalis flies with an Xbox pad or any other pad that Windows sees as an XInput device, on the monitor and in VR. Plug it in, also while the app is running. Keyboard, mouse and VR controllers keep working beside it.

- **Sticks.** Left to fly forward, back and sideways. Right to turn and to look up and down. Hold the left stick down for a boost, press the right one to switch smoothing
- **Triggers and shoulder buttons.** RT rises and LT sinks. In a 2D world they zoom. RB and LB roll
- **D-pad.** Up and down change your scale, left and right your flight speed
- **Buttons.** A switches Auto Scale, B the lamp, X takes the next way to move, Y takes you back to where you arrived. Menu opens the panel and View switches Dark Mode
- **On foot** A or RT jumps. Hold it for the jetpack. RB shoots the grappling hook or a portal. With both tools on, LB takes the hook
- **In the buggy** RT drives, LT brakes and reverses, A jumps, RB switches the magnetic wheels and the left stick steers. Click it for the afterburner
- **In the menu** the D-pad walks from button to button and moves the sliders. A presses, B goes back
- **In the menu in VR** you can also use your head. Look at a button and press A, or hold A to drag a slider. **Settings → Controls → Gamepad menu** chooses between the D-pad, your head and both

## Music and sound

Open **Settings → Music**. Pick a track, browse folders, shuffle your playlist or add your own Ogg Vorbis and MP3 files. **Music generator** creates a continuous ambient soundtrack. **Audio reaction** lets the scene respond to the music. Pulsing light costs almost nothing. Letting the whole shape swell is much more expensive.

### Song fractals

Put on a song and let it write the formulas. **Settings → Music → Song fractals → Start Song fractals** analyzes the track and builds a sequence of shapes from it. By default, a new fractal arrives about once a second and morphs into the next one on the beat. The same song with the same settings gives you the same journey every time.

- **Seconds per fractal** sets the pace from half a second to four seconds
- **Depth of change** decides how far each shape may wander from the last
- **Living light** lets the glow follow the music too
- **Keep moment** saves the shape in front of you to **My Worlds** and stops the show

The show opens in a world of its own, and your current world stays in the history. It asks a lot of the graphics card and changes quickly, so try it on the desktop before you put on a headset. Song fractals run on PC only.

The environment has its own volume control for waves, surf, rain, wind and bubbling lava. Toggle **Underwater muffling** and cross the waterline to hear the difference.

## Photos and video

**Quick screenshots on PC.** With the panel open, press **F12** to save the view with its controls to **MyPhotos**. In PC VR, the shortcut captures the left eye, including the panel and pointer. Turn on **Settings → Graphics → VR Desktop Mirror** if you also want people at the monitor to see your menu. For a clean image without the controls, use **Recording → Photo**.

**Recording** on PC offers four ways to capture a scene.

| Tool | Good for | How it works |
| --- | --- | --- |
| **Photo** | A print, wallpaper or a view to revisit in VR | Frame a perspective shot or a 360° panorama. Use supersampling or **Ray light** on supported scenes for softer shadows and indirect light |
| **Keyframe Animation** | A planned camera move or time-lapse | Set a key at 0 seconds, move to a new viewpoint at 5 seconds and record the next key. Preview the transition and edit individual keys. Keyframe exports are silent |
| **Journey Recording** | A spontaneous flight or an on-screen tutorial | Record your path, changes of scale, scene edits and world switches. Render the path afterward with your choice of quality, camera smoothing, music and sound effects |
| **Film camera** | A film of yourself in PC VR | Put a camera into the world. It films you with body and helmet while you play |

**To record a clean flight**, leave **Hide UI and pause** on, press **Start recording journey** and close the menu. Menu time and idle periods are skipped. Switch it off for a tutorial that shows the interface. Stop the recording, choose the export settings and keep the result open to render another version with **Export again**.

**A repeatable camera move.** In Keyframe Animation, frame an arch and press **Record camera movement**. Move the playhead forward, fly inside, change scale and press the same button again. Beyond the arch, turn back toward it and record a third camera key at a later time. Use **Record settings keyframe** when you only want to capture changes such as lighting. Preview the path before exporting. If it cuts through a wall, add a key in the middle of the opening.

### Record in sections and compare renders

**Session slots** hold separate takes until you quit the app. Capture a flight into a cavern, record a walk as a second take, then arrange the sections before export. A deliberate scene change remains a cut. Playback reconstructs motion between recorded samples, and **Camera smoothing** can reduce headset micro-movements in the exported shot.

The renderer can replay a Journey at a higher quality than you used while flying. Choose **View distance** during export when a large interior needs more distant detail. **Export again** lets you compare settings from the same recording. You can include the track present at the start of the take and set the sound effects separately. They are recorded as you heard them while flying.

**You are in the picture.** A Journey recorded in VR keeps your gloves with every finger, and your body if **Full body** is on. **My gloves** and **My body** on the page before the export leave them out. Strokes through fur are kept too. The buggy is in the picture as well, with you at the wheel or parked. The ship, the water jet, the portal tool and your opponents in a buggy race don’t appear in Journeys yet.

### Film camera

Go to **Recording → Film camera** in PC VR. **Put it in front of me** sets the camera down two meters ahead of you, **Put it here** where your head is. A small screen floats at its place and shows what it sees. **Camera follows me** turns it after you and zooms in when you are far away. **Show on the monitor** puts its picture on your PC screen.

Choose 720p, 1080p or 1440p, 30 or 60 FPS and one of three qualities, then press **Record a film**. You get an MP4 with all sound effects, without the music. Switch on **Full body** to be seen from head to toe. The camera draws its picture in addition to yours, so 60 FPS costs twice as much graphics power as 30.

### Keep a Journey as a file

A Journey doesn’t have to become a video right away. After a recording, in the headset or on the desktop, press **Save as a file, make the video later** and give it a name. The file holds your path, the worlds and the light instead of a picture, so it stays small and you decide on size and quality later.

Files can only be loaded and put together in Desktop Mode, not in VR. There, press **Load Journeys** under **Recording → Journey Recording** and pick as many files as you like. **Up**, **Down** and **Sort by name** put them in order. **Remove** only takes one off the list. **Review & export all** then makes one MP4 of them all.

Two things stay outside the file. Pictures of the menu are left out, so export a tutorial before you quit. And the song is only noted by its place on your PC, so keep it there.

### Choosing an export

- **Flat MP4** supports landscape or portrait, 720p through 2160p, and 30 or 60 fps. Choose rendering detail separately from the LOW, NORMAL and BEST encoding presets. You can fly at a modest quality setting and render the same trip at Cinematic quality
- **Half SBS and Full SBS** give a stereoscopic view on a virtual cinema screen. Choose side-by-side, left eye first, in your player
- **VR180 3D** renders a forward hemisphere at 4K or 8K. You can turn your head during playback while the recorded camera carries you along the route
- **360° photos** let you look in any direction from one fixed point. Use **View last 360°** to check the result

Video export requires an NVIDIA card with NVENC. The app offers to download the video tools when you first need them. The download is about 323 MB. Keep about 750 MB free for the installation. Higher resolutions and stereo rendering take longer and need more graphics memory. Photos and movies go into **MyPhotos** and **MyVideos**. **Open user files** on the Recording page opens the folder that holds them.

## Graphics and comfort

The cost of a view depends on the formula, iteration count and how much fine detail fills the screen. A tiny fold seen up close can take more GPU time than a whole skyline. For a quick fix, use the checklist in [If it stutters](#if-it-stutters). This section explains what the settings do.

- **Settings → Graphics** is one long list. Every row has a **?** that explains what it does and what it costs
- **Let Auto do it.** Press the **A** beside **Detail level**, **Sun shadows** and **View distance**. One automatic watches the time your card takes and balances the three with the size of the picture
- **Frame rate limit** follows your monitor, so the card doesn’t draw pictures nobody sees. Set it lower to keep the fans quiet
- If a heavy scene slows down, adjust **View distance**, shadows and adaptive resolution. On supported GPUs, **DLSS** reconstructs a higher-resolution image and **Variable Rate Shading** can reduce work in parts of the view
- In PC VR, check the display on the back of your hand while moving. **Adaptive VR** lowers the resolution under sustained load. **Gentle** is the default and keeps at least 85%. **Balanced** goes down to 70%, **Performance** to 50%, and **Off** keeps it fixed. It works upward too. When the card has time to spare, it raises the resolution, up to the full eye image, and gives that back first when the load returns. The Graphics page shows the size it renders and, in brackets, the full size of the eye image. Adjust turning under **Settings → Movement → Comfort**
- **Supersampling** goes the other way. With a fast card, raise it up to 200% for a sharper image in PC VR
- **Settings → Interface** changes the panel design and accent color, with themes from retro to steampunk. **UI · 2D / UI · 3D** chooses flat or raised controls independently on desktop and in PC VR. With desktop 3D enabled, buttons depress under the mouse pointer. In PC VR your controllers wear the theme too, with its colors, materials and lit buttons
- **Settings → Language** switches the menu between English and 16 other languages

**Reading the display on your hand.** A 90 Hz headset has about 11.1 ms for each frame. At 72 Hz the budget is about 13.9 ms. If a complex interior runs slowly, hold the same view and change one option at a time. Try shadows first, then view distance. VRS can reduce shading work toward the edges of the view. Adaptive resolution changes the number of pixels rendered across the whole view.

**VR Frame Generation** is an experiment for heavy worlds in PC VR. It uses OFXR, a separate program that Fractalis offers to install, to add an in-between frame to each rendered pair. **2×** renders at half the headset rate and doubles it. **Auto** leaves fast worlds at full rate and goes up to 4× on slow ones. The change needs a restart. The picture can look restless, so it is off unless you switch it on under **Settings → Graphics**.

**Refine while still** uses stationary viewing time to improve the image on supported scenes. It is useful when you stop to study a complex surface. The desktop mirror, shadow settings and adaptive graphics controls can be tuned independently for a headset session.

### Magic Eye

<a href="docs/images/magic-eye.jpg"><img src="docs/images/magic-eye.jpg" width="760" alt="A random-dot pattern in which a hidden fractal appears when you look through it"></a>

**Settings → Graphics → Magic Eye** turns the picture on your monitor into a random-dot stereogram, live. Look through the screen as if at something far behind it, until the two dots at the bottom become three. Then the fractal stands out of the pattern, without a headset or glasses, and you can keep flying. Fifteen settings change the depth and the pattern, and **Random look** rolls a new one. It works on the desktop only.

*Try it with this one. Can you see the Mandelbulb? Click the picture if it is too small on your screen.*

<a href="docs/images/magic-eye.webp"><img src="docs/images/magic-eye.webp" width="640" alt="A moving stereogram: the pattern shifts while a hidden body turns to and fro"></a>

*And this one moves. Once you have the depth, hold on to it and watch the shape turn.*

## Standalone Quest

The Meta Quest 3 edition runs on the headset without a PC. It is a separate app built around a mobile chip, so it is calmer and more limited than the PC version. Planets, the spaceship, the buggy, the jetpack, wings, the water jet, the grappling hook, the portal tool, magnetic boots, Endless Rooms, own formulas, Formula Forge, Song fractals, smart materials, the new skins, fire, shooting stars and journeys need the PC edition.

Fly in a real-time stereo preview, then hold a viewpoint while a more detailed 360° panorama fills in. Turn your head to inspect the scene as it renders. The headset shows worlds supported by its installed renderer.

- Open the panel with left Menu or X. Navigate with a stick and A, point and squeeze the trigger, or use supported hand gestures
- **Gallery** takes the place of PC Recording. **Save panorama** stores a stereo view on the headset. Open **Saved views → View in 360°** to revisit it
- The Quest menu keeps its own layout, with **Light**, **Graphics**, **Controls** and **Music** as separate pages
- Try **Light → Place lights** to position lights in a panorama. Move a luminous ring, aim a beam at a surface and watch it bounce
- Under **Gallery → While rendering**, choose **Companions** or **Star Garden**. You can also launch **Fractal Rush** directly from Gallery

## Community

Open **Worlds → Community** to browse as a guest. Search by title, preset or formula, then choose **Explore this view** to open the saved scene. Where available, the card shows the exact preview the creator saved. Older posts without a picture get a local preview.

On PC you can share every kind of world: fractals, planets and their moons, worlds that change over time and your own formulas. The standalone Quest edition leaves out the kinds it doesn’t know.

**To share your own discovery**

1. Save your view in **My Worlds**. Check the picture and give it a name other people can find
2. Open **Sign in / Join** in Community. Pick a unique password. The entry is visible on the display, so pause any screen sharing first
3. Choose **Share** on the saved card. You can have up to 50 shared worlds at once. Withdraw a post under **Mine**
4. Rate a favorite, open **Send message** on a creator’s post, or use **Inbox / Submit Formula** to send a mathematical idea for review

**What becomes public?** Sharing publishes the world settings, viewpoint and preview, including any artwork visible in the image. If the world is an own formula, its text becomes public as well. Your original texture and skybox files, saved positions and journeys stay on your device, so another person’s live view may differ. The app checks the live listing, downloads published world data from GitHub and caches it locally. A repeat visit can reuse the saved picture and scene. Withdrawing a post cannot recall copies already saved by other people. Messages and formula submissions stay out of public downloads.

**Message limits.** Each account can send 10 messages or submissions per minute and 100 in a rolling 24 hours, including at most 10 formula submissions. Each message must fit both limits of 1,000 characters and 1,024 UTF-8 bytes. Formulas can use up to 8 KiB. Each two-person conversation keeps its latest 1,000 messages in both directions combined.

## Help and feedback

Share a discovery in [Discussions](https://github.com/VinceCrusty/Fractalis/discussions) or [report a bug](https://github.com/VinceCrusty/Fractalis/issues/new). Include your platform, graphics card, app version, world or seed, and the steps that reproduce the problem. For slow worlds, add the matching lines from `Slow Worlds.log`. If the graphics driver fails, Fractalis starts again by itself in the same world and writes down what the card was doing in `Graphics Errors.log`, in the same folder. Please attach that one too. Remove personal information from screenshots and logs.
