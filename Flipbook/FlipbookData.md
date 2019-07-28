**Type:** `Abstract base class`  
**Description:** This is the base class for all flipbook data files. Variations of it like `SpriteFlipbookData` are used to store information like what frames it has, if it loops, etc..  

Flipbook players can automatically play if a FlipbookData file has been linked in, or manually by calling either `Play(FlipbookData flipbookData)` or `Play(bool play)`.

There is currently only 1 type of concrete FlipbookData, `SpriteFlipbookData`.

## **SpriteFlipbookData**
**Type:** `ScriptableObject`  
**Asset creation menu:** Create/Gruel/SpriteFlipbookData  
**Description:** This is a concrete implementation of `FlipbookData`, and is specific to using `Sprites` as frames. It is the data file needed for both `SpriteFlipbook`, and `ImageFlipbook` flipbook players.

![ImageFlipbook inspector screenshot](/images/flipbook/flipbook_spriteflipbookdata_inspector.png)