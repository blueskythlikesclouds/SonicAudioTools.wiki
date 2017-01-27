# Terms
## Cue
A cue is a sound node that the game can trigger. It references to one Synth node, which can be a Track, Block or Sound. A set of Cues is called Cue Sheet, which is where the name of the Cue Sheet Binary (CSB) comes from. 
## Synth
A synth is a node which can be referenced to Cues. They all have the same parameters with various values, also applying to their children if they exist. A Synth node can be one of those three:
### Track
A set of Synth nodes which can contain Blocks or Sounds. Imagine an audio editor in your mind. The horizontal blocks which contain sounds is what represents a track. It can't have a Sound Element node referenced. Track nodes can have different playback types, such as:
* **Polyphonic:**
Means that the children will be played at the same time.
* **Random No Repeat:**
Means that a random child will be chosen and played. However, it won't repeat twice if it was already chosen in the previous playback.
* **Sequential:**
Means that the children will be played in order.
* **Random:**
Means that a random child will be chosen and played. It can repeat twice unlike Random No Repeat.

### Block
A set of Synth nodes which can contain Blocks or Sounds. It is basically like a Track, however, the only difference is, if you again imagine an audio editor in your mind, it's a vertical block which has sounds grouped together, taking place in a track. Block nodes can have different playback types, which are the same as Tracks.

### Sound
A Synth node which usually has a Track or Block as parent, but it can be also used alone. It is basically the container of the audio that is going to be played. It references to Sound Element nodes.

## Sound Element
Actual audio source of the sound nodes. It can have two audio sources, which are intro and loop.

## AISAC
An AISAC is a real-time parameter control system, which Synth nodes can have them referenced. For example, you can decrease the volume of a Synth node when the distance between you and the Synth node in the 3D world increases. Currently, it's not a good idea to create custom AISAC nodes, since it's really hard to do that without a graph visualizer. Plus, AISACs aren't even fully understood yet. But, we provided a small function that lets you load/save AISAC nodes from/to XML templates. That way, you can use the AISAC nodes from a CSB file from your game.

## Voice Limit Group
A Voice Limit Group is a set of sound nodes, where you can limit the amount of instances played.