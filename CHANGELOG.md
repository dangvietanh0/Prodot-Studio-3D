# What's new

## 0.5.2 beta

This one took a while, and there's a lot in it.

**New**
- **Prodot VisualX 1.0 (beta)**: a path tracer that runs on your phone's GPU. Light bounces around the way it does in real life, so glass, metal and soft shadows look legit. Works for stills, sequences, GIF and MP4. Turn it on in Settings → Beta
- It comes with a denoiser, fog with light shafts, glow, and a progress panel so you know how long you've got. If your GPU can do hardware ray tracing, it uses that
- Glass, water, diamond, soap bubble, car paint, velvet and more as one-tap looks in the material editor (Material → Maps)
- New look for the whole app. Fewer lines, fewer notes, less stuff in your face. Pick a panel color, an accent, and a picture for the project list in Settings → Appearance
- Bones show up in the scene tree. Tap an arm or a leg and move it, rotate it, key it, same as anything else. Key pose saves the whole body in one go
- Copy a group of keys and paste it on other objects. Each one does the move from where it's standing
- Constant easing: holds the value till the next key
- Force fields: gust, tornado, gravity, buoyancy, drag, shockwave. They show you which way they blow
- Pushes: throw, spin, hover, orbit or shake one physics object without a force field
- Export a project as one `.prodot` file and open it on another phone
- USD import (`.usda`, `.usdc`, `.usdz`)
- Plugins (beta): scripts that add tools, objects and file formats. They get checked first, and the sketchy ones get blocked
- MSAA as another option for smooth edges. FXAA is still the default
- Highlight: color the whole selected object instead of just the corners
- Renders have a small Prodot watermark. You can turn it off in Settings → Render

**Better**
- Tapping picks what's actually under your finger, even a single part of a model. Tap again to go one level up
- You can move and key any part inside a model, not just the whole thing
- Everything with physics bumps into what you see. Imported models and characters get a proper collision shape, and you can tweak it
- Things that show up later start later. So that explosion goes off when it appears, not before
- Loops stay together, so walk cycles don't drift apart anymore
- Depth of field in the viewport matches the final render
- You can render from any camera in the scene, including the ones inside imported models
- Big projects open, save and undo way faster, and long scene trees don't lag
- Blender import and most 3D exports are a lot quicker
- Runs on Godot 4.8 now

**Fixed**
- Deleting a key could leave the object still moving to where that key was
- Some files picked with the system picker failed with "could not be read"
- Big USD files could eat all the memory and crash the app
- Walls in imported models were see-through from one side
- Leaves and grass came in as solid cards
- Materials didn't show up on edited meshes and cloth
- Cloth rendered black in Forward+
- The key light left a weird dark triangle on the floor
- Bright skies and HDRIs made everything look gray and washed out
- Exporting again no longer overwrites your last render

**Heads up**
- Installs right over 0.4.2 and keeps your projects
- If Android refuses to update, don't uninstall yet, that wipes your projects. Open an issue first
- VisualX is still beta. Heavy scenes take a while and your phone will get warm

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
