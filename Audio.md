This Wiki page details the different algorithms and processing techniques used to move audio throughout the system.  This page only describes the implementation of the algorithms, for the usage check out the [Voice](https://github.com/henrymxu/evebot/wiki/Voice) page.

### TL;DRs

[Discord Audio](#discord-audio)

Discord provides audio through a [NodeJS stream](https://nodejs.org/api/stream.html#stream_stream).  Streams are created per user and not per channel.  Audio data is only passed through the stream when the user is speaking, so no silence is included in the stream.

[Merging](#merging)

Merging multiple Discord Audio Streams so that they are synchronized with time requires careful insertion of silence packets.  Once they have the right amount of silence inserted, they can be mixed normally.

[Downsampling](#downsampling)

Downsampling is done using a [FIR filter](https://dsp.stackexchange.com/questions/37450/understanding-audio-downsampling-code-javascript-and-adapting-to-a-different-r/37475#37475).

[Stereo Mono Conversion](#stereo-mono-conversion)

Audio conversion is done by taking the averages of the two channels in order to create 1 channel.

## Discord Audio
For more details on the specifications of the audio provided by Discord, visit [this](https://github.com/henrymxu/evebot/wiki/Voice-Enabled-Features#discord-audio-streams) wiki page.  

Discord Audio is retrieved from an unofficially supported API, but DiscordJS attempts to support it.

In order to receive Audio from other users in the Voice Channel, you must send some packets first, this is why upon connecting to the channel, a [silent audio stream](https://github.com/henrymxu/evebot/blob/main/src/utils/SilentStreamUtils.ts) is created and played.  Although DiscordJS also has this built in, it seems to be unreliable and sometimes does not properly send the initial packets.

Discord audio is retrieved per user and not per channel.  This has its benefits and drawbacks.  The benefit being that each user is isolated by default, allowing voice commands to be uninterrupted and the ability to create clips / recites of a single user.  The drawback being that in order to create a clip of the entire channel, each user's audio stream must be merged together.  Merging streams would usually be simple, but in the case of Discord, since silence packets are not sent through the stream, audio streams desynchronized with time. This means that when the user streams are merged together, the merged stream is also not synchronized correctly.  The solution to this issue is discussed in the [merging](#merging) section.

## Merging

## Downsampling

## Stereo Mono Conversion