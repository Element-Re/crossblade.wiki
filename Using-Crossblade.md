[Basic Usage Example](https://user-images.githubusercontent.com/86752832/177098131-e79c132b-255e-4b65-ab63-93595df7b6b2.mp4)

The following is a detailed example of a simple use case: The GM has two audio files that represent the same song in two different tonal variations.
* *Gathering Clouds (Precipitation)*
    * A subdued, tactical-sounding battle track. The GM wants this to play under most circumstances. 
* *Gathering Clouds (Storm)*
    * A more tense, percussion-heavy battle track. The GM wants this to be played only on **Hostile** combatants' turns during combat

The GM creates a "Battle" playlist and then adds a playlist sound underneath it, setting the audio source to the *Gathering Clouds (Precipitation)* file. So far this is standard Foundry configuration for a new playlist and playlist sound.

![image](https://user-images.githubusercontent.com/86752832/177101910-7df11ee4-a693-4c29-9b19-933f8223c9db.png)

Next the GM opens the Crossblade sound layer configuration dialog by right clicking on the playlist sound and selecting "Configure Sound Layers".

![image](https://user-images.githubusercontent.com/86752832/177102220-b77a60fe-812a-4308-b84d-dff394cf752f.png)

The GM adds a single layer by clicking the '+' icon in the upper right of the dialog, setting the source of the new layer to the *Gathering Clouds (Storm)* file. Then they add an event row by clicking the '+' beneath the audio source, setting it Combatant, Hostile.

![1 1 0_basic-layer-configuration](https://user-images.githubusercontent.com/86752832/177106667-df086489-d2b0-4f17-80af-713ac58e28ee.gif)

With this, the playlist sound is fully configured. Crossblade will use the playlist sound's main audio source for all cases in which there isn't a sound layer with a better match. In this case the only additional layer is configured to play in combat when the current combatant has a "hostile" disposition.

The GM starts a combat and begins playing the newly-configured playlist sound. They note that as each combatant takes a turn, Crossblade fades dynamically between the two layers based on the combatant's disposition!

## More Advanced Usage
Crossblade is not limited to playlist sounds with only two layers. A playlist sound can have multiple layers with their own triggering events, and each layer can be triggered by more than one event. If multiple layers are triggered by the same event, they will play simultaneously, effectively mixing together to a single blended sound.

[Complex Layers Example](https://user-images.githubusercontent.com/86752832/177099788-4f7029d2-7f66-42c2-a2d8-f7c0c74e9d35.png)

You can include a Crossblade sound layer that references the same file as the playlist sound's main audio source. This will allow you to configure it to play during specific events as well as when there is no other applicable event.