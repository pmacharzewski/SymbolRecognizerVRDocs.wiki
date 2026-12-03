# Recording in VR

Same workflow as [Getting Started](Getting-Started), with **3D Space** in Record and **3D Model** in Train NN. New 3D training settings start with **PointNet**.

In Record, select a symbol and choose a **Headset mode**:

| Headset mode | Use | Alignment |
| --- | --- | --- |
| Viewport View | Look at the monitor and draw with a controller. The headset can stay on the desk while the controllers are tracked. | **Calibrate** (**C**): hold the trigger and sweep your hand from left to right to tell the tool which way is "right". |
| Headset View | Wear the headset and use the panels in VR. | **Recenter** (**U**) brings the drawing area back in front of you. |
| None | VR drawing in the editor is off. Use **Load Recording Level** to record in VR Preview instead. | |

| Controller | Action |
| --- | --- |
| Trigger | Draw |
| Accept button | Store the sample (in Test: recognize) |
| Grip | Clear the drawing |
| Thumbstick up/down | Switch symbols |

**SrVR Details** shows the real button names for your controller. In 3D, Accept also clears the drawing unless you turn off **Clear On Accept**.

![Headset modes and the Headset View panels](Docs/Images/06-vr-recording.png)

Record facing the way players will draw. To a 3D recognizer, a star drawn in front of you and the same star drawn flat on a table are different inputs. Your game must measure drawings in the same frame the editor used; see [3D Recording Frames](3D-Recording-Frames).
