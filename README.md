<div align="center">

# Fractalis

**Explore, shape and film fractal worlds in real time**

[Downloads](https://github.com/VinceCrusty/Fractalis/releases) · [Discussions](https://github.com/VinceCrusty/Fractalis/discussions) · [Report a bug](https://github.com/VinceCrusty/Fractalis/issues/new)

</div>

<a href="docs/images/soft-mandelbox-torus.jpg"><img src="docs/images/soft-mandelbox-torus.jpg" width="520" alt="Soft Mandelbox Torus, a blue interior of nested, ribbed arches"></a>

*Inside **Soft Mandelbox Torus**. Find any of the scenes pictured here by typing its name into the search box on PC.*

Fly into a cavern and pick a tiny gap in the rock. **Auto Scale** shrinks you as you approach, until the gap opens into a canyon of its own. Land on the wall, climb a ridge, or change the formula and watch the landscape rebuild around you.

> **Free at launch · First public build coming soon**  
> Look for your platform under **Assets** on the [Releases page](https://github.com/VinceCrusty/Fractalis/releases). Fractalis loads **Community worlds** packs automatically. Neither those packs nor GitHub’s “Source code” archives install the app.

[First flight](#first-flight) · [Worlds](#worlds-and-collections) · [Generator](#generating-a-world) · [Evolution](#fractal-evolution) · [2D exploration](#2d-deep-zoom-and-3d-exploration) · [Planets](#planets-and-moons) · [Editing](#editing-the-fractal) · [Materials](#materials-and-wildlife) · [Lighting](#light-weather-and-water) · [Movement](#flight-walking-and-climbing) · [Sound](#music-and-sound) · [Recording](#photos-and-video) · [Quest](#standalone-quest) · [Community](#community)

## First flight

Fractalis runs on **Windows desktop**, in **PC VR through OpenXR**, and in a separate **standalone Meta Quest 3** edition. This guide follows the PC menus. The [Quest section](#standalone-quest) covers the different ways to fly, render and save a view on the headset.

1. Open **Worlds → 3D Worlds**. Try **Palladium Labyrinth** for a trip inside a structure. The magnifying glass in the title bar searches worlds and settings.
2. Open the **…** menu on a supported world and choose **Find interior**. The app searches for an opening with room for the camera and adjusts your scale. Try **Find another** in Controls for a different starting point.
3. Switch on **Auto Scale** and fly toward a small opening. Watch the features around its rim grow into structures large enough to fly through. Stop moving to inspect the details.
4. Open **Light → Sun orbit** and let the shadows move across the walls. For a completely different view, try **Dark Mode** and throw a light probe into the next chamber.
5. Choose **My Worlds → Save current world**. This saves the scene and your viewpoint, so you can return to the same opening.

### Default PC controls

| Action | Desktop | PC VR with right-handed controls |
| --- | --- | --- |
| Move | W, A, S, D. Space and Ctrl change height in flight | Left stick for head-relative movement, or point the right controller and squeeze its trigger |
| Look around | Drag with the right mouse button | Look around naturally. Turn with the right stick |
| Speed up | Hold Shift | While moving with the left stick, squeeze the right trigger for up to 4× speed |
| Change scale | Scroll over the feature you want to explore | Hold the right grip and move the right stick up or down |
| Toggle Auto Scale | Y | Y on the left controller |
| Find your bindings | F1 or **Controls → Keyboard bindings** | **Controls → Controller bindings** |

On desktop, drag with the left mouse button to orbit and the middle button to pan. Tab or Esc shows or hides the panel. **Controls → Set Quick Buttons** lets you pin two frequently used switches or leave them on automatic. Bind a second action to a long press, switch the pointer hand, or display the labeled controllers in VR.

## Worlds and collections

Browse hundreds of examples grouped by structure, pick a collection, or page through **All 3D Worlds**. Mark a favorite to keep a shortcut. Save a copy in **My Worlds** to keep your own camera, lighting and edits.

- **3D worlds** include Mandelbulbs, Mandelboxes, Pseudo-Kleinian caverns, quaternion shapes, folded solids, branching structures, strange attractors and hybrids. Try the **Living Realms** collection for worlds that change as you travel.
- **2D and 2½D** include classic escape-time sets and relief views. Some 2D worlds can also open a separate, freely flyable 3D interpretation of the current view.
- **Higher dimensions** appear as slices through selected 4D formulas. Change the slice or rotate it through another plane to reveal parts of the shape that were outside your view.
- **My Worlds** gives each saved view its own card. Use **…** to rename, update, share or remove it. Choose **Generate** on a compatible card to create a relative of that particular world.
- **Import on PC** opens saved Fractalis worlds (`.fworld`) and supported Mandelbulber scenes (`.fract`) with Ctrl+O. Formula and renderer support varies between scenes.

| <a href="docs/images/basalt-constellation.jpg"><img src="docs/images/basalt-constellation.jpg" width="285" alt="Basalt Constellation, an orange lattice suspended in a star field"></a> | <a href="docs/images/seahorse-coast.jpg"><img src="docs/images/seahorse-coast.jpg" width="285" alt="The Seahorse Coast, a 2D Mandelbrot zoom with dark coves and glowing filaments"></a> |
| :--- | :--- |
| **Basalt Constellation** · In 3D, fly toward one of the larger openings, then turn around and look back through the lattice. | **Mandelbrot · The Seahorse Coast** · In 2D, follow one glowing filament until it splits. Zoom around the split to find the next spiral. |

### 2D deep zoom and 3D exploration

Explore Mandelbrot, Julia, Burning Ship, Tricorn and higher-power variants. The **Shape** controls let you tune iteration limits, switch the coloring style and adjust the palette. Try the same filament with the smooth escape-time palette and an orbit-trap style. One shows how long a point takes to escape, while the other brings out patterns in the path that point took.

On PC, hold the left mouse button to zoom in and the middle button to zoom out over the part you want to inspect. In PC VR, the 2D world fills your field of view, so you can turn your head to look around without aiming at a floating monitor. The renderer reuses a shared image for both eyes as you look around and switches to perturbation at deeper magnifications to keep nearby points distinct. **2D VR detail** controls the trade-off between sharpness and GPU cost.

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
| A new mathematical starting point | **Random formula**, **Experimental IFS** or **Equation Lab** | Try different formula combinations, repeated transformations, or reroll individual X, Y and Z expressions |

A seed is useful for repeating an experiment with the same settings. Save the **world** if you also want to preserve manual changes and the exact view you found.

**One find, three experiments.** Save a view you like, then open its **…** menu in My Worlds and choose **Generate**. This keeps the formula or combination that produced the view. For a smaller change, reopen the saved world and use **Mutate this world** with a low strength. For a third version, leave the geometry alone and load a look from **My materials**. Save each as a new world if you want to compare them side by side in the gallery.

### Scene Composer and Architecture

**Scene Composer** separates the ground, centerpiece and surroundings. Try **The Hanging Citadel**, then change the ground to **Silk dunes** or **Basalt coast**. Use **Centerpiece → From Worlds** to bring in a gallery favorite or one of your saved scenes. Adjust the center size and height independently of the surrounding forms. **Frame center** takes you back to the main object.

**Architecture** generates spaces you can enter. Pick a library, cathedral, machine hall or alien ruin, then choose **New variation** to keep the building type. **Random building** changes the type as well. Use **From seed** to revisit a layout.

### What each experimental generator changes

- **Random formula** varies the mathematical recipe. Compare it with **Generate** on a world card, which starts from that world's formula or combination.
- **Experimental IFS** combines repeated transforms such as folding, scaling and rotation. A small change to a transform can change how branches connect or where openings appear.
- **Equation Lab** builds recursive expressions for the X, Y and Z coordinates. Reroll one axis to see its effect on the shape, then keep the coordinates you like.
- **Architecture** includes impossible stairways, temples, space stations and megacities. Use **Edit shape** to adjust features such as window rows, bridges, pillars and recursive inlays on compatible buildings.

Record a seed with its generator and source settings when you want to reproduce the starting point. Use **Save current world** after hand-editing the result.

## Fractal Evolution

Open **Generator → Fractal Evolution → Start Discover** to search for new shapes by changing the calculation repeated inside the fractal. A program might fold space, swap two axes, apply a scaling rule and feed the result into the next iteration. The GPU tests candidates locally and presents a shortlist you can open, explore and edit.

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

Prefer to pick the next generation yourself? **Survival Mode** presents nine candidates. Choose the ones worth keeping, grow another generation and revisit the lineage in **Family tree**. For more specific structures, open **Structure Lab** and search a family of sphere constructions or try **Search all families**.

## Planets and moons

On PC, open the **Planet** panel in **Worlds** to generate a planet from a seed. Start in orbit, fly toward the surface and continue down to the trees. The approach gradually aligns the camera toward the local horizon. On foot, gravity points toward the center of the planet, so the ground stays beneath you wherever you land.

- **Terrain and biomes** include ridges, valleys, water, caves and forests. Tree and grass density can be tuned separately. Use the same seed to revisit the same terrain.
- **Ocean and caves** share the planet's terrain. Dive to explore reefs, submerged passages and bioluminescent life. Try Dark Mode near luminous cave crystals to see the light they cast on nearby rock.
- **Day and night** follow the direction of the sun. Let the planet turn and watch the shadow line travel across the terrain.
- **Moons** can be approached and landed on. Explore craters and caves, or try a longer jump in lower gravity and look back at the parent planet.
- **Galaxy exploration** generates systems as you approach them. You can fly from space down toward a planet's surface in the same trip.

## Editing the fractal

The available controls follow the current formula. A single formula may have extensive **Shape** controls without offering a hybrid block editor.

- **Shape** changes the geometry. Iterations determine how often the rule runs. Power, fold limits, Julia constants, offsets and rotations change what happens during each pass. Use the small **− / +** buttons for fine adjustments.
- **Formula** exposes the individual steps of compatible hybrids. Select a block to see its parameters. A rotation inside the repeated calculation can turn a straight passage into a spiral.
- **World Layout** controls repetition and mirroring for supported worlds. Compare a single structure with a repeating field.
- **Sculpt** lets you work on a miniature in VR. Hold the model in one hand and position a **Slice** or **Fold** with the other. On desktop, set the axes and values directly.
- **Animation** moves the shape while you explore. Try rotation, morphing and **Formula speed** on an animated world. Use [Recording](#photos-and-video) to plan a camera move or make a movie.

<a href="docs/images/shape-editor.jpg"><img src="docs/images/shape-editor.jpg" width="470" alt="The desktop Shape editor beside the gold Mandelbulb of Aureate Citadel"></a>

**Try it in Aureate Citadel.** In **Fractal → Shape**, vary **Power** a little at a time and watch the large lobes reorganize. Return to the starting value, then increase **Iterations** while looking at the rim of a lobe. Power changes the rule itself. More iterations let the renderer follow the rule farther into fine detail, at a higher GPU cost.

### Living Worlds

Open **Fractal → Animation → Living Worlds** on a supported 3D scene. The geometry changes gradually as time passes. Watch from a familiar ledge to see a nearby passage widen, or follow a new route as the folds move. This controls the world itself. Use **Keyframe Animation** when you want to plan what the camera does over time.

## Materials and wildlife

**Material** has five tabs. Try the same view in each one to see how much of a landscape comes from its surface.

| Tab | What you can do |
| --- | --- |
| **Classic** | Start with a palette, use multicolor patterns or open **Distance colors** to make a custom gradient. Try **Earth to Canopy** to move from brown to green with distance |
| **Procedural** | Open **Edit procedural** to alter the pattern itself. Try glowing lava seams with the sun turned down |
| **My materials** | Save the current combination, apply it in another world, or update, rename and delete saved looks |
| **PBR** | Apply physical surface textures such as metal, stone or bark. Adjust brightness and blending, or use the texture alone. **Pick tiling** lets you point at a wall and set the scale from that distance |
| **Flora & Fauna** | Grow grass, trees, ferns or coral. Choose creatures, change their density and range, and adjust how strongly luminous animals light nearby surfaces |

| <a href="docs/images/sporulating-canopy.jpg"><img src="docs/images/sporulating-canopy.jpg" width="285" alt="Tall green columns and shelves in Sporulating Canopy"></a> | <a href="docs/images/verdigris-reef.jpg"><img src="docs/images/verdigris-reef.jpg" width="285" alt="Pale ridged loops of Verdigris Reef against a turquoise horizon"></a> |
| :--- | :--- |
| **Sporulating Canopy** · Follow the columns down through the canopy. | **Verdigris Reef** · Fly under a ribbed arch to find a sheltered view. |

**Make a texture fit a wall.** Fly close enough to see the surface clearly and stop. In **Material → PBR**, select a texture and use **Pick tiling** on the wall. Choose **Pure PBR** to remove the underlying color treatment. Leave **Auto tiling** on to refit the texture as you explore different scales, or turn it off to keep your manual setting.

**Try a reef.** Enable water under **Light → Environment**, then add coral, fish and jellyfish. Dive below the surface and lower the ambient light. The glow on a passing fish and the light it casts on the rock are easiest to see in a narrow channel.

### Custom materials and inhabited scenes

- **Use your own textures.** Add a texture folder under `textures` beside the PC executable. A color map is enough to start. Add normal and roughness maps to control how the surface responds to light. The app builds a thumbnail for the material browser.
- **Save the whole look.** A **My materials** entry can carry the palette, procedural parameters or PBR choices across worlds. Use **Update** to revise an existing entry after adjusting it in the scene.
- **Dress a large scene.** Set the plant density and visible range independently. Try moss, grass or ferns at ground level, trees or vines around larger structures, and coral and sponges underwater. Supported models use different levels of detail with distance.
- **Watch the wildlife.** Enable fish or jellyfish in a flooded cavern and use the range and density settings to fit the size of the room. Luminous creatures can illuminate nearby rock. The lighting strength is adjustable separately from the presence of the creatures.

## Light, weather and water

- **Lighting presets** give you a starting point. Change the sun direction, exposure and color, then enable **Sun orbit** to move the sun. Shadow quality is adjustable in Graphics.
- **Background Glow** colors the space behind the fractal. **Skyboxes** puts a panorama around it. To add your own on PC, place a 2:1 equirectangular JPG or PNG in `%LOCALAPPDATA%\Fractalis\Skybox`.
- **Environment** combines fog, rain, snow, wind, water, lava and waterfalls. Set the surface level from your current view. Adjust wave height and underwater visibility, then compare **Blackwater**, **Toxic sea** and **Storm**.
- **Diving on PC.** Choose **Light → Environment → Water**. Watch small bubbles rise past you as you dive. Switch on **Underwater distortion** for a subtle shimmer. You can turn either effect off independently. Bubbles start on and distortion starts off.
- **Dark Mode** lets you take the ambient light down to black. Raise **Twilight** to bring the outline of the cave back. Explore with a flashlight, moving colored lights or **Living light**. Adjust intensity, reach and pulse to suit the room.
- **Light probes** let you illuminate a passage before entering. In VR walking mode, reach over your shoulder, grip and throw. Set the color, brightness, range and lifetime under **Light → Light probes**.

<a href="docs/images/cinder-synapse.jpg"><img src="docs/images/cinder-synapse.jpg" width="285" alt="Cinder Synapse, with molten orange veins winding around connected spheres"></a>

**Try a lighting study in Cinder Synapse.** Save the starting view. Switch on Dark Mode, lower Twilight and turn off moving lights. Sweep the flashlight across the nearest sphere, then send a light probe into a gap beside it. The silhouette makes it easy to see how much of the space is hidden from the first viewpoint.

### Build an environment around your viewpoint

**Set below me** positions the water or lava from your current horizon and centers the level adjustment around that surface. Lower **water clarity** for a murky lagoon or raise it to see deep into a grotto. Waves, foam and spray are easiest to see from around the waterline. **Waterfalls** can be toggled separately, and placed waterfalls are stored with the scene.

For a dark cave, set **Twilight** near zero and use a flashlight or a thrown probe to reveal the nearby folds. For daylight, let **Sun orbit** move the sun and choose the shadow quality that suits your GPU. **Atmosphere density** adds distance haze and softens the transition into the skybox.

## Flight, walking and climbing

**Free flight** is useful for finding an entrance. **Auto Scale** helps you follow it as it narrows. Distance-based speed changes how fast you move near a surface. To return to a particular ledge later, save a position under **Controls → Positions & camera tours**.

**Two ways to slow down.** To change how far from a surface Auto Scale responds, adjust **Controls → Auto Scale distance**. If you like your scale but overshoot the doorway, adjust your flight speed and distance response instead. You can also turn off Auto Scale and use the mouse wheel or the VR grip to set the scale by hand.

Under **Controls → Walk mode & hands**, you can set walking speed, jump height, ascent speed and gravity separately. Grip a surface with a VR hand and pull yourself up. Enable **Climb launch** to push away from it, or try **Arm locomotion** to move by pushing against the ground. In a regular walk, the **Portal tool** links two surfaces. Aim at a broad, clear landing spot for the second shot.

### Three routes to try

| Under Worlds → 3D Worlds | What to expect |
| --- | --- |
| **Flight Journey** | Fly through changing regions, from wide chambers to intricate folds. Adjust biome size and transition width to change the pace |
| **Walk Journey** | Follow bridges through eight realms. The route shrinks to a fraction of its original scale and grows again |
| **Walk Journey → Jump Run** | Cross a course of 80 jumps. Try a new layout when you know the original route |

**PC VR options.** Choose gloves or luminous Astral hands. With a compatible OpenXR runtime, **Controls → Hand tracking** lets you pinch to select menu items and close a hand around a surface to climb. Turn your wrist toward you to check frame rate and frame time.

## Music and sound

Pick a track, browse folders, shuffle your playlist or add your own Ogg Vorbis and MP3 files. **Music → Music generator** creates a continuous ambient soundtrack. **Audio reaction** lets the scene respond to the music.

**Environment** has its own volume control for waves, surf, rain, wind and bubbling lava. Toggle **Underwater muffling** and cross the waterline to hear the difference.

## Photos and video

**Quick screenshots on PC.** With the panel open, press **F12** to save the view with its controls to **MyPhotos**. In PC VR, the shortcut captures the left eye, including the panel and pointer. Turn on **Graphics → VR Desktop Mirror** if you also want people at the monitor to see your menu. For a clean image without the controls, use **Recording → Photo**.

**Recording** on PC offers three ways to capture a scene.

| Tool | Good for | How it works |
| --- | --- | --- |
| **Photo** | A print, wallpaper or a view to revisit in VR | Frame a perspective shot or a 360° panorama. Use supersampling or **Ray light** on supported scenes for softer shadows and indirect light |
| **Keyframe Animation** | A planned camera move or time-lapse | Set a key at 0 seconds, move to a new viewpoint at 5 seconds and record the next key. Preview the transition and edit individual keys. Keyframe exports are silent |
| **Journey Recording** | A spontaneous flight or an on-screen tutorial | Record your path, changes of scale, scene edits and world switches. Render the path afterward with your choice of quality, camera smoothing, music and ambient sound |

**To record a clean flight**, leave **Hide UI and pause** on, press **Start recording journey** and close the menu. Menu time and idle periods are skipped. Switch it off for a tutorial that shows the interface. Stop the recording, choose the export settings and keep the result open to render another version with **Export again**.

**A repeatable camera move.** In Keyframe Animation, frame an arch and press **Record camera movement**. Move the playhead forward, fly inside, change scale and press the same button again. Beyond the arch, turn back toward it and record a third camera key at a later time. Use **Record settings keyframe** when you only want to capture changes such as lighting. Preview the path before exporting. If it cuts through a wall, add a key in the middle of the opening.

### Record in sections and compare renders

**Session slots** hold separate takes until you quit the app. Capture a flight into a cavern, record a walk as a second take, then arrange the sections before export. A deliberate scene change remains a cut. Playback reconstructs motion between recorded samples, and **Camera smoothing** can reduce headset micro-movements in the exported shot.

The renderer can replay a Journey at a higher quality than you used while flying. Choose **View distance** during export when a large interior needs more distant detail. **Export again** lets you compare settings from the same recording. You can include the track present at the start of the take and control the ambient sound mix separately.

### Choosing an export

- **Flat MP4** supports landscape or portrait, 720p through 2160p, and 30 or 60 fps. Choose rendering detail separately from the LOW, NORMAL and BEST encoding presets. You can fly at a modest quality setting and render the same trip at Cinematic quality.
- **Half SBS and Full SBS** give a stereoscopic view on a virtual cinema screen. Choose side-by-side, left eye first, in your player.
- **VR180 3D** renders a forward hemisphere at 4K or 8K. You can turn your head during playback while the recorded camera carries you along the route.
- **360° photos** let you look in any direction from one fixed point. Use **View last 360°** to check the result.

Video export requires compatible encoding hardware and tools. The app can download the video tools when you first need them. Higher resolutions and stereo rendering take longer and need more graphics memory. Photos and movies go into **MyPhotos** and **MyVideos**.

## Graphics and comfort

The cost of a view depends on the formula, iteration count and how much fine detail fills the screen. A tiny fold seen up close can take more GPU time than a whole skyline.

- Start with a graphics preset. If a heavy scene slows down, adjust **View distance**, shadows and adaptive resolution. On supported GPUs, **DLSS** reconstructs a higher-resolution image and **Variable Rate Shading** can reduce work in parts of the view.
- In PC VR, check the wrist display while moving. Try a gentler adaptive setting if fine details become noisy. Use the comfort options to adjust turning and movement.
- **Graphics → UI & Themes** changes the panel design and accent color. **UI · 2D / UI · 3D** chooses flat or raised controls independently on desktop and in PC VR. With desktop 3D enabled, buttons depress under the mouse pointer.

**Reading the wrist display.** A 90 Hz headset has about 11.1 ms for each frame. At 72 Hz the budget is about 13.9 ms. If a complex interior runs slowly, hold the same view and change one option at a time. Try shadows first, then view distance. VRS can reduce shading work toward the edges of the view. Adaptive resolution changes the number of pixels rendered across the whole view.

**Still refinement** uses stationary viewing time to improve the image on supported scenes. It is useful when you stop to study a complex surface. The desktop mirror, shadow settings and adaptive graphics controls can be tuned independently for a headset session.

## Standalone Quest

The Meta Quest 3 edition runs on the headset. Fly in a real-time stereo preview, then hold a viewpoint while a more detailed 360° panorama fills in. Turn your head to inspect the scene as it renders. The headset shows worlds supported by its installed renderer.

- Open the panel with left Menu or X. Navigate with a stick and A, point and squeeze the trigger, or use supported hand gestures.
- **Gallery** takes the place of PC Recording. **Save panorama** stores a stereo view on the headset. Open **Saved views → View in 360°** to revisit it.
- Try **Light → Place lights** to position lights in a panorama. Move a luminous ring, aim a beam at a surface and watch it bounce.
- Under **Gallery → While rendering**, choose **Companions** or **Star Garden**. You can also launch **Fractal Rush** directly from Gallery.

## Community

Open **Worlds → 3D Worlds → Community** to browse as a guest. Search by title, preset or formula, then choose **Explore this view** to open the saved scene. Where available, the card shows the exact preview the creator saved. Older posts without a picture get a local preview.

**To share your own discovery**

1. Save your view in **My Worlds**. Check the picture and give it a name other people can find.
2. Open **Sign in / Join** in Community. Pick a unique password. The entry is visible on the display, so pause any screen sharing first.
3. Choose **Share** on the saved card. You can have up to 50 shared worlds at once. Withdraw a post under **Mine**.
4. Rate a favorite, open **Send message** on a creator’s post, or use **Inbox / Submit Formula** to send a mathematical idea for review.

**What becomes public?** Sharing publishes the world settings, viewpoint and preview, including any artwork visible in the image. Your original texture and skybox files stay on your device, so another person’s live view may differ. The app checks the live listing, downloads published world data from GitHub and caches it locally. A repeat visit can reuse the saved picture and scene. Withdrawing a post cannot recall copies already saved by other people. Messages and formula submissions stay out of public downloads.

**Message limits.** Each account can send 10 messages or submissions per minute and 100 in a rolling 24 hours, including at most 10 formula submissions. Each message must fit both limits of 1,000 characters and 1,024 UTF-8 bytes. Formulas can use up to 8 KiB. Each two-person conversation keeps its latest 1,000 messages in both directions combined.

## Help and feedback

Share a discovery in [Discussions](https://github.com/VinceCrusty/Fractalis/discussions) or [report a bug](https://github.com/VinceCrusty/Fractalis/issues/new). Include your platform, app version, world or seed, and the steps that reproduce the problem. Remove personal information from screenshots and logs.
