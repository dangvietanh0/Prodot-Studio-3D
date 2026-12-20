# What's new

## 0.4.2 beta

Big update. The short version:

**New**
- Camera motion blur, with a shutter angle (180° = film look). You see it in the camera view and in every render
- Put an image or a video on any object. Videos play in sync with the timeline; there's an Unlit mode for screens and a Match shape button
- Visible time: set when an object appears and disappears, in the inspector or by dragging the brackets on the timeline ruler
- Live render inside the camera view: depth of field and motion blur while you keep animating
- Depth of field from real lens math, with focus on a distance or on an object
- Motion tracking from a video (beta): markers, tracking, camera solve, and a scene set up from the solve
- Read Blender `.blend` files directly (Blender 2.80 to 5.x), and import a Blender scene as separate objects (beta)
- More 3D export formats: OBJ, STL, PLY and USDA next to GLB, glTF and Godot scenes
- Type a folder path or browse shared storage when importing (needs All files access on Android 11+)

**Better**
- Motion graph: position, rotation and scale curves now stay in sync (Link P·R·S, on by default)
- Graph editor got a cleanup: curve previews on the presets, jump to the next or previous segment, a label for the active curve, and bigger handles
- In the camera view you keep the whole interface, and gestures move the camera
- Zooming is now a dolly, so no more getting stuck close to an object
- Renders use the camera you picked
- Faster model import with a progress bar; heavy models get a lighter viewport preview
- Faster MP4 renders and faster tracking
- Drag objects in and out of groups in the scene tree (long press)
- Bones in imported models are detected more reliably

**Fixed**
- Blender scene import froze the app after hitting 100%
- Lag spikes when setting keys while moving, turning and scaling a camera in the camera view
- Undo froze on projects with big models
- FBX textures weren't found when the file came from the system picker
- Crash at launch with Forward+ on some Adreno phones (Honor X9b). If it still happens, switch to Mobile in Settings → Graphics
- Camera and light helpers changed size when you zoomed

**Heads up**
- Building rigs from scratch is switched off for now. Skeletons that come with imported models still work
- Updating may need an uninstall first, and that deletes your projects. Export what you need before updating
