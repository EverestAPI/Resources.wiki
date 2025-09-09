# Cassette Music

Cassette music has a reputation for being difficult and confusing to work with, so this guide aims to demystify and clarify how cassette music works. It will go over how the cassette music system works, how to create songs for the cassette system, sequence them in FMOD, and how to implement them in Lönn. This guide will also include some best practices when working with it and some advanced techniques to showcase the possibilities of the system.

This guide also aims to be a definitive explanation of everything there is to know about cassette music. If there are any errors, missing facts, or clarifications needed, please reach out to `@verticalzone` in the Celeste Discord, or update this page yourself!

***

* [How Cassette Music Works](#how-cassette-music-works)
  * [In FMOD](#in-fmod)
  * [In Celeste/Everest](#in-celesteeverest)
* [Creating Cassette Music](#creating-cassette-music)
  * [Map Making: How to Implement Cassette Music in Lönn](#map-making-how-to-implement-cassette-music-in-lönn)
  * [Production: How to write Cassette Music](#production-how-to-write-cassette-music)
  * [Sequencing: How to create a Cassette Music Event in FMOD](#sequencing-how-to-create-a-cassette-music-event-in-fmod)
* [Advanced Techniques](#advanced-techniques)

***

## How Cassette Music Works

### In FMOD

Under the hood, cassette music actually operates in fundamentally the same way as all music events in FMOD. The key difference is that instead of using the main playhead and timeline in FMOD, cassette music uses a parameter and parameter sheet that take on the same roles. This allows Celeste itself to control the playback speed of the song through the game code (rather than the FMOD bank controlling this), which in turn lets Celeste adjust the cassette blocks with the same code to ensure they never desync from the music.

This parameter is called `sixteenth_note` in all vanilla cassette music, and is capped at values between 1 and 257 (although only 1-256 are actually used in-game). Each value represents the next moment in time, at a temporal "resolution" of a 16th note. Because this temporal resolution is monumentally lower than the sample rate that the main timeline uses, the parameter sheet functions much more like a sequencer or music box, instead of streaming audio.

<img src="https://github.com/user-attachments/assets/ef497e5f-8999-4ce4-a102-0890594d8ea2" width="75%">

<sub>Example of the `sixteenth_note` parameter sheet for a cassette song. Notice how it looks like the main timeline if every note of the song was its own audio clip!<sub>


When Celeste wants to play cassette music, it will manually increment the parameter from 1 to 2, to 3, etc., at a fixed speed, acting as the playhead. The individual notes of the song are placed on this sheet at the right time, so that they play only once the parameter-playhead crosses over them (like the strikers of a music box reaching each pin, or the playhead in a DAW reaching MIDI data on the piano roll).

Like a music box, the "notes" on the parameter sheet hold no temporal information within themselves, only instrument and pitch. As they are not on the main timeline, the audio files that make up these notes are played as "asynchronous" clips by FMOD. Like a sampler, asynchronous events begin playing their audio file when they are triggered, completely independent of what the main playhead (or parameter playhead, for that matter) is doing.

Beyond what is happening in the parameter sheet, the FMOD event for each cassette song does still have its main timeline. To prevent the event from cancelling itself early, each cassette song features a loop region to prevent the main playhead from ever reaching the end of the event and ending prematurely.

(There is also a snapshot that is triggered by the main playhead, which lowers the volume of all ambience layers, to ensure they don't obscure the music. When Celeste stops a cassette song, it will change a parameter called `ahdsr_controller` from 1.0 to 0.0, which enables a transition region that allows the playhead to escape the loop and cancel the snapshot. The snapshot itself uses an AHDSR with a 2 second attack and release, so that the effects of the snapshot comes in/out gradually. So, when the snapshot ends, the ambience will fade back in slowly, rather than instantly.)



### In Celeste/Everest

When Madeline enters a room with at least one cassette block, Celeste will fade out the current music (without pausing it), and begin the "tick" sound effect to "count in" the song. After four ticks, Celeste will begin to play the cassette music by incrementing the `sixteenth_note` parameter at a steady pace. By default, it will update it every 10 frames, resulting in the music playing at a tempo of 90 ticks per minute, and the cassette blocks will update every second tick, or eight steps of the parameter. By default, the parameter will immediately stop updating if Madeline begins to transition to another room, even if that room also has cassette blocks. Everest adds the ability to remove this pause, allowing the parameter to update during room transitions, so that the music plays continually.

The number of blocks to cycle through is determined by the highest index block in the room, with a minimum of two colours (blue and pink). Which block is active is not tied to the music, but rather the game tries to ensure that blue is activated on the first update after Madeline enters a room or respawns. If Madeline collects a Cassette Tape, the system is disabled by deactivating all cassette blocks, ending the cassette music event, and fading the main music back in.

Unlike most game logic, this system does not get paused during freeze frames, to ensure the music does not "hitch" every time a freeze frame occurs, and to not result in players mis-timing their inputs. The way this is implemented is slightly faulty, but mostly a non-issue. However, lag frames still affect the system. If the game is lagging, the parameter cannot be properly updated to play the next note until the lag is finished. When lag occurs, Celeste will account for it by quickly playing through the lost beats once the game stops lagging, until it is caught up to where it "should" be. This tends to happen whenever Madeline respawns, especially in larger/laggier rooms, and the "sped up" part tends to be contained during Madeline's respawn animation, so it rarely affects gameplay.

Upon the release of Farewell, an option was added to have rooms with cassette blocks use the main music, rather than the cassette music specified in the metadata. This mode also omits the "tick" sound effects on top of the music. Despite this, the "count-in" section still occurs before the parameter begins updating, resulting in a silence where the original system would have played four ticks. When in this mode, rather than ending the event upon collecting a Cassette Tape, the `sixteenth_note` parameter is stopped instead.

***

## Creating Cassette Music

### Map Making: How to Implement Cassette Music in Lönn

To implement cassette music in a map, simply set the `Cassette Song` metadata to the desired FMOD event, just like the main music. If no song is set, Celeste will default to Chapter 1's cassette song. To use the alternate method seen in Farewell, where cassette rooms play the main music and omit the tick sound effects, set the `Cassette Song` to the single character "-" without the quotes.

Lönn features several metadata options to customize cassette music in a map. As these are set in metadata, they are relatively rigid and unchangeable mid-map.

<img src="https://github.com/user-attachments/assets/869c6a10-ec9f-4a33-aa83-df3e4a68db8f" width="50%">

<sub>Metadata options for music in Lönn.<sub>


`Max Beats`: "Beats" are the internal name for the variable that keeps track of the `sixteenth_note` parameter*. This value tells Celeste how many total steps there are for the parameter, and the system will loop back to 1 after reaching the maximum. 

`Beats per Tick` defines how many beats occur between each tick sound effect. Default value is 4, resulting in a tick being heard on each quarter note of the song.

`Ticks per Swap` defines how many ticks occur between the cassette blocks updating to their next state. Default value is 2, resulting in cassette blocks changing on every second tick. This value is also used to determine which tick sound to use; a "high" sound on block changes, and a "low" sound on all other snaps.

`Leading Beats` defines how long the "count-in" before the music begins is. Set to 16 by default, and when combined with the default 4 beats per tick, results in the standard 4 ticks before the music starts. Because this value is tied to beats and not swaps, unexpected behaviours can arise when this value does not correspond to a whole number of swaps. When this happens, the swap sequence will begin on the first step of the lead-in, then reset the sequence once the music begins playing. This will result in whichever block is active when the music begins to remain active for longer than the `Ticks per Swap` value. As such, is it recommended for the mapper to ensure the value for `Leading Beats` to correspond to a whole number of swaps. This can be guaranteed by multiplying the `Beats per Tick` and `Ticks per Swap` values together, and having this value be a multiple of that product.

`Beat Index Offset` is used to offset the ticks/swaps from the music. Defaults to 0, resulting in a swap occurring at the same time the music begins. A common use case for an offset is to move the swaps to the "backbeat" of the music (ticks 2 and 4, instead of 1 and 3). So, to achieve the backbeat timing with all other values at their default (such as vanilla cassette music), an offset of 4 should be used. When the music begins, instead of starting with `sixteenth_note` equal to 1, it will be set to 1 plus this offset, resulting in some notes being skipped when the music begins, though they will still be heard when the song loops.

`Tempo Multiplier` and `Number of Colours` are only used when `Old Behaviour` is ticked. The old behaviour is largely redundant to the updated system, and not recommended to be used.

`Active During Transitions` is what allows cassette music to continue playing during room transitions. For single cassette rooms (like the A and B sides in vanilla) it is recommended to keep this unticked. If multiple cassette rooms neighbour each other, it is recommended to enable this to avoid a gap in the music/pulse.

The final element to consider in cassette mapmaking is the tempo. With a tempo multiplier of 1.0, Celeste will play the music at quarter note = 90 bpm. As mentioned above, if `Old Behaviour` is ticked, then this is set in the metadata. However, this locks every cassette room in the map to one tempo. With `Old Behaviour` unticked, the tempo is instead determined by the cassette blocks themselves, and done on a per-room basis instead. If more than one block has a tempo multiplier set to anything other than 1.0, the tempo on the *oldest block in the room* is prioritized. This is usually (but not always) the block with the lowest ID. It is recommended to only have one block in a room define a tempo to avoid any confusion during the mapping process.

<sub>*while referring to the individual 16th notes as "beats" in the code can be confused with the musical beat of each song lining up with the ticks, this guide will use this terminology to match the code and user experience in Lönn as closely as possible.<sub>

### Production: How to write Cassette Music

WIP


### Sequencing: How to create a Cassette Music Event in FMOD

WIP

***

## Advanced Techniques

WIP