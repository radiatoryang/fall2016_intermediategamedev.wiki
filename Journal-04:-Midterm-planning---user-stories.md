# write 2+ user stories for your game, and break the story down into development tasks

TEMPLATE: "As the Player, I want to ________ in the game."

EXAMPLES:

"As the user, I want to be able to change my password"
- implement database interface for storing passwords
- prototype the webpage and buttons for changing passwords
- edit help documentation to tell users where to change their password

"As a player, I'd want to be able to know which doors are openable"
- finish prototyping our door system
- we need concept artists to draw 5 variations of doors
- design team needs to finish writing the door specification

"As a player, I want to pick up some pasta."
- how do we know what player is looking at? need HUD element or crosshair?
- let player click to "pick up" a nearby object (parent the pasta to the player?)
- need pickup / dropping sounds?
- how does player drop the pasta?
- tune pasta dropping physics values

***
add your stories below here
***
Spencer:

"As a player, I want to drive a car down a road."
- Create scripts to make each wheel rotate and turn with button presses
- Move whole car forward, have velocity decrease over time instead of immediate stop
- Don't allow the car to go off the road
- Make a road

"As a player, I want to be able to see and advance dialogue, no matter what the scene."
- Make text UI that appears in the right place
- Create Textbox in Illustrator
- Make text advance by button press

"As a player, I want to be able to turn on the radio and have different songs play every time."
- Make radio object that lights up by button press
- Create list of songs that randomly shuffle


***

Mike:

“As the player, I want to have accurate controls that are accurate, but not overwhelmingly.”
- Restrict mouse movement to two dimensions (x, y axis, even though the game will be presented in a three dimensional space)
- Present the shot mostly straight on (Wes Anderson), so that the cursor avatar moves naturally along an XY plane, to avoid confusion.
- Try showing the action at a slight angle to not lose dimensionality.
- Left Mouse Button is the only button control

"As a player, I want to pick up and move around the terrarium ingrediants."
- Give the player an object to represent their cursor. A hand is too complicated to rig and animate - make tweezers.
- LMB to pick up objects. LMB again to drop. (Test to see if holding is holding down the LMB and letting go is more satisfying.)
- Test need pickup / dropping sounds
- Play with and tune the gravity scale to see what is most responsive and best suited to the game’s pace.

“As the player, I want to have some overarching goal within the game.”
- Give the player a checklist of basic actions that need to be taken to grow a terrarium, and all the ingredients readily available 
- Don’t tell what the proper proportions and are (ie how much water should you put in? Underwater, it dries up, overwater, it drowns)
- Create a trial and error mechanic where player must watch and see their terrariums’ growths play out when he or she inserts the ingredients and closes the lid.
- Affirm that the terrarium survives at the end of the growing phase - maybe flowers grow from it?

"As a player, I want to see my creations after I finish terrariums."
- Record the most recent terrariums as existing game objects in the scene. (To avoid having too many and bogging down WebGL, what about just saving the past ten in an array?)
- Model and texture shelf for all the completed terrariums.
- How will the player get from the game screen to the viewing screen for the terrariums? Mouse over to it organically? Or click a menu button, or press a key?

***
Kenrick:

"As a player, I want to have my stats improve after a successful run."
* Detect whether or not fatigue was activated in that stage
* Communicate to player that stats have improved if run was successful (probably through a HUD of some sort)
* Use playerprefs to translate fatigue detection across multiple scenes and adjust stats accordingly 

"As a player, I want there to be a tactile and immediate difference between run speeds."
* Have a jogging track with varied textures or a striped line to show change in distance.
* Implement varied HUD bob depending on run speed
* (stretch) parallax background to show relative distance.

"As a player, I want the mechanics and objective of the game to be clear to me"
* Text prompts at start of first stage to explain premise (trying to train for a long distance run)
* HUD to display values like stamina and fatigue recovery
* Text prompt for win (and maybe fail?) condition.

***
Jack :

- “I want to feel like I’m actually interacting with the environment”
     - Add invisible triggers in front of the materials
          -  Text that pops up, eg. “Press “LMB” to pick up”
          - Sound effect when an item is picked up
          - Invisible “dummy” that’s already parented to the camera gets unhidden, as if you’re holding it
          - Only allow 1 item to be picked up at a time
     - Invisible trigger in front of the pan
          - “LMB to add ingredient”
          - Invisible ‘dummy’ that’s hiding above the camera will fall into the pan
          - Sound effect
          - Code needs to remember what has been added

