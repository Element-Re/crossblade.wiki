# Using Crossblade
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

![image](https://user-images.githubusercontent.com/86752832/177106667-df086489-d2b0-4f17-80af-713ac58e28ee.gif)

With this, the playlist sound is fully configured. Crossblade will use the playlist sound's main audio source for all cases in which there isn't a sound layer with a better match. In this case the only additional layer is configured to play in combat when the current combatant has a "hostile" disposition.

The GM starts a combat and begins playing the newly-configured playlist sound. They note that as each combatant takes a turn, Crossblade fades dynamically between the two layers based on the combatant's disposition!

## More Advanced Usage
Crossblade is not limited to playlist sounds with only two layers. A playlist sound can have multiple layers with their own triggering events, and each layer can be triggered by more than one event. If multiple layers are triggered by the same event, they will play simultaneously, effectively mixing together to a single blended sound.

[Complex Layers Example](https://user-images.githubusercontent.com/86752832/177099788-4f7029d2-7f66-42c2-a2d8-f7c0c74e9d35.png)

You can include a Crossblade sound layer that references the same file as the playlist sound's main audio source. This will allow you to configure it to play during specific events as well as when there is no other applicable event.

### Fading Layers
When a Crossblade event occurs, Crossblade will attempt to fade the layers of any playing Crossblade-configured sounds based on the following rules:
* For any layers that are configured for the current event, they will fade in if they are not currently playing.
    * If no layers are configured for the current event, Crossblade will check if any layers are configured for the Default event, and fade those in instead.
        * If no layers are configured for the Default event, fade in the base sound's audio source instead.
* For any layers that are **NOT** configured for the current event, they will fade out if they are currently playing.

Crossblade uses the fade duration on the playlist or playlist sound when fading sound layers in and out. If your layer transitions are too abrupt, try setting a fade duration. Around 1000ms seems to work pretty well for most cases. 

### Event Types
* **Default:** This event will trigger if no other, better event applies.
* **Combatant:** These will only trigger during combat, based on the disposition of the current combatant.
* **Game Paused:** This event will trigger when the game is paused. A setting controls whether or not this event can trigger during combat. In addition to the Module Settings tab of the Configure Game Settings dialog, there is a button to toggle this setting on and off and in the Ambient Sound Controls menu on the left side of the game window.
* **Custom:** A new event type as of 1.1.0, a custom event will supersede all other events if it applies, and persist until removed. Custom events can be triggered via a macro or set directly from the playlists sidebar.
    * Check the Crossblade macro compendium for some examples of how to trigger a custom event via a macro.

![image](https://user-images.githubusercontent.com/86752832/177439893-eb01bf63-961b-4b28-b658-4c310300e525.png)

*The custom event control in the playlists sidebar, with the custom event set to "Dynamic"*

## Preloading Playlists and Sounds
Crossblade adds a right-click context menu option to playlists to automatically preload all playlist sounds and Crossblade sound layers for all connected clients, rather than having to preload each playlist sound one-by-one. Depending on the number of playlist sounds and layers and the clients' connections this could take quite a while, so it's only really recommended for use for small playlists.

![image](https://user-images.githubusercontent.com/86752832/177440160-875b41aa-0844-457d-a6ac-0c1d7b913f69.png)

When sounds in playlists are not set to repeat, the next sound in the playlist, including all sound layers, should preload automatically a bit before it is ready to play.