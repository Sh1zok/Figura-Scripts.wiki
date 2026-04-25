All library settings values ​​are stored in the root of the library itself: `voiceChat`

***
## `hostVoiceVolumeRefreshRateTicks`
The time interval in ticks between sending pings for synchronizing `voiceChat.get.hostVoiceVolume`

```lua
voiceChat.hostVoiceVolumeRefreshRateTicks = 5 -- Now the interval between pings is a quarter of a second
```

> [!TIP]
> Default value hostVoiceVolumeRefreshRateTicks: 2 Ticks

***
## `voiceSmoothingStrenght`
Smoothing strength `smoothHostVoiceVolume`, affects the speed of mouth closing/opening when used in this example.

```lua
voiceChat.voiceSmoothingStrenght = 40 -- Now the speed of closing/opening the mouth is twice as fast
```

> [!TIP]
> Default value voiceSmoothingStrenght: 20

***
## `voiceCutoffThreshold`
The value below which the voice is cut off in order to save pings.

```lua
voiceChat.voiceCutoffThreshold = 0.1
```

> [!TIP]
> Default value voiceCutoffThreshold: 0.05