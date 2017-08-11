# Summary
With this program, you can edit CSB (Cue Sheet Binary) files fully, meaning the program may be complicated for you at first use, but you can do many advanced things using it, which no one achieved to do with these files.
You can create a CSB file from scratch, or import an already available one into a project, and edit that.
You can also unpack/pack AAX files, convert various video game music formats to WAV, or split them into intro/loop parts, which may be useful for you in this program, or for other things.

# Project Nodes
## Cue Node
It's triggered in game to play audio. It's holding name and identifier, also specifying what synth node is going to be played. You can reference any synth node to those.
## Synth Node
Either a sound, track or block. It contains various sound parameters which allows you to determine how audio sounds real-time, such as volume, pitch, etc. Those parameters are also applied to children, if they exist.
### Track Node
A synth node which contains children as either a sound or block. It makes children play in various modes. For example, in polyphonic mode, you can add sounds to track and make those sounds play at the same time. Those are the modes you can use:
* **Polyphonic:**
Makes every child play at the same time.
* **Random No Repeat:**
Randomly selects a child node and plays it. Doesn't play the same child twice, next selected child becomes always different. This mode, for example, helps voices to feel natural.
* **Sequential:**
Plays children in order. For example, you have two child nodes. First cue playback will play the first child, second playback will play the second.
* **Random:**
Randomly selects a child node and plays it. Doesn't mind if selected child was already played previously.

### Block Node
Same as tracks, but it's simply the child of a track (or block.) For example, have a polyphonic track, and a block with random mode on. Track's children will be played at the same time, but in each call, the block will randomly play a child and it won't sound the same every play.

### Sound Node
A synth node which plays a single sound. Either is the child of a track or a block, or just stays there itself with no parent. You reference sound element nodes to those type of synths.

## Sound Element Node
Holds audio data. Can use many formats, like .ADX, .DSP, etc., but not many are found. Details are explained in the program.

## AISAC Node
An AISAC is a real-time parameter control system. For example, you can decrease the volume of a synth node when the distance between you and synth node in 3D world increases. Currently, it's not a good idea to create custom AISAC nodes, since it's really hard to do that without a graph visualizer. Plus, AISACs aren't fully understood yet. But we provided a small function that lets you load/save AISAC nodes from/to XML templates. That way, you can use AISAC nodes from a original CSB file, from your game. You reference those to synth nodes.

## Voice Limit Group Node
Limits the amount of sounds in a playback. Can be useful if a cue is triggered a lot. You reference these to synth nodes.