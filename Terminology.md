# Terminology
For clarity's sake, it's best to define some terms.

## Core Foundry Terms
* **Playlist:** A container for a set of sounds which defines how they should be played.
* **Playlist Sound:** A single sound entry of a playlist. You can think of this as a single "track" or "song" in a playlist, although a playlist sound does not have to be musical in nature.
* **Audio Source:** A reference to an audio file. Each playlist sound is associated with one.

## Crossblade-Specific Terms
* **Crossblade Sound Layer:** A playlist sound can be configured with one or more of these. Each layer has both its own unique audio source as well as a number of events that can trigger it. 
    * Note that this term has nothing to do with the [Canvas Sounds Layer](https://foundryvtt.com/article/canvas-layers/).
* **Crossblade Event:** A trigger that can change which Crossblade sound layers are currently audible.