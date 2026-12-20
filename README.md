# Prodot Studio

3D animation on your phone. Model a bit, animate a lot, render it out. No PC needed.

Prodot Studio is an Android app for making 3D scenes and animating them with your fingers. The viewport takes up almost the whole screen and the panels get out of the way when you don't need them. Everything stays on your device: no account, no cloud, no tracking.

It's still in **beta**, so expect rough edges. If something breaks, tell me (see [Found a bug?](#found-a-bug)).

## Download

**Latest: 0.4.2 beta** → [Releases](../../releases/latest)

Mirror if GitHub is slow for you: [MediaFire](<https://www.mediafire.com/file/l9blavuah9efuxg/Prodot-Studio-0.4.2-arm64-debug+(4).zip/file>) (zip with the APK and its SHA-256 inside)

You need:

- Android 7.0 or newer
- a 64-bit (arm64) phone or tablet. That's pretty much every phone from the last few years
- a GPU with Vulkan for the good renderer (there's an OpenGL fallback)

### Read this before updating

- It's not on the Play Store, so Android will ask you to allow installs from unknown sources. Normal for sideloaded APKs. The builds are also **debug builds**: a bit bigger and slower than a release build would be.
- Right now each build can be signed with a different key. If Android says the app "isn't installed" or "conflicts with an existing package", you have to uninstall the old version first.
- **Uninstalling deletes your projects** (they live in the app's private storage, and there's no project backup yet). Renders and 3D exports in `Documents/Prodot Studio` stay. So render or export what you need before you update. Yeah, I know, it's annoying. It's on the fix list.

## What it can do

**Build stuff**
- Primitives (cube, sphere, cylinder, cone, torus, plane), 3D text, lights, cameras, empties
- Basic mesh editing: vertex, edge and face modes
- Import glTF/GLB, OBJ, FBX, Godot scenes and Blender `.blend` files (Blender 2.80 to 5.x, read straight from the file)
- Import a whole Blender scene as separate objects, with cameras, lights, hierarchy and animation (beta)
- Put an image or a video on any object, so screens, posters and photo cards are easy. Videos play in sync with the timeline

**Animate**
- Keyframes, a timeline, clips and a motion graph with easing presets and custom curves
- Position, rotation and scale curves stay in sync by default, so things don't move and turn at different speeds
- Per-object loops (repeat, ping-pong)
- Set when each object appears and disappears, right on the timeline
- Pose and key skeletons that come with imported models (building rigs from scratch is locked for now)

**Simulate**
- Rigid-body physics, particles and cloth

**Camera stuff**
- Look through any camera and keep editing: move it with gestures, set keys, scrub
- Live render inside the camera view
- Depth of field from real lens math (focal length from the FOV, f-stop, focus distance or focus on an object)
- Camera motion blur with a shutter angle
- Motion tracking from a video, like Blender's camera tracker (beta, turn it on in Settings → Beta features)

**Render and export**
- PNG stills, PNG sequences, GIF and H.264 MP4 with audio
- Audio tracks with fades, trim and mute
- 3D export to GLB, glTF, OBJ, STL, PLY, USDA and Godot scenes
- Two looks: a light preview for editing, and a full render mode with real lights, shadows, GI, reflections and post effects

## Not there yet

- Rig building (adding bones, skinning your own meshes) is switched off in this build
- `.blend` import skips armatures, shape keys, curves and most modifiers. Apply them in Blender first
- Videos on objects need MP4 or MOV. OGV only works as a reference
- Motion blur is camera-only. Objects moving past a still camera don't smear
- No project backup or export yet (see the uninstall warning above)

## Phones it's been tested on

- Google Pixel 9 (Mali): the main test phone
- Honor X9b (Adreno 710): Forward+ used to crash on boot here. 0.4.2 should handle it, but if it acts up, use the Mobile renderer (Settings → Graphics)

Got something else? Let me know how it runs.

## Found a bug?

1. Open **Settings → Diagnostics** and tap export. It makes a report zip in `Documents/Prodot Studio/diagnostics` with logs and crash info. If the app just crashed, it'll offer to do this on the next launch.
2. [Open an issue](../../issues/new/choose), say what you did and what happened, and attach the zip.

The report has no personal stuff in it: device model, GPU, Android version, app logs and crash traces. Have a look before you send it if you want.

## Source code

Closed for now. This repo is just for releases, docs and bug reports. That might change later.

## Credits and licenses

Made by [dangvietanh0](https://github.com/dangvietanh0).

Built on [Godot Engine](https://godotengine.org) 4.7.2 (MIT), with some patches to the engine for Android GPUs. Fonts: IBM Plex Sans and Mono (SIL OFL 1.1). Icons: [Lucide](https://lucide.dev) (ISC). Full notices are in [THIRD_PARTY.md](THIRD_PARTY.md).

The app itself is © 2026 dangvietanh0, all rights reserved. See [LICENSE](LICENSE). You're free to use the APK; please don't re-upload or repackage it.
