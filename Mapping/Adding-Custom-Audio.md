# Adding Custom Audio

*   [Setting Yourself Up](#setting-yourself-up)
*   [Audio Compression](#audio-compression-options)
*   [Creating Banks](#creating-banks)
*   [Custom Sounds](#custom-sounds)
*   [Overwriting Vanilla Events](#overwriting-vanilla-events)

Note: if a musician or someone else handed you usable FMOD files to use in your map, skip to step 11 in the "Creating banks" section. The first 10 steps explain how to take the audio files and make them into those.

## Setting Yourself Up

You'll need:
- FMOD Studio **1.10.20** (**Don't** use FMOD Studio 2.\*, as it is incompatible with Celeste and will break projects made in 1.\*. Any version between **1.10.\*** and **1.10.20** will work, but versions older than **1.10.20** will be missing some features. Also note that despite them being labeled as `unsupported` **you can still download older versions, and they should still work fine for you**.). You will find it on the [FMOD downloads page :link:](https://www.fmod.com/download) (you need to create an account, but the program is free).
- The Celeste FMOD project: you will also find it on the [FMOD downloads page :link:](https://www.fmod.com/download), in the Learning Resources section. It is recommended to get the version with DLC content. **Make sure to read the [EULA :link:](https://www.fmod.com/docs/2.02/studio/appendix-a-celeste.html#license).**

_FMOD Studio is compatible with WINE._

> [!IMPORTANT]
> **Don't modify and share modified music, sfx, ui and master banks.**

If you have any further questions regarding audio mods, ask for help in the #modding_help channel on the Discord server.

## Audio Compression Options
This is a optional trivial setup that will reduce your filesizes for all future banks significantly.

1. Open the Celeste FMOD project in FMOD Studio: `fmodstudio20000celeste-project/FMOD Studio Celeste Project/celeste_audio.fspro`.
2. On the dropdown at the top, select Edit > Preferences.
3. Click on Build, then on Desktop in the "Project Platform" section.
4. Scroll down until you can see the "Quality" parameter. This should be at 80 by default, but changing it to 50 will reduce filesizes significantly.
![Build Preferences](https://github.com/EverestAPI/Resources/assets/52103563/84695a98-8024-4589-8482-b3fefcb55f05)

## Creating Banks

Here is a step-by-step guide to create a bank with music you have as sound files:

1. Open the Celeste FMOD project in FMOD Studio: `fmodstudio20000celeste-project/FMOD Studio Celeste Project/celeste_audio.fspro`.
2. On the left panel, switch to the Banks tab, and create a new bank for your mod. You need 1 bank per mod: if you have multiple tracks for the same mod, you can fit them all in one bank. Name it, for example, `yournickname_mapname`.

![](https://github.com/EverestAPI/Resources/assets/52103563/e9d527ac-7204-4894-bc0f-b9c447462510)

3. Select File > Import Audio Files... then browse to your song. This brings up a new "Audio Bin" window. You'll want to right click on your song, then select "Create New Event":

![image](https://github.com/EverestAPI/Resources/assets/52103563/0068b473-08cf-43dc-a33b-1fd0aa8683de)

Choose "2D Event", hit Create, then close the Audio Bin window.

4. On the left panel, switch to the Events tab: you'll find your song there. Drag it into a directory with your nickname and rename it so that the name doesn't contain symbols / spaces / etc.

5. Assign your song/sound to your bank:

![assign to bank](https://github.com/user-attachments/assets/6d2e93ef-2ebc-4f7d-bdc7-e6655c5f8e15)


6. Re-route your new event to the right bus:

    - Open the mixer routing window.  
    

    <img width="325" height="465" alt="image" src="https://github.com/user-attachments/assets/fcdebbc3-6e9f-4974-a17e-3e4b10bb23d8" />
    

    - Drag your new event into music/tunes/mains. This is how Celeste is able to adjust the music volume in the in-game settings. New events are unsorted and can be found at the bottom of the list in the mixer routing window. 
    

    <img width="388" height="594" alt="image" src="https://github.com/user-attachments/assets/e8aaf8f5-3c96-45ef-a4ef-85a8f58dc588" />
    

    - You can now close the mixer routing window.

7. Add the fade parameter to your music:

    - Add the shared fade parameter by clicking the (+) tab.  
    ![](https://github.com/EverestAPI/Resources/assets/52103563/a39bf6f6-ed16-4223-852f-35ea3227e6b8)

    - Add automation to the master volume in the fade parameter tab.  
    ![](https://github.com/EverestAPI/Resources/assets/52103563/d232d2e5-ac6e-4a8d-a105-90eed63a334d)

    - Add two points at the 2 edges of the graph: -∞ dB to 0.00 dB  
    ![](https://github.com/EverestAPI/Resources/assets/52103563/7a475bd2-6273-4bc7-95be-a7e0634da1fb)

    - You now have a "fade" cursor on top of the screen, adjusting now will control the music volume. This is what music fade triggers use to adjust the music volume as well.
    ![](https://github.com/EverestAPI/Resources/assets/52103563/f837e09f-2a32-4be9-88e8-3d08c8dca6f4)

8. Make your music loop:

    - Switch back to the Timeline tab, then right click the black logic track above your audio track, and select "Add Loop Region". 
    ![](https://github.com/EverestAPI/Resources/assets/52103563/22a6fd42-7f88-435b-bfcc-20fa8cbbe29e)

    - Extend the loop region to however you see fit.
    - It can be helpful to add a Tempo Marker so that the handles on the loop region will snap to the beats of the music. To create a Tempo Marker, right click the logic track area, and select "Add Tempo Marker". Adjust the tempo and time signature to match the song, and adjust its position to align with the beat of the song (if needed). If you don't know the tempo of the song, you can use the "tap tempo" feature found on many online metronomes such as https://www.musicca.com/metronome to find it.

    ![](https://github.com/EverestAPI/Resources/assets/52103563/f6598eb4-d58f-46d4-a5ef-c5d6234e289c)

    - Press alt to move it with more precision. And to zoom in, drag the zoom bar which is under where you would place your audio.

9. Right-click your bank and press Build. When this is done, you will find your bank in `fmodstudio20000celeste-project/FMOD Studio Celeste Project/Build/Desktop`. 
   - Take **only** the .bank file that has the name of the bank you created earlier, for example `yournickname_mapname.bank` (**don't** take Master Bank.bank and other ones, those are the vanilla banks) and copy it to your mod's folder, in `Mods/yourmod/Audio`.

10. **Generate the GUIDs.txt**:

![](https://github.com/EverestAPI/Resources/assets/52103563/03780838-c3b7-4bc8-b62d-f6766ccd44e7)



Once generated, you'll find it in `fmodstudio20000celeste-project/FMOD Studio Celeste Project/Build/GUIDs.txt`. Copy it to your mod's folder, in `Mods/yourmod/Audio` and rename it to `yourbankname.guids.txt`:

![bank in folder example](https://github.com/user-attachments/assets/853e763f-6e7b-4e38-8aa8-5baf63334fd3)


11. **Once you have your files in the mod's Audio folder, it's time to implement them inside the map.**

In Lönn, you can use your music by typing its event name manually. For example, if you have this in the Events tab:

![event field example in fmod](https://github.com/user-attachments/assets/eb18748e-7e0b-490f-a5d0-40baf972fff9)


You can use this in Lönn:

![event field example](https://github.com/user-attachments/assets/97c7f017-44d7-4c75-b240-aa1ebe0709cf)

Note: If you have a premade bank file from someone else, the event path should also come with it in some form.

Once you have the event path, type the path manually.

It does not appear in the dropdown. That's normal!


## Custom Sounds

The procedure to add custom **sounds** is similar to this, but sounds need to be redirected to another bus and you can skip the "make it loop" and "add a fade parameter" steps. For _gameplay_ sounds, use the `gameplay_sfx/game/general/yes_pause` bus. And for _ambience_ sounds, use the `gameplay_sfx/ambience` bus.

## Overwriting Vanilla Events

If you would like to overwrite vanilla music/sounds, e.g. for use in a global skinmod:

1. Go to the Event in the FMOD sidebar that you'd like to replace, right click on the Event name and select *Move into New Folder* (you can Ctrl+Click multiple events if they are in the same folder to save time). You can name the resulting folder in any way you like, but something like "vanilla backup" will help keep your project easier to understand for future reference.

<img src="https://github.com/EverestAPI/Resources/assets/52103563/5d26fe9e-9073-4525-a13a-2de40c5760fb" width="30%"> 

2. Right click the Event in that new folder you just created, select *Copy*, then paste into the exact same location that the Event was in originally. **This is the most important part - the Event path must remain exactly the same in order for it to be overriden and your changes to appear in-game.** So in my example, I've pasted the event ``dash_red_left`` back under the folder path ``char/madeline``:

<img src="https://github.com/EverestAPI/Resources/assets/52103563/60bc6667-fea2-4cd0-82cc-8e1b0466c47d" width="35%">

3. Right click the newly pasted Event, select *Assign to Bank* and select the bank for your mod (see Step 2 of the above tutorial for creating new banks). This means you will not redistribute the entirety of the vanilla banks with your mod, which is probably violating some copyright laws and will save you from including well over 100mb of unnecessary data in your mod. 

<img src="https://github.com/EverestAPI/Resources/assets/52103563/76f29c01-0579-4328-9363-f0252be93cfd" width="50%">

4. You are now free to make whatever edits you like to the audio in this new Event. Once you're finished, follow Steps 9 and 10 above to build your mod's bank, export the GUIDs and add them to the Audio folder in your mod. If your mod is loaded by Everest and no other loaded mod tries to overwrite the same Event, you should now hear the changes in audio.

> [!WARNING]
> This process is only viable as of Everest version 3014, so be sure to set this as the minimum required version to install your mod in your everest.yaml. On versions below this, if two separate mods try to overwrite the same event, the game will crash.