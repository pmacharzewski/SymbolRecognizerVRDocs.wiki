# Getting Started

## Open the tools

Choose **SymbolRecognizer VR** in the editor mode dropdown. The examples are in `/SymbolRecognizerVR/Examples` (plugin content).

![Choosing the mode, and the plugin's Examples folder in the Content Browser](Docs/Images/01-open-tools.png)

The mode has four tools, used in this order: **Profile**, **Record**, **Train NN**, **Test**. The **SrVR Details** tab lists the keyboard and controller shortcuts of the active tool. The **SrVR Guide** tab walks you through the same steps as this page and highlights each control; restarting or exiting a guide never touches your data.

| Key | Record | Test |
| --- | --- | --- |
| Space | Accept the drawing as a sample | Recognize the drawing |
| R | Clear the drawing | Clear the drawing |
| C | Calibrate (VR, Viewport View) | Calibrate |
| U | Recenter (VR, Headset View) | Recenter |

## Your first recognizer

Start with two shapes that look nothing alike, such as a circle and a triangle. This walkthrough uses the mouse; for controllers, see [Recording in VR](Recording-in-VR).

### 1. Create a profile

In **Profile**, click **New**, enter a name such as `MySymbols`, keep the suggested folders, and click **Save New Profile**.

The profile has an **editor asset** (your samples) and, once you save a trained network, a **runtime asset** per variant (what your game loads).

![New profile form and the created profile](Docs/Images/02-new-profile.png)

### 2. Record samples

1. In **Record**, select **2D Space**.
2. Type `Circle` in **Symbol Name...**, click **Add**, and select the row.
3. Draw in the viewport. A symbol can have several strokes.
4. Press **Space** to store the drawing as a sample.
5. In 2D the drawing stays on the canvas after Accept. Press **R** before drawing the next one.
6. Repeat for `Triangle`.

Record 10–20 samples per symbol. Draw them the way players will: big, small, squashed, sloppy. The network learns only the variation you show it, so twenty identical circles teach it less than ten different ones. The panel warns below five samples per symbol, but five is the bare minimum.

Samples are saved to the editor asset as soon as you accept them.

![Record tool with a selected symbol and a fresh drawing](Docs/Images/03-record-sample.png)

### 3. Train and save

1. In **Train NN**, choose **2D Model**.
2. In **Neural Variant**, type `FirstTry` in **Variant name...** and press **Enter**.
3. Leave **Recognition Model** on **Grid**, pick the **Balanced** preset, and click **Launch Training**.
4. When training stops, read the **Result** section and click **Save**.

Nothing is used until you click **Save**. Save writes the runtime asset `/Game/SymbolRecognizerVR/Runtime/MySymbols/MySymbolsFirstTry_2D`, which Test and your game load. Until then, an older network saved under the same variant name stays in place.

![Train NN setup with a new network name](Docs/Images/04a-train-setup.png)

![Train NN after training stopped](Docs/Images/04b-train-result.png)

### 4. Test

1. In **Test**, select 2D and `MySymbols` / `FirstTry`.
2. Draw a circle or a triangle and press **Space**.
3. Draw something that should not match, such as a scribble, and check that it is rejected.

A model trained only on circles and triangles may call a scribble a "circle" with a high score. [Teach it what to reject](Training-and-Accuracy#teach-it-what-to-reject) fixes that.

Watch the gap between the top two scores: when it is small, the model confuses those two symbols.

For one-stroke symbols, **Test On Stroke End** shows the result as soon as you release.

![Test results for a circle and for a scribble](Docs/Images/05-test-match-nomatch.png)
*Same saved network, two drawings. The circle is a MATCH; the scribble is rejected as unfamiliar.*
