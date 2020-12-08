This wiki page describes how E.V.E supports voice enabled features such as voice commands!

### TL;DRs

[Discord Audio Streams](#discord-audio-streams)

Discord uses Opus for audio, DiscordJS has a build in decoder that can convert it to PCM.

[Hotword Detection](#hotword-detection)

Hotword detection is done locally per user stream.  It is possible to make custom hotwords, but not yet.  

[Speech Recognition](#speech-recognition)

Speech recognition is done through the cloud.  Various providers can be used.

[Voice Command Flow](#voice-command-flow)

Voice commands are started by saying the hotword.  After the hotword is said, the user has a set time to complete the command.  After the set time, the audio stream is sent to a speech-to-text engine, after that, the text is treated as a normal messaged command.

## Discord Audio Streams
Discord uses the Opus Codec for audio.  The [DiscordJS library](https://discordjs.guide/voice/receiving-audio.html) can provide user audio streams as Opus, or alternatively decoded as PCM.  The PCM stream has the following specifications: 

- Signed
- 16 Bit
- Little Endian
- Stereo (2 channels)
- 48000Hz

This specifications are important when passing the audio to the Hotword Detection and Speech Recognition engines.

## Hotword Detection
E.V.E supports local hotword detection through 2 external libraries: 

- [Porcupine](https://github.com/Picovoice/porcupine)
- [Snowboy](https://github.com/Kitt-AI/snowboy)

### Porcupine
Porcupine is has a [list](https://github.com/Picovoice/porcupine/tree/master/resources/keyword_files/wasm) of hotwords that can be used for free on NodeJS, custom hotwords require an enterprise license.

### Snowboy
Snowboy is set to be deprecated on Dec 31st 2020.

## Speech Recognition

## Voice Command Flow
