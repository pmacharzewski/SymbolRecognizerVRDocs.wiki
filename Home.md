# SymbolRecognizerVR user guide

SymbolRecognizerVR learns the symbols you draw and recognizes them in your game. Players can draw with a mouse, on a touch screen, on a surface in the world, or in the air with VR controllers.

The workflow is short. You record a few examples of each symbol, train a small neural network on them, and save the trained network. At runtime you pass a new drawing to that network and get back the best match. A **profile** groups everything for one set of symbols: the recorded samples and every network trained from them. One profile can hold 2D and 3D data side by side, each with its own samples and networks.

One profile can keep several saved networks, for example one per model or training preset. The editor calls each of them a **variant** and shows it under **Neural Variant**. In this guide, "saved network" and "variant" mean the same thing.

- [Install and open the tools](#install-and-open-the-tools)
- [Make your first recognizer](#make-your-first-recognizer)
- [Record in VR](#record-in-vr)
- [Improve recognition](#improve-recognition)
- [Use the recognizer in Blueprints](#use-the-recognizer-in-blueprints)
- [Choose a 3D recording frame](#choose-a-3d-recording-frame)
- [Use the built-in canvases and panels](#use-the-built-in-canvases-and-panels)
- [Explore the example maps](#explore-the-example-maps)
- [Manage profiles and package your game](#manage-profiles-and-package-your-game)
- [Troubleshooting](#troubleshooting)
- [Get help](#get-help)

## Install and open the tools

1. Install the plugin for your Unreal Engine version. For a project-local copy, put the `SymbolRecognizerVR` folder inside your project's `Plugins` folder.
2. Open the project. In **Edit > Plugins**, search for **SymbolRecognizerVR**, enable it, and restart if Unreal asks.
3. In the Content Browser settings, turn on **Show Plugin Content**. The examples are under **SymbolRecognizerVR Content > Examples**.
4. Open the editor mode dropdown and choose **SymbolRecognizer VR**.

For VR, set up the XR plugin and runtime for your headset first, and make sure the headset and controllers work in your project. It saves a confusing hour later.

![Choosing the mode, and the plugin's Examples folder in the Content Browser](Docs/Images/01-open-tools.png)
*The editor mode dropdown, and the Examples folder under SymbolRecognizerVR Content.*

The mode has four tools: **Profile**, **Record**, **Train NN**, and **Test**. You will use them in that order. The **SrVR Details** tab next to them lists the keyboard and controller shortcuts for the active tool.

If you would rather be walked through it, open the **SrVR Guide** tab and pick *Your first recognizer*. It highlights each control as you go, and restarting or exiting a guide never touches your data.

## Make your first recognizer

Start with two shapes that look nothing alike, such as a circle and a triangle. Similar shapes are a good later test, but not a good first one. This walkthrough uses the mouse; for controller drawing, read [Record in VR](#record-in-vr) and come back for training.

### 1. Create a profile

Open **Profile**, click **New**, and enter a name such as `MySymbols`. Keep the suggested content folders and click **Save New Profile**.

The profile you select here stays selected in Record, Train NN, and Test. Each tool also has its own profile dropdown, so glance at it before recording or training.

The profile shows two asset indicators. The **editor asset** holds your recorded samples. The **runtime asset** holds the saved networks your game loads. A new profile has none yet.

![New profile form and the created profile](Docs/Images/02-new-profile.png)
*Left: the New form. Right: the saved profile. The editor asset exists already; the runtime asset appears once you save a trained network.*

### 2. Record samples

1. Open **Record** and select **2D Space**.
2. Type `Circle` in **Symbol Name...**, click **Add**, and select the new row.
3. Hold the left mouse button and draw in the viewport. You can draw more than one stroke.
4. Click **Accept** or press **Space**. The drawing is stored as one sample and its thumbnail appears under the symbol.
5. The drawing stays on the canvas. Click **Clear** or press **R** before you draw the next one.
6. Draw more circles, then add `Triangle` and do the same.

Record 10–20 samples per symbol to start. Draw them the way players will: some big, some small, some squashed, a few sloppy ones. The network learns the variation you show it, so twenty identical circles teach it less than ten different ones. The panel warns about symbols with fewer than five samples, but five is the bare minimum.

Accepted samples are saved to the profile's editor asset straight away. If you see a save error, the file is probably read-only or not checked out in source control.

![Record tool with a selected symbol and a fresh drawing](Docs/Images/03-record-sample.png)
*The selected symbol, its newest sample, and the Accept button for the drawing in the viewport.*

[Recording tips](#recording-tips) covers clearing, replacing bad samples, and recording inside a running game.

### 3. Train and save

1. Open **Train NN** and choose **2D Model**.
2. In **Neural Variant**, type `FirstTry` in **Variant name...** and press **Enter**.
3. Leave **Recognition Model** on **Grid** and pick the **Balanced** preset.
4. Click **Launch Training** in the viewport. If the button is disabled, the message at the top of the panel says why.
5. When training stops, read the **Result** section, then click **Save**.

Nothing is used until you click **Save**. That writes the network to the runtime asset, which Test and your game load. Until then, an older network saved under the same name stays in place.

![Train NN setup with a new network name](Docs/Images/04a-train-setup.png)
*Setup before the first run.*

![Train NN after training stopped](Docs/Images/04b-train-result.png)
*After the run: the Result section, the per-symbol scores, and Save / Discard.*

### 4. Test new drawings

1. Open **Test** in 2D and select `MySymbols` / `FirstTry`.
2. Draw a new circle or triangle, then click **Test Accuracy** or press **Space**.
3. Read the verdict and the scores. Click **Clear** before the next attempt.
4. Now draw something that should not match, such as a scribble, and check that it is rejected. Then test both real symbols again.

For one-stroke symbols, turn on **Test On Stroke End**: the result appears as soon as you release, and the next stroke clears it. Leave it off for symbols made of several strokes.

**MATCH** means a symbol reached the **Match Threshold** and passed the rejection checks. **NO MATCH** means nothing did. The gap between the top two scores is worth watching: when it is small, the model is confusing those two symbols.

Step 4 matters more than it looks. A model trained on circles and triangles only knows circles and triangles, so it may call a scribble a "circle" with a high score. [Teach it what to reject](#teach-it-what-to-reject) shows how to fix that.

![Test results for a circle and for a scribble](Docs/Images/05-test-match-nomatch.png)
*Same saved network, two drawings. The circle is a MATCH; the scribble is rejected as unfamiliar.*

## Record in VR

The workflow is the same: Profile → Record → Train NN → Test, with **3D Space** for recording and **3D Model** for training. 2D and 3D are separate. A 2D network cannot recognize a 3D recording, and the reverse is also true.

In Record, add and select a symbol, then choose a **Headset mode**:

- **Viewport View**: look at the monitor and draw with a controller. The headset can stay on the desk as long as the controllers are tracked. Click **Calibrate** (or press **C**), hold the trigger, and sweep your hand from left to right to tell the tool which way is "right".
- **Headset View**: put the headset on and use the panels in VR. **Recenter** (or **U**) brings the drawing area back in front of you.
- **None**: VR drawing in the editor is off. Use this if you prefer to click **Load Recording Level** and record in **VR Preview** instead.

Wait until the viewport status says the devices are ready. Then the trigger draws, the accept button stores the sample, and the grip clears the drawing. Push the thumbstick up or down to switch symbols without taking the headset off. **SrVR Details** shows the actual button names for your controller.

![Headset modes and the Headset View panels](Docs/Images/06-vr-recording.png)
*Top: each Headset mode with its Calibrate or Recenter button. Bottom: Headset View during a recording, with the selected symbol and its first sample, the live drawing, the Front/Side/Top preview and the controller shortcuts.*

Record gestures facing the way players will draw them. To a 3D recognizer, a star drawn in front of you and the same star drawn flat on a table are different inputs. Your game also has to measure drawings the same way the editor did; see [Choose a 3D recording frame](#choose-a-3d-recording-frame).

When you have enough samples, open Train NN in 3D. New 3D settings start with **PointNet**; keep it and use **Balanced**. Save, then test in 3D with the same setup. In Test, the controller's accept button runs recognition instead of storing a sample.

## Improve recognition

### Recording tips

- **Clear** throws away the current drawing. In 3D, Accept also clears it unless you turn off **Clear On Accept**. In 2D, the drawing stays until you clear it.
- To fix a bad sample, right-click its thumbnail to replace or delete it. This changes the training data only. Networks you already saved keep working as they were until you train and save again.
- **Load Recording Level** opens a small game level with a simplified Record tool, for recording inside a running game or in VR Preview.
- **Recording Quality** sets the grid size used for thumbnails and Grid training. PointNet ignores it. The default is fine to start with.

### Choose a model and compare networks

There are two models. Both work in 2D and 3D, and each saved network remembers which one it uses.

- **Grid** turns the drawing into a pixel grid (2D) or a voxel volume (3D). **Grid Resolution** sets its detail; higher values get expensive quickly in 3D. Grid is the default for new 2D settings.
- **PointNet** works from points sampled along the strokes. **Sampled Points** sets how many. PointNet is the default for new 3D settings.

Start with the default for your dimension and the **Balanced** preset. If one symbol keeps failing, train the other model under a different name, such as `GridBalanced` and `PointBalanced`, and test the same good and bad drawings against both. Ship whichever handles your players' drawings better.

Other presets are worth a look once the basics work. PointNet's **Compact** makes a smaller model; **Higher Capacity - Competing Scores** makes a larger one whose scores add up to 1 (SoftMax). Grid has **Quick Training**, **Competing Scores**, and its own higher-capacity presets. Each preset has a description in the panel. PointNet presets do not change **Sampled Points**.

PointNet has two requirements:

- Every sample needs real stroke data. Samples imported from images are bitmaps only; replace them with fresh drawings or use Grid.
- It needs at least two things to tell apart: two ordinary symbols, or one symbol plus **Add Unfamiliar Symbol**.

### Teach it what to reject

The **Add Unfamiliar Symbol** option in Train's **Training Data** section (on by default) adds a "none of the above" output and trains it on unwanted drawings. You can give it the exact drawings that fool your model:

1. In Record, add a symbol called something like `NotCircle`.
2. In its row menu, enable **Unfamiliar Symbol**. The row frame turns violet.
3. Record the scribbles and near-misses that currently come out as `Circle`.
4. In Train, check that **Add Unfamiliar Symbol** is on (it is by default), train from scratch, and save.
5. In Test, keep **Reject Unfamiliar Drawings** on. Retest the bad drawings, and your good circles too.

`NotCircle` is not a symbol your game will ever receive. It only feeds the rejection output, and only while Add Unfamiliar Symbol is on. The **Reject Unfamiliar Drawings** toggle appears in Test only for networks trained with that output.

![Marking a group as Unfamiliar Symbol](Docs/Images/07-unfamiliar.png)
*The row menu, the violet NotCircle group after marking it, and the Train option that uses it.*

**Add Control Symbols** adds two reserved outputs, `Empty` and `Full`, for blank and fully scribbled-over input. They are never accepted as a match, so don't use those names for your own symbols. Grid trains both from generated examples. PointNet can only learn `Empty`, because a filled area has no strokes to sample.

Changing any of these options means training from scratch. The same applies when you raise **Match Threshold**: fewer false matches, but more good drawings rejected. Whatever you change, retest both kinds of drawing.

### Read training results

**Automatic** training runs until it reaches its **Precision** and **Difference** goals. **Custom** training runs a fixed number of cycles. Neither affects **Match Threshold**, which is applied when recognizing.

By default, training scores the model on the same samples it learned from, and those results always look better than real play. The honest check is a drawing the model has never seen: draw new ones in Test, or turn on **Holdout Validation** in the advanced training-data settings to set part of the samples aside. With only a few samples per symbol, there isn't much to set aside.

**Passed with a lower bar** means adaptive thresholds relaxed the goal for those symbols. Test them at the threshold your game will use. If the Result section lists a symbol as **Still failing**, look at its samples before training longer. One mislabeled or very different drawing is a common cause.

**Training insight** shows detailed measurements. **Record cycle history** starts collecting from the moment you turn it on and is not saved with the network.

### Pause, continue, and replace

These buttons are in the bar at the bottom of the viewport in Train NN. Which ones you see depends on whether training is running.

![Train NN buttons while training and when paused](Docs/Images/12-train-controls.png)
*Top: a run in progress. Bottom: a run that you paused or that stopped on its own, waiting for you to save, continue or discard it.*

| Control | What it does |
| --- | --- |
| Pause | Stops training. The result so far can be saved or continued. |
| Continue | Trains the paused result further. |
| Save | Writes the result under the selected name, replacing any older network saved there. |
| Discard / Abort | Drops the unsaved result or stops a running job. The last saved model stays. |

A paused result lives only in the editor session. Save before closing the editor or leaving Train NN if you want to keep it. Changing the model type, the symbol list, or the input size needs a fresh run; Continue won't carry over.

## Use the recognizer in Blueprints

You can feed the recognizer from anything: your own pawn, a widget, mouse, touch, or motion controllers. The plugin's canvas actors are optional.

Names below use the API spelling so you can search for them. Blueprint node titles show them with spaces.

### Set up the references

1. Add a variable of type `SrVRRuntimeProfileData` (object reference) and set it to your saved network in the Blueprint defaults. Compile first if the default value field is not there yet.
2. Wherever you need the recognizer, call `GetSrVRRecognizer` with **Recognizer Idx = 0**. Every call with the same index returns the same recognizer, so you don't need to store it in a variable. Use that index for Start, Record, Stop, query, and Reset.

That is all you need for a fixed model. If players should choose a profile, `GetRuntimeProfiles` returns the saved network names and soft references, filtered by 2D or 3D. Load the chosen one and keep the loaded object. What you select in the editor tools does not configure your game.

### Record a 2D symbol

Pick one coordinate space and use it for every point, for example widget-local pixels. The brush size is in the same units, so a size meant for pixels is far too big if you feed it 0–1 UV coordinates.

```text
Begin a new symbol:
    ResetRecording

Draw input pressed:
    StartRecording2D

Each frame while that input is held:
    RecordData2D(position)

Draw input released or canceled:
    StopRecording

Player submits the complete symbol:
    GetRecognitionResult(saved network, match threshold, reject unfamiliar)
    Check Query Succeeded
    Check Accepted
    If both are true: use Candidate Symbol
    ResetRecording
```

For one-stroke symbols, release can submit too. For multi-stroke symbols, release only ends a stroke, and a separate action submits the drawing. Don't reset between strokes. With Enhanced Input, handle **Canceled** as well as **Completed**, or a lost input can leave a stroke open.

The recognizer only collects points; it doesn't draw anything. Send the same positions to your line renderer so what players see matches what gets recognized.

![Minimal 2D recording and recognition graph](Docs/Images/08-blueprint-2d.png)
*A pawn with `Profile` set to a saved network. The input actions are the example ones; any action with Started, Triggered and Completed works. Reset runs only after the symbol is submitted.*

### Read the result

| Result field | Use |
| --- | --- |
| Query Succeeded | The model ran and returned scores. False means a setup problem, such as no loaded network, not a bad drawing. |
| Accepted | The drawing passed every match check. Gate gameplay on this. |
| Candidate Symbol / Candidate Score | The top symbol and its score. Filled in even when Accepted is false, which is handy for "almost" feedback. |
| Rejected As Unfamiliar | The unfamiliar output beat the candidate. |
| Unfamiliar Score | That output's score; zero when the network has none. |

`GetRecognitionResult` defaults to a threshold of `0.8`. Use the value you settled on in Test. With unfamiliar rejection on, the candidate has to beat the unfamiliar output outright; a tie is rejected. The same goes for `Empty` and `Full`.

Scores range from 0 to 1. Treat them as a ranking, not a probability: `0.9` does not mean a 90% chance the drawing is right. Pick your threshold by testing drawings the model wasn't trained on.

`GetAccuracyList`, `GetAccuracyForSymbol`, and `GetMostAccurateSymbol` give you raw scores for custom displays or your own rules. They skip the acceptance checks, so use `GetRecognitionResult` when the answer triggers gameplay.

### Record a 3D symbol

Use `StartRecording3D` and `RecordData3D` instead of the 2D calls, and pass the **world location** of the drawing tip each frame. Stop, query, and Reset work the same.

Expand the advanced pins on `StartRecording3D` to set the root frame, follow mode, player controller, and source index. The defaults are **ViewPose**, **Fixed**, and brush size `7`. In local multiplayer, pass the player controller of the player who is drawing.

To spawn an effect where the symbol was drawn, call `GetRecordedBoundsCenter3D` before Reset. It returns the center in world space. `GetRecordedBoundsCenter2D` does the same in your 2D coordinates.

![3D recording from a motion controller, with an effect spawned at the symbol](Docs/Images/09-blueprint-3d.png)
*The motion controller's world location feeds RecordData3D. The accepted branch reads the symbol's center before the Sequence's second pin resets the recording.*

### Two hands and several strokes

There are two ways to use both hands:

- **One symbol drawn with both hands**: give each hand its own **source index** (0, 1, ...) and pass it to every Start, RecordData, and Stop call for that hand. Both hands feed one recognizer and produce one result.
- **A separate symbol per hand**: give each hand its own **recognizer index**. Each recognizer records, resets, and answers on its own. The SpellCast example works this way.

`StopRecording` stops all sources by default (source `-1`). When one hand lets go while the other is still drawing, pass that hand's source index.

| Event | Fires when |
| --- | --- |
| OnRecordingStarted | A source starts a stroke. Includes the dimension and source index. |
| OnRecordingStopped | A source stops a stroke. Others may still be drawing. |
| OnAllSourcesStopped | The last drawing source stops. |
| OnRecordingReset | The recording is cleared. |

`OnAllSourcesStopped` is a good place to query when both hands draw at the same time. Don't use it for symbols drawn one stroke after another, because it also fires in the pause between strokes.

`ResetRecording` clears the points but doesn't close a stroke that is still held. If you feed another point, it starts a new line right away. To cancel completely, stop the sources and stop feeding points, then reset.

#### Multiplayer

Recognition runs locally and nothing is replicated. Recognize on the client that owns the drawing, then send the result through your own networking and validation.

#### Smoothing shaky input

`SrVRStabilizeStrokePosition` and `SrVRStabilizeDrawingRay` smooth controller jitter before you record. Each call takes the previous output, so keep one "previous" variable per hand. At the start of a stroke, set the previous position to the current tip position. For the ray version, a zero previous direction starts fresh. Use the smoothed value for both recognition and your visuals. The **Smoothing** input sets the strength: higher values give a steadier result but more lag, and 0 turns smoothing off. Start at 10 for a hand-held position. A ray needs more, about 50, because it reacts to fast turns.

## Choose a 3D recording frame

A 3D drawing is measured relative to a **root frame**. The default, **ViewPose**, takes the player's view at the moment the symbol starts. Every stroke of that symbol uses the same frame until the recording is reset. In practice, this means players can face any direction and still draw "in front of themselves".

Other options:

- **ViewPoseSnap5 / 10 / 15 / 30**: like ViewPose, but the look direction is rounded to steps of that many degrees. Steadier with a slightly restless head; Snap10 suits seated VR.
- **BodyPose**: uses the pawn's body and ignores where the player looks.
- **ViewYawBodyUp**: forward from where the player looks, up from the body. Looking up or down doesn't tilt it.
- **Left/RightHandAimBodyUp**, **Left/RightHandYawBodyUp**, **Left/RightHandYawViewUp**: forward follows where a hand points, with "up" from the body or the view.
- **None**: plain world space. A symbol matches only when drawn in the same world orientation.
- **Custom**: you supply the frame with `SetRootTransform` before `StartRecording3D`.

Whatever you choose, record training samples with the same convention your game uses.

The **follow mode** decides what happens if the player moves while drawing:

| Follow mode | Motion compensated for |
| --- | --- |
| Fixed | None. The frame stays where the symbol started. |
| FollowLocation | Pawn movement. |
| FollowLocationAndYaw | Pawn movement and turning, such as walking and snap turns. |
| FollowLocationAndRotation | Pawn movement and full rotation, such as a vehicle that turns and tilts. |

The FollowMode example lets you try them while moving. To see the frame in your own project, enter `SrVRDebug.Display 1` in the console. `SrVRDebug.Display.Mount` and `SrVRDebug.Display.Size` adjust where it appears and how big it is; `SrVRDebug.Display 0` hides it.

## Use the built-in canvases and panels

If you want a working drawing interface quickly, start from the **Helpers** example. `ShowCanvas2D` and `ShowCanvas3D` create the plugin's drawing canvases. The recognizer also has `ShowInputPreviewPanel` (what was recorded), `ShowAccuracyPanel` (recognition results), `ShowProfilePanel` (pick a saved network), and `ShowInfoPanel`.

The profile panel only selects a network. If that choice should drive gameplay, read the selected profile and pass it to your own query.

`EnableInputDriver` attaches a canvas's built-in mouse, touch, or controller input. If you feed input yourself, use the canvas's `BeginStroke`, `Draw`, `EndStroke`, and `ClearStrokes` instead, and call `DisableInputDriver` if the driver was attached, or every point is recorded twice.

![The Helpers example map in Play mode](Docs/Images/10-helpers.png)
*`SrVR_Ex06_Helpers` with a circle drawn on the canvas. The input preview shows what the recognizer sees, and the accuracy panel ranks every symbol (here O at 98%, a MATCH).*

## Explore the example maps

The maps are in `/SymbolRecognizerVR/Examples/Maps`, and their pawn Blueprints are in `/SymbolRecognizerVR/Examples/Blueprints`. The **SrVR Guide** tab can open each one directly.

| Map | What it shows |
| --- | --- |
| `SrVR_Ex01_Screen2D` | Mouse positions recorded as a 2D symbol. Start here. |
| `SrVR_Ex02_World3D` | Controller positions in the world, two sources feeding one symbol. Also works with a mouse, no headset needed. |
| `SrVR_Ex03_SpellCast` | One recognizer per hand, with symbol names mapped to spells. |
| `SrVR_Ex04_Painter` | A ray hit turned into 2D surface coordinates, several strokes per symbol. Needs **Project Settings > Physics > Support UV From Hit Results**. |
| `SrVR_Ex05_FollowMode` | Drawing from a vehicle that moves, turns, and tilts. |
| `SrVR_Ex06_Helpers` | The built-in canvases and panels. Press **M** to switch between 2D and 3D. |

The examples focus on input. Before you copy one into gameplay, add the Query Succeeded and Accepted checks from [Read the result](#read-the-result).

## Manage profiles and package your game

### Keep your work in project content

New profiles store samples in `/Game/SymbolRecognizerVR/Editor` and saved networks in `/Game/SymbolRecognizerVR/Runtime`. Keep your data there, outside the plugin folder, so a plugin update can't overwrite it.

To experiment with the shipped **EXAMPLE** profile, select it in Profile, click the duplicate icon, name the copy, and click **Save Copy**. The copy includes the recordings, saved networks, and training settings. It starts with packaging turned off; see below.

To rename a profile or move its folders, edit it and click **Apply Changes**; existing data moves with it. Changing the default folders for new profiles leaves older profiles where they are. Double-click a network name under **Saved Variants** to rename it.

Deleting a profile deletes its samples and all its saved networks. Duplicate it first if there's any chance you'll want them back.

To move samples between projects, use **Export/Import Records** in Record's symbol menus. `.srvrrec` files keep the full recording; 2D symbols can also be exported and imported as images. Exports contain samples only, not saved networks.

Back up the samples, not just the saved networks. A network is enough to recognize drawings, but you'll need the samples to train again after adding a symbol or changing settings.

### Include the saved networks in a build

1. In Profile, select each profile your game uses.
2. Make sure **Add Runtime Dir To Always Cook** is checked. New profiles start with it on; duplicates start with it off. If you change it, click **Apply Changes**.
3. Save everything. Keep the generated catalog, `/Game/SymbolRecognizerVR/AlwaysCook/SrVRRecognizerSaveManager`, in the project.
4. Package the game and test the drawing flow in the build, including the profile picker if you have one.

Only the saved networks are cooked; samples stay in the editor. Unchecking the box doesn't guarantee a profile is left out: if another asset references it, Unreal cooks it anyway.

![Profile packaging option and the catalog asset](Docs/Images/11-cook-profile.png)
*Add Runtime Dir To Always Cook on the profile, and the catalog asset in the AlwaysCook folder.*

Recording and training happen in the editor only. A packaged game recognizes drawings with the networks you shipped; players can't train new symbols.

After a plugin update, a saved network may show a retraining warning. That means it was trained with older input processing. Your samples are still fine: train and save it again. Resaving the asset alone doesn't clear the warning.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The mode or example content is missing | Enable SymbolRecognizerVR and restart if asked. Turn on Show Plugin Content in the Content Browser. |
| The level disappears when the mode opens | That's **Isolate Scene**, which hides the level while you draw. Turn it off in the mode's Viewport settings, or leave the mode. |
| Accept does nothing | Select a symbol and draw something first. Blank samples aren't stored. |
| Launch Training is disabled | Read the message at the top of the panel. Common causes: wrong dimension, a symbol with no samples, too few outputs, or bitmap-only samples with PointNet. |
| A saved network is missing in Test | Check the profile and the 2D/3D selection. Make sure you clicked Save after training; a paused result isn't saved. |
| PointNet says it needs two outputs | Add another symbol or enable Add Unfamiliar Symbol. Empty and Full don't count. |
| A multi-stroke symbol is tested too early | Turn off Test On Stroke End. In Blueprints, keep stroke release and submit as separate actions. |
| Good drawings return NO MATCH | Check the threshold, the rejection setting, the dimension, and in 3D the root frame. Record more varied samples and retrain. |
| Scribbles trigger an action | Gate the action on Query Succeeded and Accepted. Record the scribbles as unfamiliar samples, retrain, and retest your real symbols too. |
| Query Succeeded is false | Check that the profile asset is loaded and has a saved network, and that its dimension matches the recording. Look for `LogSrVR` in the Output Log. |
| VR input is missing or rotated | Check the device status in the viewport. Wake the controllers, check tracking, then calibrate (Viewport View) or recenter (Headset View). In your game, compare the root-frame settings with how you recorded. |
| Releasing one hand stops both | Give each hand its own source index and pass it to StopRecording. The default stops every source. |
| Clearing starts a new line immediately | Reset doesn't close a held stroke. Stop the sources and stop feeding points, then reset. |
| A profile works in PIE but not in a packaged build | Check Add Runtime Dir To Always Cook, the saved catalog, and the profile reference. Repackage and test again. |
| Saving a trained model fails | Check file permissions or source-control checkout for the profile assets. The unsaved result stays available, so you can try Save again; the old model is untouched. |

## Get help

- Discord: [join the Discord server](https://discord.gg/UJHvzkwtu) to ask questions and talk with other users.
- Fab: [SymbolRecognizerVR on Fab](https://www.fab.com/listings/024a1b8e-d762-481c-86fe-736b9b654df6), the plugin's store page.
- Email: [pmacharzewski@gmail.com](mailto:pmacharzewski@gmail.com).

For bug reports, please include your Unreal Engine and plugin versions, 2D or 3D, Grid or PointNet, the steps to reproduce, and any `LogSrVR` messages. For recognition problems, a screenshot of the drawing you expected to match, and what you got instead, helps a lot.