- “I want my choices to feel like they matter”
     - Text that tells the player what they’re trying to make, eg. “Pasta”
     - Create different outcomes depending on the materials that were used
     - Out of 6 materials, the recipe uses 4.
          - If the player uses all 4 correctly, the result is good
          - If 2-3, the result is average
          - If below 2, the result is bad
          - If the player does not select anything correctly, it is a completely failure
          - If the player puts in more than 4 ingredients, it overflows
     - Custom models and sound effects for each of the results
     - Text that gives the player a rating and some comments afterwards

***

June: 

"As a player, I want to have a sense of good control over my character despite being limited."  

-Have a color overlay to display when player input it possible once more, and have it switch between two colors to indicate the status of movement  

-Make sure speeds of player, obstacles and walls are fairly distributed and not too large/small so that that the player does not have to wait a long amount of time before being able to do something again  

-Model everything so that direction of player in relation to everything else is clear, at least visually.  


"As a player, I want to know the goal of the game intuitively and what to do."    


-Make it clear where 'start' and 'end' is, along with knowing how much progress/laps you've done (probably a HUD element involving a bar that fills up or tally marks, etc.)  

-Visual indicator of a successful lap, along with positive sound effect that indicates you've done something right  

-Make sure powerup/collectible (idk exactly what yet) is distinguishable from obstacles and looks desirable  


"As a player, I want what I'm playing to look and play closely to what it's simulating."  

-Make sure friction and movement feel natural and not over/undertuned.   

-Use right colors, models, visual and audio cues so player knows immediately what kind of situation the player character is in.   

* As the player I want the game to feel comically tedious
-Have the player only have to walk between two key checkpoints
-Put a lot of space/obstacles between the checkpoints
-Have the input for picking up/putting down an object be the same. Have this process be repeated many times
* As the player I want to feel rushed/panicked 
-Lower the friction of the floor to have the player slide around more haphazardly
-Have other characters have high bounciness properties for when they bump into them
-Implement a multitude of random dialogue strings that are accessed each time the player completes a task 
-Speed up music and use cheesy sound effects to maintain the slapstick 
* As the player I want to see how close I am to completing the game
-Implement a system that displays your current score in relation to how many correct donuts you put in the box
-Have the score decrease when the player makes a mistake
-Tie the player’s score to the amount of tips they receive?
-Create dialogue strings for when the player messes up

***
Max:

"As a player, I want to observe the objects around me"
* create an "observable" prefab
* create a text UI for reading out "observations," does this UI need a text box?
* create a script for each "observable" with a single public string variable
* have the player raycast extract a string variable from the "observable" and display it on text UI (should time in the game stop? can I still move around? does the text stay on-screen until I press another button?)

"As a player, I want to interact with NPCs"
* create a NPC prefab
* create a text UI for NPCs, create interface which allows players to select yes/no re: waking individuals up
* create an NPC script which features a descriptive string variable as well as an "asleep/awake" boolean
* should a string describe an NPC before the player wakes them up?
* have the player raycast detect and interact with NPC prefab, extracting information and displaying it on-screen
* how does the player navigate NPC UI, decide to wake up or not wake up their family member?

"As a player, I want to "pick up" and "use" items"
* distinguish "pick ups" from "observables" (color? lighting? on-screen prompt?)
* create an "inventory" UI object (will this always be displayed on the screen, is it a drop down overlaying the screen?)
* create a "pick up" prefab, with script outlining public variables (such as description, what it "unlocks", anything else?)
* have player raycast identify, extract from, and destroy "pick up"
* how do I store information regarding a "picked up" item and the inventory? (public array, series of pre-determined variables, etc.)
* how does the player navigate the menu and select these items from the inventory?

***
Aleksei:

“As the player, I want to interact with a variety of objects in the game”
* Implement a raycast and see if it collides with an object
* Press a button to then interact with the specific object
* Have a text box appear describing the object.
* Player can navigate through the text.

“As the player, I want to move some objects around in the game”
* Prototype the ability for player to click on an object and thus “pick it up”
* Have that object stay in front of the player as they are moving around
* Have the object drop to the floor when the player clicks again
* Prototype having the carried objects be interactable with other objects in the scene.

“As the player, I want to be able to move around the world in first person, while also being able to jump in the game”
* Prototype the player movement in the game
* Have the camera be able to look up and down while also being locked between set angles.
* Figure out how jumping would work using recasting.
* Prototype player’s movement going up and down stairs (or on a surface that is not flat)

“As the user I want my objectives and progression to be clearly presented in the game.”
* Prototype a clear UI with all the player objectives.
* Have that UI update when specific objectives are complete.

***

