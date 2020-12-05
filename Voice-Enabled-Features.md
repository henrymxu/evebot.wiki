E.V.E supports voice enabled features such as voice commands!

## Discord Voice Streams
Discord uses the Opus Codec for voice.  The [DiscordJS library](https://discordjs.guide/voice/receiving-audio.html) can provide user audio streams as Opus, or alternatively decoded as PCM.  The PCM stream has the following specifications: 

- Signed
- 16 Bit
- Little Endian
- Stereo (2 channels)
- 48000Hz

This specifications are important when passing the audio to the Hotword Detection and Speech Recognition engines.

### Hotword Detection
E.V.E supports local hotword detection through 2 external libraries: 

- [Snowboy]()
- [Porcupine]()

### Speech Recognition


