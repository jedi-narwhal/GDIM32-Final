# GDIM32-Final
## Link to final game:
[PLay our game here in itch!!](https://milla-l.itch.io/gdim-32-final)
## Check-In
### Team Devlog
The inclusion of the vector math technique we used was raycasting. This is when a vector math technique projects an invisible line defined by an origin point and a direction into a 3D scene to test for intersections with geometry. Raycasting lets the player click on 3D objects to pick them up. When the left mouse button is pressed, ScreenPointToRay converts the 2D mouse position into a 3D ray shooting out from the camera, and Physics. Raycast fires that ray up to 100 units to check if it hits any collider. If it does, the code checks whether the hit object has an items component, and if so, calls Pickup() on it. Essentially, the ray acts as a laser pointer from the camera through the cursor into the world, bridging 2D screen space and 3D world space so the player can interact with objects through simple mouse clicks. 
### Sonia Mangat
What I contributed
First, I setup the methods and completed the Player script (including movement). I then set the Raycast_items script so that it can click the items. I also set put the items script and the inheritance and the polymopshism for that script. The items script is the parent class. I setup the child script that inherit from items which is the Battery and key script. I also setup the bunny script which is our finite state machine. I also set up the components and scripts for the raycast and battery gameobjects.


 Break-down 
Overall, I thought the breakdown was very useful and very good reference point.I also like how I could refer back to our proposal for the system architecture part. Specifcually,the system Architecture for the code breakdown (constructing the design patterns such as finite state machines, singletons, events, MVC, etc.) Here is what I would change. First, we work more collaboratively on code. This is because I tried to implement the design patterns and people kept changing them. Next, we should flesh out the code method and systems in pseudocode before we just code stuff entirely before doing anything else. A way to solve this is to do code review at least one time a week. I also think we shouldn't have used a google doc as a progress tracker.

### Milla Lucido
What I worked on:
I worked a lot in the prefabs and materials sections to make the scene and walls work. The apartment prefab was the biggest trouble because the original materials I was going to use were not going to work so I had to redo a lot of my work when I decided that it was not worth it, but it turned out much better. I also put in the agitated and angry bool parameters in the cat’s animator. I also made the rotation animations for the cat so that it moves more like an actual security camera. I made the battery rotate slightly and increase in scale by 0.5 so that it is more noticeable to players, though that will be changed later when the objects only appear when talked to by the cat. I made the audio manager and put in all of the audios that we are using in our project. I made it so that the camera moves with the player more naturally and does not look like a fishbowl effect. I also put in a skybox at the request of an LA. 

The breakdown was very useful because I was very quickly able to take stock of what I needed to both build the scene and what audios we decided on. I was able to keep going back to it to remember exactly what we discussed in the planning to most accurately replicate what we decided as a team was good for the project. 

If I had to do this again, a Google Doc would not be my favorite choice of progress tracking. It is not the most convenient, but it is what we decided at the beginning, so we are stuck with it for now. Other than that, Discord and Messages were often used to update the other team members, and that was a good means of information passing. 

If there was something I would improve on for future project planning, it would likely be splitting up tasks more effectively. A lot of how our project made it hard to know when others were working in Unity so that we did not also work in unity so even just making a more effective and clear schedule would be a much better system. 

### Minjoo Shin
I contributed to this project’s UI system and inventory. I created all UI canvases and the inventory canvas.
UI manager
Game Start Canvas
Game Over Canvas
Crosshair (the white dot in the middle of the player’s perspective)
Dialogue Canvas
For the script, I worked on the UI (UI manager), ChecklistUI (inventory), player, battery, and key scripts. The UI manager game object manipulates the game canvases, including the game start, game over, and dialogue canvas. The UI manager opens and closes the game start screen by detecting the player’s click. The crosshair represents the middle point where the hidden cursor is located. 

Breakdown was useful in writing the scripts and creating game objects in the scene. This is because I was able to understand what I have to create and connect with visual diagrams and a simple checklist. In addition, Professor Reid’s advice (a simple breakdown of my inventory) helped me understand how to create a simple checklist UI. For example, for the inventory, I connected the icon sprites (battery and key icons) to the player’s action using a Boolean value. If the player clicks the battery, _hasBattery is set to true, which activates the inventory icon sprite, which works smoothly.

The first plan was to make an inventory, which is similar to GDIM 31’s 2D final checklist system. However, I changed the inventory UI because I thought the simple icon inventory is much easier to create and enhances player immersion more effectively. Thus, I decided to simply update the icon's sprite for clarity. For the final project, I want to implement an interactive inventory to interact with the stuffed animal in the game.



## Final Submission
### Group Devlog
The Finite State Machine comes from the timer and the stuffed animal. The stuffed animal will have three states of calm, agitated, and angry that will tie to the amount of time left in the game. When the timer is very high, the calm state will be in play, which will connect to the stuffed animal's appearance and animation. After a certain time from the timer, the stuffed animal's state will change to the agitated state, and it will make the stuffed animal appear slightly darker with a more animated appearance. When the timer is only a bit from running out, the stuffed animal will change to an angry state and trigger a wild animation with a very dark color. The Finite State Machine is used for this because it is the state in use that triggers the changes in both animation and sprite renderer for the game object attached to the stuffed animal script. To explain, in UpdateState(), you set the parameters for the state to be updated based on the state provided in the enum through the member variable. In RunState(), depending on the state which state it is in, they will run the state and tell you what animation to play based on the state.


The singleton pattern will be used to manage events and coordinate various classes. Singleton allows us to manage code without SerializeField, which helps reduce tight coupling in the Player class. Singletons decouple multiple code paths, enhancing code readability and reducing errors from hard-coding. The singleton is the player who will invoke the event that, when the items have been picked up, will cause everything subscribed to update. For example, there are singletons in the player called Click and Endgame. Both of them are hooked up to the audio and different audio clips will play based on different events. For the UI, the player class's locator system was used to connect multiple boolean values to turn on/off the appropriate game screen. It’s useful to use serializefield to connect multiple game objects to the class, but it's difficult to manipulate them together. Thus, I used the singleton design pattern to lessen redundant code that might cause errors later. For example, the checklist UI class is manipulated to show the icons by using the player.Instance._hasbattery (key) boolean variable. 


Inheritance will be used to manage the item’s action. Inheritance allows us to manage multiple items that share the same methods. In our project, the items, including the key and the battery, share the same method when they are picked and used. Both of them have a PickUp() method in the class. In this method, when the item is clicked, the game object disappears so it can be added to the inventory. Thus, it’s better to use parent abstract methods, as they reduce code redundancy by allowing the same method to be implemented for two different items. 



### Sonia Mangat
I first fixed up our event and singleton issue with the items. I also made revisions on making sure the items script in terms of better designing our inheritance for that one. I also completed the audio manager script which handles 2 events from the player. I also completed the door script that manages the door opening.
### Milla Lucido
Since the Check-In, I made the dialogue trees so that the first would play without any item booleans true and the second would play after the battery boolean was true. I also added the space to interact with the cat button so that players would know how to interact with the cat. I made it so that the cat dialogue wouldn’t reset whenever space was pressed to progress the dialogue. I added a key and a door collider so that the key could be picked up and so that the door couldn’t be as glitchy. I changed the door to work on the right win screen. I changed the timer duration so that the game would be playable at a better pace and made sure that the respective items of battery and item would only become active after their dialogue sequence played.
### Minjoo Shin
I contributed to the final project after the check-in by fixing the errors with the UI system. As Milla finished programming the stuffed animal's dialogues, I created a _dialogueOver boolean variable to start the timer when the dialogue finishes. I used the player script's singleton for the timer, disabling it before the dialogue so the game won’t pause while the player investigates the whole scene. Moreover, I created the method Restart() in the UI (UI manager) script for the game-over canvas, allowing the player to restart the game by clicking anywhere on the game-over screen. To prevent the game from moving after the game-over screen, I set Time.timeScale = 0f in the GameOver() method to pause the game.


In the check-in assignment, it was more important to verify that all elements were working properly. I didn’t organize the UI system, disable dialogue boxes, or the inventory. However, for better gameplay, I used gameObject.SetActive(false) to hide unnecessary elements on the game start screen and enable them when needed. The dialogue box, timer text, and inventory boxes appeared on the game start screen, indicating they were activated when the player started and progressed through the game. I used the Awake() method to disable all unnecessary UI icons and then re-enable them. (For example, Awake() method in dialogue UI script)


The UI had a problem with the anchor because I forgot to optimize each UI icon's anchor when creating the canvas in Unity. Therefore, I aligned the anchor to the UI images and buttons so they wouldn’t look awkward across different resolutions. 

## Open-Source Assets
- [Wasteland Cabin Assets](https://assetstore.unity.com/packages/3d/environments/urban/wasteland-cabin-94865) - House Sprites
- [Stuffed Animal Asset](https://assetstore.unity.com/packages/3d/characters/animals/little-friends-cartoon-animals-lite-262505) - Stuffed Cat Sprites
- [Camera Asset](https://assetstore.unity.com/packages/3d/props/surveillance-camera-264577) - Camera Sprite
- [Horror Puzzle Assets](https://assetstore.unity.com/packages/3d/props/retro-psx-horror-puzzle-item-pack-icon-lowpoly-250188) - Battery Sprites
- [Simple Keys](https://assetstore.unity.com/packages/3d/props/tools/simple-keys-231162) - House Key
- [Dreamcore Music](https://assetstore.unity.com/packages/audio/music/dreamcore-music-355604) - Background Music
- [Door Sounds](http://assetstore.unity.com/packages/audio/sound-fx/foley/door-cabinets-lockers-free-257610) - Door Sound Effects
- [Casual SFX Pack](https://assetstore.unity.com/packages/audio/sound-fx/free-casual-game-sfx-pack-54116) - Pick Up Sound
- [Ash Valley Cybernetics](https://assetstore.unity.com/packages/audio/sound-fx/ash-valley-cybernetics-lite-108327#content) - Fail Alarm Sound
- [Flaticon key icon](https://www.flaticon.com/free-icon/key_807292?term=key&page=1&position=1&origin=search&related_id=807292) - Key icon (inventory)
- [Flaticon battery icon](https://www.flaticon.com/free-icon/full-battery_88067?term=battery&page=1&position=82&origin=search&related_id=88067) - Battery icon (inventory)
- [Yughues Free Architectural Materials](https://assetstore.unity.com/packages/2d/textures-materials/yughues-free-architectural-materials-13234) - Floor, Tile, and ceiling materials
- [AllSky Free - 10 Sky / Skybox Set](https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014) - Skybox
- [MY Real Materials Free](https://assetstore.unity.com/packages/2d/textures-materials/my-real-materials-free-202253) - Wall Material
