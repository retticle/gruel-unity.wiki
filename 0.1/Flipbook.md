# Flipbook players
There are currently 2 Flipbook player components available.

## SpriteFlipbook
The SpriteFlipbook component plays `SpriteFlipbookData` files using `SpriteRenderer` components.

To use this Flipbook player:
1. Attach it and a `SpriteRenderer` component to a GameObject.
2. Add a reference to the `SpriteRenderer` component to `SpriteFlipbook`'s "SpriteRenderer" serialized field.

![SpriteFlipbook inspector screenshot](0.1/images/flipbook/flipbook_spriteflipbook_inspector.png)

## ImageFlipbook
The ImageFlipbook component plays `SpriteFlipbookData` files using UGUI's `Image` component.

To use this Flipbook player:
1. Attach it and an `Image` component to a GameObject.
2. Add a reference to the `Image` component to `ImageFlipbook`'s "Image" serialized field.

![ImageFlipbook inspector screenshot](0.1/images/flipbook/flipbook_imageflipbook_inspector.png)

# FlipbookData
Type: Abstract base class  
FlipbookData files are scriptable objects used for storing data related to flipbooks, what frames it has, if it loops, etc..

Flipbook players can automatically play if a FlipbookData file has been linked in, or manually by calling either `Play(FlipbookData flipbookData)` or `Play(bool play)`.

There is currently only 1 type of concrete FlipbookData, `SpriteFlipbookData`.

## SpriteFlipbookData
Type: ScriptableObject

This is a concrete implementation of `FlipbookData`, and is specific to using `Sprites` as frames. It is the data file needed for both `SpriteFlipbook`, and `ImageFlipbook` players.

![ImageFlipbook inspector screenshot](0.1/images/flipbook/flipbook_spriteflipbookdata_inspector.png)