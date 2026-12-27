# Prodot Studio

![A glass "Prodot Studio" sign in front of a chrome ball, rendered on a phone](images/visualx-render.jpg)

*Made and rendered on a phone, with the new VisualX renderer.*

Prodot Studio is an Android app for making 3D scenes and animating them with your fingers. The viewport takes up almost the whole screen and the panels get out of the way when you don't need them. Everything stays on your device: no account, no cloud, no tracking.

It's still in **beta**, so expect rough edges. If something breaks, tell me (see [Found a bug?](#found-a-bug)).

## Download

**Latest: 0.5.2 beta** → [Releases](../../releases)

Don't see the 0.5.2 APK in there yet? It's still baking. Check back in a bit, or grab 0.4.2 for now ([MediaFire mirror](<https://www.mediafire.com/file/uxubf1j07una33d/Prodot-Studio-0.4.2-arm64-debug.apk/file>)).

Need:

- Android 7.0 or newer
- a 64-bit (arm64) phone or tablet. That's pretty much every phone from the last few years
- a GPU with Vulkan for the good renderer (there's an OpenGL fallback)

### Read this before updating

- Coming from 0.4.2? Just install 0.5.2 right on top. Your projects stay put.
- If Android won't let you update, **don't uninstall yet**. Uninstalling wipes your projects. [Hit me up](../../issues/new/choose) first and we'll sort it out.
- It's not on the Play Store, so Android will ask you to allow installs from unknown sources. Normal for sideloaded APKs. These are also still **debug builds**, so the file's a bit bigger than it needs to be.

## What's new in 0.5.2

It's a big one. The good stuff:

- **VisualX**, a path tracer that runs on your phone's GPU. Real reflections, real glass, real soft light. It's in beta, so flip it on in Settings → Beta
- **A whole new look.** Way less clutter, and you can pick your own colors and background
- **Bones you can just grab.** Tap an arm, move it, key it. No separate rig screen
- **Physics that actually makes sense**, plus wind, tornadoes, shockwaves and pushes
- **Projects as one file**, so you can back them up or send them to a buddy
- **USD import**, and big scenes don't choke like they used to

Everything else is in the [changelog](CHANGELOG.md).

## What it can do

**Build**
- Primitives (cube, sphere, cylinder, cone, torus, plane), 3D text, lights, cameras, empties
- Basic mesh editing: vertex, edge and face modes
- Import glTF/GLB, OBJ, FBX, USD (`.usda`, `.usdc`, `.usdz`), Godot scenes and Blender `.blend` files (Blender 2.80 to 5.x, read straight from the file)
- Import a whole Blender scene as separate objects, with cameras, lights, hierarchy and animation (beta)
- Put an image or a video on any object, so screens, posters and photo cards are easy. Videos play in sync with the timeline

**Materials**

![Material editor with a node graph](images/material.png)

- Node graph with patterns, ramps and maps
- Ready-made looks to start from: clear, frosted and tinted glass, diamond, water, soap bubble, car paint, brushed metal, velvet and a few more

**Animate**

![Timeline with the scene above it](images/timeline.png)

- Keyframes, a timeline, clips and a motion graph with easing presets and custom curves
- Copy a bunch of keys and paste them on another object. It does the same moves from wherever it's standing
- Loops (repeat, ping-pong) that stay in step, so a walk cycle doesn't fall apart after a few rounds
- Pose and key the bones of imported characters right in the scene
- Set when each object appears and disappears, right on the timeline

![Motion graph with easing presets](images/graph.png)

**Simulate**
- Rigid-body physics, particles and cloth
- Wind, gusts, tornadoes, gravity, buoyancy, shockwaves, and pushes you stick on a single object

**Camera**

![Looking through the camera with live render on](images/camera-view.jpg)

- Look through any camera and keep editing: move it with gestures, set keys, scrub
- Live render inside the camera view (that's the shot above. The picture at the top is the same scene, done with VisualX)
- Depth of field from real lens math (focal length from the FOV, f-stop, focus distance or focus on an object)
- Camera motion blur with a shutter angle
- Motion tracking from a video, like Blender's camera tracker (beta, turn it on in Settings → Beta)

**Render and export**
- Two ways to render: Forward+ when you want it quick, VisualX (beta) when you want it pretty
- PNG stills, PNG sequences, GIF and H.264 MP4 with audio
- Audio tracks with fades, trim and mute
- 3D export to GLB, glTF, OBJ, STL, PLY, USDA and Godot scenes
- Renders get a small Prodot watermark. Not your thing? Turn it off in Settings → Render

**Make it yours**

![Project list](images/home.png)

- Panel color, accent color, and your own picture behind the project list
- Plugins (beta): small scripts that add tools, objects and file formats. Off by default, and they get checked before they run

## Not there yet

- Rig building (adding bones, skinning your own meshes) is switched off in this build
- `.blend` import skips armatures, shape keys, curves and most modifiers. Apply them in Blender first
- Videos on objects need MP4 or MOV. OGV only works as a reference
- Motion blur is camera-only. Objects moving past a still camera don't smear
- VisualX takes its sweet time on heavy scenes, and your phone will get warm. That's just how path tracing goes
- USD import: characters come in at their bind pose, and dome lights and curves get skipped

## Phones it's been tested on

- Google Pixel 9 (Mali): the main test phone
- Honor X9b (Adreno 710): Forward+ used to crash on boot here. That should be fixed since 0.4.2, but if it acts up, use the Mobile renderer (Settings → Graphics)

Got something else? Let me know how it runs.

## Found a bug?

1. Open **Settings → Diagnostics** and tap export. It makes a report zip in `Documents/Prodot Studio/diagnostics` with logs and crash info. If the app just crashed, it'll offer to do this on the next launch.
2. [Open an issue](../../issues/new/choose), say what you did and what happened, and attach the zip.

The report has no personal stuff in it: device model, GPU, Android version, app logs and crash traces. Have a look before you send it if you want.

## Source code

Closed for now. This repo is just for releases, docs and bug reports. That might change later.

## Credits and licenses

Made by [dangvietanh0](https://github.com/dangvietanh0).

Built on [Godot Engine](https://godotengine.org) 4.8 (MIT), with some patches to the engine, mostly for Android GPUs. Fonts: Roboto and Roboto Mono (SIL OFL 1.1). Icons: [Lucide](https://lucide.dev) (ISC). Full notices are in [THIRD_PARTY.md](THIRD_PARTY.md).

The app itself is © 2026 dangvietanh0, all rights reserved. See [LICENSE](LICENSE). You're free to use the APK; please don't re-upload or repackage it.
