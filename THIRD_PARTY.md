# Third-party notices

Prodot Studio is closed source (see [LICENSE](LICENSE)), but it's built on open-source stuff. Those parts keep their own licenses. The same notices ship inside the APK.

## Godot Engine 4.8

- https://godotengine.org
- License: MIT. Copyright (c) 2014-present Godot Engine contributors; (c) 2007-2014 Juan Linietsky, Ariel Manzur.
- The renderer, scene system, animation runtime, importers and the Android layer. The app uses an engine build with extra patches, mostly for Android GPUs.
- Full texts: [licenses/godot-LICENSE.txt](licenses/godot-LICENSE.txt). Every library compiled into the engine is listed with its license in [licenses/godot-COPYRIGHT.txt](licenses/godot-COPYRIGHT.txt).

## Roboto and Roboto Mono

- https://github.com/googlefonts/roboto-classic and https://github.com/googlefonts/robotomono
- License: SIL Open Font License 1.1. Copyright 2011 The Roboto Project Authors; 2015 The Roboto Mono Project Authors.
- Roboto is the interface font, Roboto Mono is for logs and code.
- Full texts: [licenses/OFL-Roboto.txt](licenses/OFL-Roboto.txt), [licenses/OFL-RobotoMono.txt](licenses/OFL-RobotoMono.txt)

Version 0.4.2 used IBM Plex Sans and IBM Plex Mono instead (SIL OFL 1.1, Copyright (c) 2017 IBM Corp., Reserved Font Name "Plex"): [licenses/OFL-IBMPlex.txt](licenses/OFL-IBMPlex.txt)

## Lucide icons

- https://lucide.dev
- License: ISC (some icons come from Feather, MIT). Copyright (c) Lucide Icons and Contributors.
- The interface icons. The SVGs are bundled unmodified and tinted at runtime.
- Full text: [licenses/lucide-LICENSE.txt](licenses/lucide-LICENSE.txt)

## Android libraries

The Android build pulls in AndroidX and Kotlin libraries through Godot's Gradle template, mostly under the Apache License 2.0. They're compiled into the APK.

## Trademarks

Godot is a trademark of the Godot Engine contributors. Android is a trademark of Google LLC. Blender is a trademark of the Blender Foundation. Prodot Studio isn't affiliated with or endorsed by any of them.
