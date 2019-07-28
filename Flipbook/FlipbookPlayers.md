A simple Flipbook system that plays a series of frames at a set frame rate.  

Using Flipbooks means that Unity animations and controllers don't need to be created for simple one off sprite animations. Simply create a `FlipbookData` file, add the frames you want, the FPS, and material, and play it using a flipbook player like `SpriteFlipbook` on a `SpriteRenderer`.  

# **SpriteFlipbook**
**Type:** `Component`  
**Description:** This component plays `SpriteFlipbookData` data files, using a `SpriteRenderer`.  

To use this Flipbook player:
1. Attach it and a `SpriteRenderer` component to a GameObject.
2. Add a reference to the `SpriteRenderer` component to `SpriteFlipbook`'s "SpriteRenderer" serialized field.

![SpriteFlipbook inspector screenshot](/images/flipbook/flipbook_spriteflipbook_inspector.png)

# **ImageFlipbook**
**Type:** `Component`  
**Description:** This component plays `SpriteFlipbookData` data files, using a `SpriteRenderer`.  

To use this Flipbook player:
1. Attach it and an `Image` component to a GameObject.
2. Add a reference to the `Image` component to `ImageFlipbook`'s "Image" serialized field.

![ImageFlipbook inspector screenshot](/images/flipbook/flipbook_imageflipbook_inspector.png)