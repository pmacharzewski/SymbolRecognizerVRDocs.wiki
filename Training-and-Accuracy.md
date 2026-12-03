# Training and Accuracy

## Models

Both models work in 2D and 3D. Each variant remembers the model it was trained with.

| | Grid | PointNet |
| --- | --- | --- |
| Input | Drawing turned into a pixel grid (2D) or voxel volume (3D) | Points sampled along the strokes |
| Detail setting | **Grid Resolution**. This is the same setting as **Recording Quality** in Record; it also sets thumbnail size. High values get expensive quickly in 3D. | **Sampled Points** |
| Default for | 2D | 3D |
| Samples imported from images | Usable | Not usable: needs real stroke data |
| Minimum outputs | | Two: two symbols, or one symbol plus **Add Unfamiliar Symbol** |
| Control symbols | Learns `Empty` and `Full` | Learns `Empty` only; a filled area has no strokes to sample |

If one symbol keeps failing, train the other model as a second variant and test both with the same drawings.

## Presets

Start with **Balanced**. Competing Scores presets use SoftMax: the scores of all symbols add up to 1.

| Preset | Model | Use |
| --- | --- | --- |
| Balanced | Grid, PointNet | Default starting point. |
| Quick Training | Grid | Faster training while you iterate on recordings. Recognition is not faster. |
| Competing Scores | Grid | Scores as shares of one total. |
| Higher Capacity | Grid | Larger network for symbol sets the simpler presets can't separate. Needs more training time. |
| Higher Capacity - Competing Scores | Grid, PointNet | Larger network with competing scores. |
| Compact | PointNet | Smaller, faster model; may accept more unfamiliar drawings. |

PointNet presets don't change **Sampled Points**.

## Teach it what to reject

**Add Unfamiliar Symbol** (Train NN, **Training Data**, on by default) adds a "none of the above" output. Give it the drawings that fool your model:

1. In Record, add a symbol such as `NotCircle`, and enable **Unfamiliar Symbol** in its row menu.
2. Record the scribbles and near-misses that currently come out as `Circle`.
3. Train from scratch and save.
4. In Test, keep **Reject Unfamiliar Drawings** on. Retest the bad drawings and your good circles.

`NotCircle` is never returned to your game; it only trains the rejection output. **Reject Unfamiliar Drawings** appears in Test only for networks trained with that output.

![Marking a group as Unfamiliar Symbol](Docs/Images/07-unfamiliar.png)

**Add Control Symbols** adds the reserved `Empty` and `Full` outputs, trained from generated examples. Don't use those names for your own symbols.

Changing Add Unfamiliar Symbol or Add Control Symbols requires training from scratch.

## Read training results

**Automatic** training runs until it reaches its **Precision** and **Difference** goals. **Custom** training runs a fixed number of cycles. Neither changes **Match Threshold**, which applies only when recognizing.

By default, the goal is scored on the samples the network trained on, so it looks better than real play. To score it on unseen drawings, set **Holdout Validation** (advanced **Training Data**, Automatic mode only) to **Hold Out**. It needs about 8 or more samples per symbol; with fewer, one held-out outlier can keep its symbol failing and the run trains to the cycle limit. The **Rescue** options move such a stuck drawing into training instead.

| Result | Meaning |
| --- | --- |
| Passed with a lower bar | Adaptive thresholds relaxed the goal for that symbol. Test it at the threshold your game uses. |
| Still failing | Check that symbol's samples before training longer. One mislabeled or very different drawing is a common cause. |

**Record cycle history** collects only from the moment you turn it on and is not saved with the network.

## Pause, continue, save

- A paused result exists only in this editor session. Save it before closing the editor or leaving Train NN.
- **Save** replaces the network saved under the selected variant name.
- **Continue** can't carry over a change of model, symbol list, or input size; that needs a fresh run.
- Replacing or deleting a sample changes the training data only. Saved networks stay as they are until you train and save again.
