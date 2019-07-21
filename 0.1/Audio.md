# AudioController
Type: Component  

AudioController is a singleton component that manages playing sound effects and music.

## Setup
AudioController must be manually initialized by calling its `Init()` method.

## Sfx API
### Sfx Properties
* SfxEnabled
* MaxSfxSources
* SfxAudioMixerGroup

### Sfx Public Methods
* int PlaySfx(SfxData sfxData, float delay = 0.0f)
* StopSfx(int audioSourceId)
* bool IsSfxPlaying(int audioSourceId)

## Music API
### Music Properties
* MusicEnabled
* MusicAudioMixerGroup
* MusicFadeDuration

### Music Public Methods
* PlayMusic(MusicData musicData)
* StopMusic()

## Playing sound effects


# SfxData
Type: ScriptableObject

SfxData is a scriptable object for storing data related to how a specific sound effect should be played. This means that you can set your settings and do tweaks in just one spot, rather than everywhere that audio clip needs to be played.

When telling the AudioController to play a sound effect, an SfxData file must be passed in.

![SfxData inspector screenshot](0.1/images/audio_sfxdata_inspector.png)

# MusicData
Type: ScriptableObject

MusicData is a scriptable object for storing data related to how a music file should be played.

When telling the AudioController to play a sound effect, a MusicData file must be passed in.

![MusicData inspector screenshot](0.1/images/audio_musicdata_inspector.png)