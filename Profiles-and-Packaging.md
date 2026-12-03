# Profiles and Packaging

## Where data lives

| Data | Default folder | Cooked |
| --- | --- | --- |
| Samples (editor asset) | `/Game/SymbolRecognizerVR/Editor` | No |
| Saved variants (runtime assets) | `/Game/SymbolRecognizerVR/Runtime/<Profile>` | When packaging is on for the profile |
| Catalog | `/Game/SymbolRecognizerVR/AlwaysCook/SrVRRecognizerSaveManager` | Always |

You need the samples to retrain after adding a symbol or changing settings; a saved network alone can't be retrained.

## Managing profiles

- **Duplicate** (Profile, duplicate icon, **Save Copy**) copies recordings, saved variants, and training settings. The copy starts with packaging **off**. Use it to experiment with the shipped **EXAMPLE** profile.
- **Apply Changes** after renaming a profile or changing its folders moves the existing data. Changing the default folders for new profiles doesn't move older profiles.
- **Delete** removes the samples and every saved variant of the profile.
- **Export/Import Records** (Record, symbol menus) moves samples between projects as `.srvrrec` files; 2D symbols can also use images. Exports contain samples only, not networks.

## Packaging

1. For each profile your game uses, check **Add Runtime Dir To Always Cook** in Profile and click **Apply Changes**. New profiles start with it on; duplicates start with it off.
2. Keep the catalog asset in the project.
3. Test the drawing flow in a packaged build, including the profile picker if you have one.

![Profile packaging option and the catalog asset](Docs/Images/11-cook-profile.png)

## After a plugin update

A saved network may show a retraining warning: it was trained with older input processing. Train and save it again; your samples are still valid. Resaving the asset doesn't clear the warning.
