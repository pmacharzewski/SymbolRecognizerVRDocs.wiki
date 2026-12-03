# SymbolRecognizerVR

SymbolRecognizerVR learns symbols you draw and recognizes them in your game: mouse, touch, a surface in the world, or in the air with VR controllers.

You record examples of each symbol, train a small neural network on them in the editor, and save it. At runtime you pass a new drawing to the saved network and get the best match.

Recording and training happen in the editor only. A packaged game recognizes drawings with the networks you shipped; players can't train new symbols.

## Concepts

| Term | Meaning |
| --- | --- |
| Profile | One set of symbols: its recorded samples and every network trained from them. Holds 2D and 3D data side by side. |
| Symbol | One shape the recognizer can return, such as `Circle`. |
| Sample | One recorded drawing of a symbol. Training data only. |
| Variant | One saved network of a profile, for example one per model or preset. Shown under **Neural Variant** and **Saved Variants**. |
| Editor asset | Holds a profile's samples. Never cooked. |
| Runtime asset | One per variant, named `<Profile><Variant>_2D` or `_3D`. This is what your game loads. |
| Unfamiliar symbol | Samples of drawings that must be rejected. They train a "none of the above" output. |
| Control symbols | Reserved `Empty` and `Full` outputs for blank and scribbled-over input. Never accepted as a match. |
| Root frame | The reference a 3D drawing is measured in, such as the player's view when drawing starts. |
| Source index | Identifies one hand (or pointer) when several feed the same symbol. |
| Recognizer index | Identifies an independent recognizer, for example one per hand. |

## Pages

- [Getting Started](Getting-Started): open the tools and build your first recognizer.
- [Recording in VR](Recording-in-VR): headset modes, calibration, controller input.
- [Training and Accuracy](Training-and-Accuracy): models, presets, rejecting unwanted drawings, reading results.
- [Blueprint API](Blueprint-API): recording and querying from your own pawn or widget.
- [3D Recording Frames](3D-Recording-Frames): root frames and follow modes.
- [Canvases and Examples](Canvases-and-Examples): built-in drawing canvases, panels, example maps.
- [Profiles and Packaging](Profiles-and-Packaging): duplicating, moving, exporting, cooking.
- [Troubleshooting](Troubleshooting): common problems and where to get help.

## Community

- [Discord](https://discord.gg/UJHvzkwtu): ask questions and talk with other users.
- [YouTube](https://www.youtube.com/@pmacharzewski): videos and tutorials.
