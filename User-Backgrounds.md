# User Backgrounds
Don't like FRAGMENTHUD's default animated background? You can add your own very easily.

## Creating a custom background
If you already have a background you want the HUD to use, skip to step 7.
1. Download and install [VTFEdit Reloaded](https://gamebanana.com/tools/10059).
2. Open it.
3. Open the import menu `CTRL+I`.
4. Select your image.
5. Apply the following options in the new window that appears:
    - Color format: `BGRA8888`
    - Alpha format: `BGRA8888`
    - Texture type: `Animated Texture`
    - Resize: `True`
    - Resize Method: `Nearest Power of 2`
    - Resize Filter: `Quadratic`
6. Press `OK`.
7. Save it `CTRL+SHIFT+S`
    - Save it here: `<TF2 ROOT>/tf/custom/fragmenthud/materials/vgui/replay/thumbnails/user/userbg.vtf`
8. Open TF2, then FRAGMENTHUD's Customization menu. Under `MAIN MENU`, select either `FILL` or `EVEN`.
    - `FILL` stretches the background to fill your screen.
    - `EVEN` stretches the background proportionally. Only use this if your background has an aspect ratio of `1:1`.
9. Apply. If that doesn't work, then restart TF2.