Rahul:

"As the player, I want to be able to move around with wasd and look around with the mouse"
- Have the camera parented to the player.
- Make the player rotate with the mouse, which will rotate the camera in turn.
- Use the character controller to make the player move around with WASD.

"As the player, I want to be able to move to different nodes and the fabilous QTEs you've made for me oh great game developer"
- Have a canvas with a slider
- Make the slider move up when ever the player presses the space bar.
- Have the slider move down at a certain speed (frame independent).
- Create the nodes with a trigger collider bigger than the node itself.
- Have a script on the nodes that will enable the QTE canvas and pass a difficulty value to the Game Manager.
- Make the QTEs go away when the player reaches high enough.

***

Charles:

#As the player, I want to be able to hit and defeat the enemy.
	-Need to create an enemy character model, with RigidBody
	-Need to use Canvas Images to create the appearance of player fist
	-Need to use a gameObject/collider to represent the fist in 3-d space
	-Need to program a health counter for the enemy

#As the player, I want to be able to take the enemy knife.
	-Need to create knife model
	-Need more images to represent the knife in FPS view
	-Need to crate conditions for the Knife power-up
	-Need additional enemies to use it on

#As the player, I want mouselook and movement to feel natural
	-Need to lock Camera-Y to avoid spinning over backwards/forwards
	-Need to create jump ability
	-Need to tune motion and friction to feel natural
	-Need the player to stop quickly, but not immediately
	-Need to player to get thrown back when hit

***
Justin: 

“As a player, I want to be able to do things when I talk to Grandma.” 

-	Add different tasks during the phone call with Grandma 
-	Change the speed or tasks as the phone call with Grandma gets more serious 
-	Add a lot of interactive items 

“As a player, I want to be able to feel the sadness my character feels.” 

-	Match dialogue with gameplay 
-	Gameplay should feel more restricted to help the feeling of a change in emotion 
-	Research how games connect to players on an emotional level and try to implement these into your mechanic

“As a player, I want the goal of the game to be easy to identify.” 

-	Make the game short and sweet
-	If the game becomes too complex somehow, it will mess with the message of the game
-	Simple level design to help realize the object of the game 

“As a player, I want moving around to feel natural.” 

-	Mess around with movement and sensitivity values to improve movement 
-	Allow players to move around using the mouse and WASD 

***

Evan

"As a player I want to feel in control."
- Fine tune movement, jumping, etc. to feel as natural as possible.
- Find a sweet spot for player speed.

"As a player I want to feel challenged in a fair way."
- Balance the difficulty of the maze/obstacle course to be challenging, but not to a frustrating degree.
- Create a difficulty curve, starting easier and growing harder as the game progresses.

"As a player I want to be kept invested."
- Keep the game short enough that it doesn't wear out its welcome.
- Switch things up regularly; don't spend too long on any one challenge.

***

Braden

"As a player, I want to choose which floor in Bobst to go to"
- Model the Library atrium so the player can see how many floors there  are to choose from
- Make an elevator with selectable buttons for each floor so the player can take the elevator to any floor

"As a player, I want to find a seat so I can do my homework"
- Model chairs and tables, and place some on the floor the player chooses.
- Make some spots at the table be covered with other people's stuff.
- Make one table empty but have no chairs

"As a player, I want to have the courage to ask someone if I can borrow a chair from their table"
- Make a collectible power-up that gives the player the courage they need to ask this hard-hitting question

***
Loren
<p>1. As the player, I want to move around the gamescape.
<ul>
<li>A player avatar for reference when movement.</li>
<li>Move the avatar with WASD</li>
<li>Seeing movement happen</li>
<li>Control over the X and Y axis of the camera with the mouse</li>
<li>The Camera to stay with player</li>
</ul>
</p>
<p>2. As the player, I want to jump.
<ul> 
<li>I want smooth ascent and descent, no teleporting up and dropping down.</li>
<li>I want the camera to be helpful when jumping, either it moving or not depending on feedback.</li>
<li>No infinite jumping. Can only jump from the ground.</li>
</ul>
</p>

Varsha



as the player, I want to hide from enemies
- make sure enemy sightlines are clearly defined
- provide objects to hide behind
- make a crouch movement?

as the player, I want to know what stage of the game i'm in
- have a clock on the wall, survive for __ long until morning
- have environmental cues, like windows
- have difficulty progression in the game ex, enemies get faster

as the player, I want cues to enemies approaching
- use sound? make noise louder as roomba approaches player
- have the roombas equipped with flashing lights
- use the stealth mechanism, have the field of view be a spotlight


