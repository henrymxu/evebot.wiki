This Wiki Page details the different algorithms and processing techniques used to move audio throughout the system.

### TL;DRs

[Discord Audio](#discord-audio)

Discord provides audio through a [NodeJS stream](https://nodejs.org/api/stream.html#stream_stream).  Streams are created per user and not per channel.  Audio data is only passed through the stream when the user is speaking, so no silence is included in the stream.

[Merging](#merging)

Merging multiple Discord Audio Streams so that they are synchronized with time requires careful insertion of silence packets.  Once they have the right amount of silence inserted, they can be mixed normally.

[Downsampling](#downsampling)

Downsampling is done using a [FIR filter](https://dsp.stackexchange.com/questions/37450/understanding-audio-downsampling-code-javascript-and-adapting-to-a-different-r/37475#37475).

[Audio Channels Conversion](#stereo-mono-conversion)

Audio conversion is done by taking the averages of the two channels in order to create 1 channel.

## Discord Audio

## Merging

## Downsampling

## Stereo Mono Conversion