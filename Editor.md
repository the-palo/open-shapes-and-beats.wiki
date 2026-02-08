# Getting Started
Welcome to the OS&B Editor!

**NOTE: The OS&B Editor as of 8 Feb, 2026 is broken in resolutions other than 1920x1080. It's recommended to go into Settings and change your game resolution to 1080p if you're gonna be using the editor.**

All the Editor positions are screen positions. The max X position, for example, is 1280, and the max Y position is 720. (720p!)

Every time-related field is in milliseconds (ms), so 1000ms is 1 second.

# The Timeline
The Editor consists of a timeline with layers and buttons.
<img alt="image" src="https://github.com/user-attachments/assets/02a38761-45b9-4ff1-ae2f-6f898ae8de8e" />

Let's start with the buttons on top.

<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/54e739b4-1e3e-4863-96ed-2b76be6c6862" />

**Play Button** - Click it to toggle playback.


<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/2e93b669-915a-425e-b911-1a02db0530f4" />

**Record Button** - This does the same thing as the Play button, but you can press the keys you've binded to add objects to a timeline. (See: Layers and Objects)


<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/185176ad-83eb-4677-acfb-e41e138e4f16" />

**Scrub to Start** - Click it to move your playhead to the start of the song.


<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/1c174284-974e-44aa-8d08-470ab3c30526" />

**Spawn Player** - Click it to spawn the player in the editor. (Cannot take damage!) It's controlled the same way as normal gameplay!


<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/bcdf84b7-45fe-4740-8eb7-ea1303b80105" />

**Delete Player** - Click it to remove the player from the editor (if it's spawned).


<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/27fbe371-560f-4ba5-ae60-1b7760d07cfe" />

**Timeline Visibility** - Click this to make the timeline invisible or visible. (Useful for recording or previewing levels)


***

Create a new layer in the timeline by pressing the **Add Layer** button.
(See: Layers and Objects)

### The Other Top Buttons
These are mostly self explanatory, but I'll still explain anyway.

- **Export Level** - Exports your level to be imported into OS&B (in gameplay)! **.osb editor files cannot be imported ingame. Use .obz files to import ingame. Only .osb files can be loaded in the editor.**
- **Change Song** - Changes your level song to a music file. (You may need to do this every level load!)
- **New Level** - Creates a new level.
- **Save As...** - Saves your level as a new file.
- **Save Level** - Saves your level.
- **X** - Return to main menu.

***

# Layers and Objects
Each layer contains multiple objects that appear ingame.

Unlike other Editors, OS&B objects can only be created using recording.

## Putting Objects in the Timeline
First, you need to set the object you wanna record!

Right-click the "OBJ" button and select your object.
To modify the object settings before recording, left-click the "OBJ" button and change the object parameters.
**(The "Time" field is automatically set when recording!)**

Then, click the "Bind Key" button and press any key you want to record the object with. (You can have multiple layers binded to one key!)

Afterwards, press the Record button and press your key whenever you want your object to appear.

Once an object is put in the timeline, you can modify it after the fact by clicking it and changing its individual parameters.
You can drag an object along the timeline to move its time position, and you can drag its ends to change the Warning and Duration of the object.
And, to delete an object from the timeline, you right-click it.

## Layer Settings
Apart from the OBJ and Bind Key buttons, there's another button named "Clear". What it does is remove all the objects from the layer.

(More layer settings are coming soon! (maybe))

## Object Parameters
You're probably thinking: _"Oh no... Object parameters has its OWN SECTION!??!? How complicated is this!?"_

Depending on how you've looked at this, you either already know its complicated (judging by the past 506 paragraphs), or you're a past Premiere user and already know the pain.

Each field can be either:
- Text
- Number
- or an Expression

Text and Numbers are self-explanatory. Expressions are simply equations you create (into a number field) that get calculated in realtime, eg. `(56*42)-4`.

For random values, you can enter `rand|(MIN)|(MAX)` into a number field. So, for example, a random number between 0 and 1280 would be `rand|0|1280`.

### Enemy Groups
Enemy Groups are a special type of object that spawn different types of objects.

You set which object you want to clone with the EG by changing the Enemy field to EXACTLY the name of the enemy (can be seen in the OBJ right-click menu).

You set the amount of times you want the object to get cloned by changing the Amount parameter.

When you set a new enemy, multiple new parameters are created with the ENEMY_ prefix.
Modify these parameters to change how the clones behave.
(The "ENEMY_Time" parameter is relative to the parent Enemy Group!)

In the ENEMY_ fields, a new variable is exposed to expressions! `[i]`
[i] stands for "index", which is the number the cloned enemy is.
So, for example, if you set the ENEMY_Time parameter to `[i]*1000`, the first enemy that gets spawned will spawn immediately, the second enemy will spawn 1000ms later, the third enemy 2000ms later, and so on.