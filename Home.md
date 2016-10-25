## NYU GAME CENTER HELP DESK
- outside of class, the department staffs an ART DESK and a CODE DESK to help you with projects... see schedule here http://gcinfo.tumblr.com/helpdesks

### RESOURCES:
- this [Unity Cheat Sheet](http://radiatoryang.github.io/unity-cheat-sheet/) talks about the 3 most common things you'll be doing in Unity C# code
- [Unity's free tutorials are actually not bad](https://unity3d.com/learn/tutorials) if you have no dev experience
- [Catlike Coding](http://catlikecoding.com/unity/tutorials/) is probably the best free Unity tutorial site ever, and especially recommended for people with prior dev experience

### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire folder that Unity produces..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public")

***
HOMEWORK GOES BELOW HERE
***

# midterm deliverable: due Tuesday Oct 25th
- WebGL player (publicly accessible)
- GitHub repo
- "public release": share to social media, send it to friends / family, maybe even make Frank Lantz play it
- 3 paragraph writeup: (1) description of your game, (2) development story / log / process, (3) how your public debut playtest went

***
Rahul:
* https://rahuljoshi.itch.io/midterm-final?secret=xMX3VUwMJvVz5uO2XpNw7nuew
* https://github.com/RahulJoshi1997/Week-4to7-MidTerm

Writeup:

My game goes through my life and my moving from place to place. The player goes from one event to another. Each makes a QTE and a dialogue pop up. The player must press space fast enough to make the QTE reach the end. When they beat a QTE, the event’s props (the people and the environment) will go down and the next event’s props will pop up. Eventually the player reaches the end screen from where they can restart.

The first thing I had in the game was the movement and the QTEs. The game then was about communication, but there was no hint of that (there weren’t even people to serve as the event triggers. I just had cubes). So that was confusing and a bit crap. I also learned that even after telling people the game was about communication, it didn’t feel like it. The QTE’s physical effort didn’t translate well into communicational effort. So I took into consideration what Max had said, that the QTE felt like you were swallowing something down, accepting bad news. So I made it about moving on with life. Also, I was thinking of having the environment be more literal as a map. So you go from your home to school to whatever. But that would be a lot of time and effort so I then just had people of varying heights with some object behind them to contextualize the location. After another round of play testing, I made the triggers go down and disappear instead of popping out of existence, which was jarring. My last decision was a tough one. I could customize the little text above the QTE slider so it’s specific to each location and I could add scenes to explain some elements like the radiator behind my family. I did add the customized QTE text, but it didn’t feel right. I had Max play it for me a and he said he liked the previous string better, and I did too. The contextualized text did make the communication a lot clearer as to what the QTE meant since “Go on with life” didn’t fit right with all situations. But I think the game feels more genuine to my experiences when it is just go on with life. I really like the moment when the passive message takes on a different meaning when you’re leaving India and have the “…” in the top dialogue box. In the end, I don’t think I want my feelings really externalized properly. I was a kid then and I really only dealt with this in my mind. And the kind of vagueness “Go on with life” fits too, since I’m still not sure how to feel about a lot of this. All I know is I felt different things at different times. So I want the player to feel different things internally and just keep that in their head, never really externalizing it, just going through life. So I changed back to the original text and never added the contextualization scenes because I liked the vagueness. I didn’t want everything to be concrete. Which I guess is bad game-design wise but it feels like the right thing to do.

For my public release, I had my roommate, Aman, and my Creative Writing teacher play the game. Aman said he liked the story and the resistance of the QTE at specific points quite powerful. He liked how the QTEs helped communicate how, going back to India, I found the place entirely unfamiliar. He also liked the visual distinction of the sea and land where you travel to separate islands. He did have some problems in the beginning, as he was not made aware of the movement and looking aspect. Thus he was a bit hesitant to go to the different people at first. But he realized after the second QTE. He also noted, although he didn't see it exactly as a negative, that my use of the specific name made it difficult for him to embody the character. My teacher emailed me what he thought of the game, as I had emailed him the link to my game via email with the request to send me his thoughts. He said:

"I’m very impressed! 

Your central mechanic of increasing or decreasing difficulty based upon the dialogue presented is incredibly clever, and a really organic and sensible way to convey to the player the emotional state of the protagonist. Certain encounters were more or less difficult than expected, and that created a kind of revealing shock that really took me by surprise a few times. I’m a really big fan of this idea, and I think it could even carry a longer game.

Your choice of sparse dialogue was also really smart (you have a few typos in there but nothing too major) since it allows us to linger on the idea as a single point of data and not just a flood of information that we have to interpret. Too much extrapolation would have hindered it. Here is the situation. Get on with it. Smart, and effective.

If I have any criticism, it’s that the ending, while evocative and emotional, is just the slightest bit too sudden. If you had a way to fade to white or something before throwing the words up that would be great, although it is a nice emotional punch to have it end on such a seemingly innocuous statement coupled with a very difficult QTE, showing us how the small statements are causing the most impact.

Great job, and thanks for sharing."
***

Jack:
* https://syndesu.itch.io/learn-to-cook
* https://github.com/JakofAllSpaydes/MidTerm2016

Writeup:

*	Description

Keep your parents at bay (and away from your apartment) by proving to them that you know how to cook! Move around with WASD, and interact with your ingredients with [SPACE]. Adding the right combination serves a delicious meal that reassures them of your maturity, but one wrong move and they might stick around for longer than you hoped for. A cute and simple game about growing up, learning to do new things, and keeping parental figures satisfied. 


*	Development Story/Log/Process

During the first week, I was mostly stuck on figuring out a solid idea. I didn’t want to do something that was unnecessarily complicated, but I also didn’t want to commit to something simple and uninspired. In these few months since moving into an apartment, I’ve had to spend countless hours buying, preparing then cooking food. It’s certainly a huge step from living with my parents, and an experience that I find both tiring and fascinating. During the first week, I was mostly prototyping the basic movement and controls of a first person game, things like walking and using a mouse to rotate the camera. I blocked in the basic “map”, which really is just a simple rectangular shape that represents a kitchen. In the following weeks, I worked on implementing the core mechanic, which in this case, is picking up / dropping materials and creating a final result based on the player’s selections. Instead of manipulating one concrete version of the game object, I chose to hide many ‘ghosts’, invisible objects that are parented to the camera, tables, etc. This way, I only need to hide/unhide the corresponding objects when I pick up / drop materials. After I was finished with most of the code, I began working in Maya to model out and paint all of the 3d objects. Replacing all the templates with the final Maya version turned out to be slightly annoying, as I had 3 version of each objects scattered around the map, but it wasn’t too difficult. The final step was to build the game and optimize it for webGL. Everything went rather smoothly until I realized that when I uploaded the game to itch.io, the cursor would not register when it went past the game window. This felt like a huge problem, especially when a huge part of my game was to look around and find all the proper ingredients. I finally found a fix by locking and hiding the mouse cursor, so that it does not move past the window when you are playing the game. Overall, this proved to be a very interesting experience, as I had never really worked with 3D, so having to make and paint different objects helped me better understand the capabilities of both Maya and Unity. 


*	How public debut went

I asked my girlfriend (who is not in the Game Center) to playtest it, and while she thought it was a ‘cute’ game, her criticism was that the mouse sensitivity is too low. I also sent the game to a few of my friends outside of NYU, and they found it to be simple and charming, but I found that most of them did not realize that there were actually 3 endings as opposed to 2. I suppose the ‘neutral’ ending is rather ambiguous, and most people will learn to simply exclude the watermelon ingredient, leading into the ‘good’ ending. When I visit my parents, I will show this game to them, but since they are not very fluent in English or technology, I wanted to be there to help them with controls so it does not feel frustrating. 

***

Kenrick:
* https://github.com/tsekenrick/midtermProject
* https://haemofeliac.itch.io/midterm-project

Writeup:

My game is a representation of my training process for a sprint. The inspiration for this came from having a particularly rigorous PE teacher, who was far more stringent about our per-term physical evaluations than any other teacher in the department. As a result of those traumatic years in his class, I wanted to create a simulation of training for the sprint test where I could feel my progress in a more palpable way, unlike my comparatively futile experience in the actual class.

The process of creating this game was both educational and arduous, as it is the first “full” game I’ve ever made in 3D. Adding to the challenge was my insistence on making it a first person game, which I felt would help create a more immersive experience. Initially, I wanted the mouse look to have a full range of motion, but I found that allowing y-axis mouse movement was challenging because it had to lock it to roughly 180 degrees, since a real human obviously can’t rotate their head to see behind them. Not only that, but adding this feature really wouldn’t meaningfully impact the game, and might confuse the players, since it’s a feature that doesn’t need to exist. An almost identical situation came up for jumping – I wanted it in the game, but it was hard to implement well and ultimately unnecessary. For the most part, coding the mechanics for the game went without issue, though the most significant road block was trying to get the game to store memory for whether the player was fatigued in a previous stage, and increase stamina and recover stats accordingly. The greatest challenge in my development process was actually making the art assets, since artistic endeavors really are not my strong suit. It took me many hours in Maya to make the track and spectator models, and placing the spectators on the track (in increasing amounts per day) was incredibly laborious. If I had more time, I would have liked to turn the stamina display into a bar, which is a more intuitive method of display. It also would’ve been nice to have a short countdown timer or “click to continue” prompt between days, so that the transition between scenes isn’t as sudden.

For my public debut, I sent my game to a few online friends that I knew for years, as well as a personal friend from elementary school. Generally speaking, the game was well received, and there seemed to be no confusion in terms of how the game was to be played, and what it represented. However, all of the friends I tested with were fairly “gaming literate,” so to speak, so they intuitively understood the concept of holding the Shift key to run, and WASD to move. In particular, my testers seemed to enjoy the spectator models, as well as the fact that their numbers increase later in your training, as does the volume of their cheering. This feedback made me incredibly happy, because it was probably the singular thing I spent the most time working on. My elementary friend also mentioned that the head bobbing changing speed relative to your movement speed did a lot to help convey a sense of tactility and movement. As I already mentioned previously, some of my testers mentioned that a transitional scene between days would make scene changes less jarring, and one commented that it would be nice for the fatigue mechanic to be more readily apparent prior to being fatigued for the first time.

***
June  
WebGL: https://idesofjune.itch.io/on-thin-ice  
  
Github: https://github.com/IdesOfJune/midterm  


Writeup: My game is based on my first experience ice skating, with a couple of changes and exaggerations to make the memory more suitable to transition into a playable and fun game. After a quick introduction ‘cut-scene’ contextualizing the scene, the player gains control of the character. You press W to move the character forward in the ice skating rink, and use A and D to rotate the character in place. Upon going forward, the player loses all control of the character until you bump into a wall, cone, or another skater, whereupon you can use A and D to rotate yourself once more. This is based off of inexperienced ice skaters who do not have much control over their movement on ice, limiting them to pushing themselves off other objects to go the direction they want. The player has 60 seconds in the ice skating rink at a time.There is a counter that explains how many non-wall objects you have bumped into, and you must try to bump into as many things as possible. 


The first task I put upon myself was implementing the controls for the character. This was the first time I would make a game in 3D and such I had to think about camera angles and how it would factor into controls. I decided to do a top-down view of the character and its surroundings, since this would give the player the best view of the obstacles around them and plan their future moves accordingly to maximize their bump-count. The camera would not show the entire rink at once; rather, it would follow the player. After getting the controls for the player, I worked on placing obstacles and other skaters, and gave the other skaters a simple script to move back and forth between two points to simulate movement. A big design change I had to undergo was the goal of the game. Initially, the end-state of the game was achieved by completing a certain amount of laps, signified by crossing a finish line, and the player was dissuaded from bumping into objects. However, I found that bumping into objects at high speeds, crashing into cones and watching them move was more entertaining and provided some nice catharsis. The goal of the game was then changed to exclude the finish line and the player was encouraged to bump into as many objects as possible. There is no ‘lose state’, as the bump number acts as a high score mechanic, which was incentive for player to try and get the highest number possible within the time limit. After the core gameplay was completed, I worked on modeling with Maya and overall enhancing the atmosphere and aesthetic appeal of the game. I added text lines that would appear when you bumped into another skater, and each skater has a set of 3 or 4 lines that would trigger when you touched them. I added a small intro cutscene where a mother would inform you of your situation, encouraging you to ice skate and add some context to the gameplay goal. In the game itself, I toggled the player character’s arms on and off in raised position to clearly signify when player had control of their movement, in addition to a text switching between ‘I can move!” and “Can’t stop!” Modeling was difficult, as I had difficulty remembering everything in Maya, but I managed to make simple figures and trees to add to the previously-bare background of the ice rink scene.  


My public debut consisted of me sharing my game with a Discord group of some friends I had known for quite a while. They mostly enjoyed the concept and for all of them ,it seemed intuitive what the controls were after some time in the rink (they all had varying degrees of computer game experience, mostly console players). I was pleased to find out that they all unanimously enjoyed the concept of bumping into objects and seeing how many they could do within the time limit. It turned into a small yet friendly competition of sorts. One friend claimed she enjoyed the music and appreciated the cute models of the green and autumn-colored trees in the background. A point of feedback I got was that sometimes, even with the dialogue and the arm-position switching, it was hard to recognize when you could move again due to the speed at some points where you could hit objects. I added a small hit sound to play when you bumped into an object, and hopefully this could work to somewhat alleviate the problem. 


***

Charles:
Github Repo: https://github.com/SpeedBoostTorchic/Midterm
Itch.io: https://speedboosttorchic.itch.io/midterm-prototype

Writeup:
My game, “I heard you were in a fight,” is a first-person brawler. In it, the player is confined in a small area full of respawning enemies. Defeating an enemy causes them to drop a knife power-up which increases the damage the player deals to them – but the knife is lost if the player is ever struck. While based loosely on a real-life street fight I was in, the biographical part of the game centers around my subsequent retelling of the fight, hence why there are so many combatants and the player is invincible. The game ends after the player defeats fifteen foes.
Because the assignment was to create an “autobiographical” game, my immediate first idea was to base the game off of the aforementioned street fight. Originally, I wanted it to be as true to life as possible, until I realized that a game based around the player getting beaten up by only three enemies wouldn’t have been much fun. So I reconceived the game to be based instead on my retellings of the event as a younger, more braggadocious child. The basic elements were easy to get together, especially since we already learned how to create a first-person perspective using a player controller in class. I was able to whip up a first prototype without too much difficulty, though it did eventually take me much longer to get the enemy to face the player and attack on its own.

However, there were a lot of ideas behind this project that were perhaps a little too ambitious. I had intended to record voice clips of me speaking that triggered in response to certain player actions (defeating a foe, picking up a knife, being struck, etc.) as well as narrative moments of me retelling the story, but I simply didn’t have the time nor the recording equipment. Additionally, I was unable to figure out how to animate the enemy models, which I wanted to appear to throw punches at the player. Finally, while I wanted the arena itself to be filled with decorations and ramps, I found that without pathfinding code, enemies would often get caught on them, so in the end I had to remove it all and leave the fighting space flat. 

Still, while I could not do all that I wanted, I saved a lot of time by re-using some old menu code from a previous project, which allowed me to add a number of extra touches that I am proud of. I was able to create multiple particle effects according to the pixel aesthetic I wanted to garner for the game. I made a number of “game feel” related additions – screen shake/color change on being struck, particle instantiation upon striking, screen-fader transitions, etc. – that I’m proud of and that I feel make the experience feel smoother. In particular, I played around quite a bit with the “head bob” the player sees during movement to make sure that it felt as natural as possible while still being exaggerated enough to recognize. Overall, I’m satisfied, if not entirely proud, of how it turned out.

I showcased my (nearly complete) game at a Sci-Fi and Fantasy club meeting on Thursday, October 20th, and it was fairly well received overall. Many of my peers were impressed by the screen-shake and transition effects, and felt that the controls felt responsive and natural. However, at the same time many felt that the gameplay felt monotonous, there was little indication when they picked up a knife power-up, and circle-strafing made it too easy to overcome the game’s enemies. With so little time left on the clock, I was not able to address that final concern, but in response to the feedback I received, I did lower the enemy count necessary for victory (to make the game shorter to avoid that sense of monotony) and I added both a visual and sound cue when the player acquires a knife.



*** 
Justin Ha 

WebGL: https://sensitivegameboy.itch.io/sleep-simulator-

Github: https://github.com/JustinHa22/Midterm-Project

My game is a sleep simulation where the player fades to sleep and launches sheep over a fence to stay asleep until 7 AM. I’ve been stressed about a few things over the last few weeks and it’s caused me to lose a lot of sleep. I felt that every time I tried to sleep, my circadian rhythm would always be thrown off by the slightest things. So I made my game rhythm based where even missing the mark slightly makes you wake up again. 

I’m not sure what happened to me over this semester, but one day I realized that I understand the basics of C# and Unity pretty well now. I experimented a lot with the game I made. I had forgotten that I could just multiply an int by Time.DeltaTime and instead created this entire if statement that determined if 60 frames had gone by, then add 1 to the minute hand. And this system created the clock within my Dream Scene. Because the frames are not exact, the time in the Dream Scene is faster than actual time, and I feel it helps the game feel more dreamlike. The hardest part of the development process for me was creating the fade in. I really wanted the player to fade into the Dream Scene because it would help players feel the concept of sleeping more. Also, I have wanted to use fade in the past but never knew how. The only relevant tutorial online added a lot of unnecessary code, and it was really confusing to understand. I got help from Charles in the class and finally understood what the code was actually doing. 

When the game was finally done, I showed it off at our second playtest session as a complete game. However, a lot of people said that the game was too hard and it didn’t resemble sleeping at all. I thought about it a lot and I realized that having the sheep be different speeds completely destroyed the idea of circadian rhythm. So I switched the sheep to all be one speed, and gave them different pitched sounds to make the game not too monotone. 

For my public debut, I learned that asking for feedback from your family is a terrible idea. Especially if they don’t play games. Some members would say they loved it but couldn’t explain why. Others just said they couldn’t get it. Both responses didn’t help me. So I posted my game on Facebook and asked my friends to play it and give some feedback. Overall, the responses were generally the same and I understood why. My game didn’t complete the feeling of sleeping and left a lot of my friends wondering why the game was doing what it was doing. The game wasn’t very understandable because I designed the mechanics of the game with a weaker feeling of purpose. It wasn’t my intention, but I understood instantly what they were talking about. A friend asked me, “why am I going to sleep at 4 AM and waking up at 7AM.” I did this because I thought players would really be annoyed with playing the game for 4 hours (in game) because they are repeating the same task over and over again. Turns out my game doesn’t explain itself enough and I feel very grateful for this experience. Making my game public has helped me understand even deeper that sometimes what I think about my game is not best. 


***
Evan:
* https://github.com/evanschm1dt/Autobiography
* https://evanschm1dt.itch.io/autobiography

My game “Buzz” is based on the fact that when I was younger, I was deathly afraid of bees.  In the game, the player must use simple WASD controls to navigate both a maze and an obstacle course in order to escape an oncoming swarm of bees.  While this is obviously not directly based on an experience I’ve had, my goal was to create the same panic and urgency in players that 8-year-old Evan felt when confronted with bees.  My greatest asset in doing so was in the game’s sound design, which in my opinion was the most crucial part of the whole thing.

I started out with a player character which used the simple movement controls we practiced in class, including jumping with the spacebar.  I built a maze around this character, the layout of which would change very little as the design process went on.  Next, I placed a particle effect on an invisible object, changed the particle colors to a yellow-brown, and cranked the emission rate way up; I now had a swarm of bees.  I programmed it to move constantly forward, and to display a game over message if it touched the player.  I messed around with the rate at which the swarm moves throughout the process.  At first it was quite a bit faster than it is now; I realized that even though I knew the layout of the maze and could easily stay ahead of the bees, the average player would have far too much difficulty making any progress.  I slowed it down, giving players enough breathing room to try out at least a few paths in the maze before being caught.  I then had to make it so the swarm would match the player’s horizontal position; this would solve the problem of players getting around and avoiding it, and also have the effect of making it seem to extend endlessly.  However, the programming for this proved easier said than done; it actually took me quite a while and a good deal of help to get it working.  
My next step was building an obstacle course consisting mainly of a balance beam the player would have to cross.  At this point I still had a jump button, and played around with the idea of the player having to jump over gaps.  I scrapped this when I realized that any sort of jumping we’d learned how to do had somewhat wonky momentum, and was not good for the level of precision I’d hoped for.  At this point, I had the course all laid out, but I still felt that the game needed one more element to feel complete.  This ultimately came in the form of beehives, which I added throughout the course.  They made it so the player had to be just a little more alert, especially when coming back from a failed attempt at the balance beam.  The beehives were the final major gameplay element I added, and once they were in I felt that I had a complete experience.  All throughout the process, I was taking sound design into particular consideration; I felt that getting that panic-inducing sound of a swarm of bees right was very important, and I feel that the music and sound effects in the game are the aspect I’m happiest with.

For my public showcase I posted the game on my Facebook wall, alongside showing to a few people in person.  The response I got was overall very positive; if there’s a place that I noticed the game seemed to fall short, it was the difficulty.  While I was working on the game, I became very accustomed to playing through it for playtesting purposes; by the end, I had very little difficulty getting through it because of all the practice I’d had.  I guess I forgot that someone who hadn’t had to play the game dozens of times would have a much tougher time with it, because I was surprised to see how universally difficult people found it.  I had never intended for the game to be easy per se, but I think I could’ve calibrated the challenge better in the end.  The obvious solution to this would be to have others playtest it more frequently throughout the process; had I realized how much trouble people had, I could’ve toned the difficulty down somewhat.

***

Aleksei

 * Github: https://github.com/Pendrill/PersonalStory_M
 * Itch: https://pendrill.itch.io/i-do-not-want-to-work

My Game is about my experience when working on big projects. These projects are usually computer science related, so I decided that would be the work that needed to be done in the game. In my personal experience, I sometimes have a hard time focusing on my work. I tend to doze off and start doing some random things around the house. So, that’s what I wanted my game to be about. You as the player must finish your work and the deadline is approaching. However, you don’t want to work. So, you decide to walk around your apartment inspecting and interacting with the various objects you can find. In the end, if you continue to procrastinate, you miss the deadline for your assignment and fail. On the other hand, if you force yourself to continuously interact with your computer, you will convince yourself to start working again and finish in time.

I am not going to lie; this game was tough to make. And I think that it is not necessarily due to the concepts/mechanics themselves being complicated but rather that, in the spirit of the game, I did not manage my time very well.
The first thing I started working on was getting the first-person camera to work properly. This includes the character’s movement. This was a little tricky but I managed to figure it out. Having the camera stop at certain angles so that the player couldn’t turn their heads 360 degrees was most challenging part of this first hurdle.
I knew that dialogue was going to be a pretty significant part of my game, so next I focused on implementing that system. For that I decided to go through the internet and look at a couple tutorials on YouTube. The initial implementation was straight forward because of that. However, I then started running into problems were the player would not be able to detect the objects. The player had a second collider box attached to it to serve as a cone of vision. I later found out that when using a character controller (which is what I was doing) only one collider can be used for the player. Thus, this made the cone of vision useless in this current iteration. I proceeded to write a new player movement script that would apply force to a rigid body to enable movement. This seemed to have solved the problem.
Now that the player could interact with the object, I wanted the player to be able to interact with the object in multiple different ways. The player would have different actions they could perform, thus creating new dialogue based on the object. So, I wrote a new script to keep track of what action is currently being performed and then modified the dialogue scripts to consider the possibility for different types of interactions.
Once I had that working properly, I was 90% done in terms of programming. I then moved my efforts to making assets for the game. This is where I feel like I lost the most of my time. While creating, assets was not hard per se, it was very time consuming, and at times didn’t enjoy doing it. Finally, I got all the assets done late. From there, I made sure all the collisions and dialogues for each object were triggering correctly. 
I finally added the final touches, which included mostly color. I unfortunately didn’t have time for sound.
Once that was done, I implemented the win and lose screens.
In the end, I realized there were no end and win states. So, I wrote a new code that would keep track of how many objects the player interacted with. If they interacted with too many then they would lose. However, if they focused on their computer and trying to get back to work then they would win.
Once that was implemented, I built the game and uploaded it to Itch.io.

Ultimately the game received a mixed response. While most people enjoyed the visual aesthetic and the design of the space, they were frustrated by the fact that the goal (or lack thereof) was not conveyed well to them. At first it felt like they were missing something and thus couldn’t enjoy the game fully. They ended up wandering around the space, not interacting with anything, but rather waiting for something to happen. I had to intervene to explain what exactly was going on, and what was expected of them as players. The fact that I had to do that affected my perception of my own game.
After that, the play testers enjoyed finding all the different objects that could be interacted with and seeing the different responses that could be obtained.
They were disappointed that there was no music to accompany the game, or sound effects. One person mentioned that a typing sound would have been a nice addition as to when the text is being displayed on the screen. I agree.
In the end, not enough information was given to the player to enable them to experience the game on their own. In the beginning, I had to guide them and explain that you were in fact just simply walking around your apartment looking at things. Furthermore, it was strange that you would get a game over for doing what the game told you to do/ what the game is about. Figuring out how to win was unintuitive and not fun. It seems while the mechanics might not have been successful, most enjoyed the design of the objects and the writing (even if there were some spelling mistakes).


***

Braden:
* https://bgammon.itch.io/midterm
* https://github.com/bradengammon/bobst-library

(1) description of your game

This is a game about social anxiety. You are in a room full of strange people, and you must walk all over the room weaving in between these people to find what you are looking for. Audio and visual overload are both important to the experience. If you bump into too many people, the game can become seriously annoying to keep playing, and you may just want to restart.

(2) development story / log / process

I wanted to start with a simple one room experience, and fill that room with strange simple AI characters. From there, I wanted to create layers of events and parameters that could change to make the experience become more intense over time. I had two main ideas: when you start to bump into a lot of people, text starts to dominate the screen space, and sounds start to play more and more frequently. I then also implemented the addition of colors to the space as you go around and collect objectives, which makes the space more difficult to see properly in and navigate around. Ultimately, I feel that I created enough of these layers to make the experience feel full, but I did not the balance among these layers that I was looking for to achieve the right game feel. If I continue working on this game, I would spend a lot of time tweaking these values to try and find what works very well.

(3) how your public debut playtest went

My playtester immediately understood that bumping into the people was causing negative feedback. They explored the different colored boxes in the corners, and noticed how they were adding colors to the room's lighting, but found it very difficult to locate the last 2 boxes because of how the lighting changed. They provided feedback about both the audio and visuals. They said the game looked good and that they enjoyed the multicolor lighting, but suggested tweaking the pitch, volume and duration of the sound effects to make the audio experience stronger. They enjoyed being in the stage of the game where sounds were being continuously triggered because they had upset a lot of people in the room. They did not understand at first that if you continued to annoy a person, that person would be annoyed from farther away. They did draw the false conclusion that the people were also increasing in size as the environment got more busy, but I think it is interesting because it might show that they were experiencing some sensory overload as intended. They ultimately were unsatisfied that they could not leave the room.

***

Michael:
game: https://devllapi.itch.io/donut-push-me
github:https://github.com/devllapi/autobiography
My game is about a summer job that I had working at a local Dunkin Donuts. Working in food service was an interesting experience to say the least and my game is meant to capture a small component of the time spent working there. The player controls a caricature of myself trying to navigate behind the counter of a busy coffee shop. The player slips and slides across the recently mopped floors as other employees race back and forth trying to get their own orders done. The player must grab six of the correct donuts that are being requested by an anonymous customer and bring them to the counter unharmed. 


The development of my game was mostly based around fine-tuning my central mechanic and delivering on the actual sensations that I felt during my time working at the Dunkin Donuts. The main mechanic of my game involved the code recognizing what donut a player grabbed and if it matched the request of the customer. Initially I used a script that analyzed the contents of a string, but later came to understand that this would be near impossible to work with if either more donuts were added or there were any other issues in the commands. Instead, I based both the commands and the donut being grabbed on numbers in an array. Each command and each donut had its own corresponding number, so the score would likewise only increase if the numbers matched. After spending some time ensuring that the mechanic functioned properly, I looked into how to make the environment of the game feel tense, claustrophobic, fast-paced, and almost cartoonishly chaotic. The slippery floor textures worked perfectly in mirroring a sense of loss of control as well as genuinely imitating the number of times I would find myself careening towards a wall because the floors were just mopped. Adding in stationary and mobile obstacles as well as bringing the walls closer together contributed to making the working environment more hazardous and claustrophobic. I tried to make the employee movements look very mechanical to draw attention to the over-blown absurdity of the entire scenario. Finally ,I looked towards audio cues to reinforce some key concepts. Sounds of shattering glass when you hit someone, for example, are intended to make you almost wince whenever you collide with an employee to encourage you to not let it happen again. Being able to inject moments of comical ridiculousness into my game was definitely my favorite part of the process as I worked. 


I shared my game by posting it publicly to my friends on Facebook as well as privately sending the game to other people I do not have added on there. In the Facebook post I requested people to message me any feedback that they might have about the game. I made it a point to get feedback from two of my coworkers/friends of mine that were witnesses to the events being depicted in my game. One of them stated that they liked the various audio cues in the game, as they did a good job of letting you know when you made a mistake despite nothing in the game physically changing. He also liked the background audio of people constantly yelling as he said it reminded him of some of his worst shifts. My other coworker said that he found the game hilarious and requested to “photoshop our faces onto the employees” to make the game even more personal. Additional public feedback included a commonly brought up issue that they could not tell if an object was being picked up or not. Although there was a textual cue illustrating when an object was grabbed, many people were looking for audiovisual feedback to represent this. I had several people message me stating that they could not pick up a donut for this very reason. Despite this, people seemed to enjoy the comical/stylistic elements of my game and the overall atmosphere it provided. 
 



# WEEK 06 homework, due Oct 18

## october 13 (thursday) is a workshop day
- come to lab, ask questions and get help
- you can leave at 3pm if you want
- remember, help desk hours are listed here: http://nyugamecenter.info/helpdesks

## have a playable prototype ready to test
- the game should be playable from start to "end"
- now is the time to start your art pass
- include a start screen / end screen
- CUT FEATURES!!! MAKE YOUR LIFE EASIER, PLEASE PLEASE PLEASE

***
***

# WEEK 05 homework, due Oct 11

## october 6 (thursday) is a workshop day
- come to lab, ask questions and get help
- you can leave at 3pm if you want

## have a playable prototype ready to test
- the game should be playable from start to "end"
- it's ok if it's ugly and broken, we just need the end to be within sight~!

***
add links to your WebGL players below here
***

* Rahul: https://rahuljoshi.itch.io/midterm?secret=H7CaX5fvj1zcF243K6ZNc8qm2SI
* Kenrick: https://haemofeliac.itch.io/midterm-project?secret=lXF6b3F6Owcd5KmtKuiGeSYTw

* June: https://idesofjune.itch.io/midterm-prototype
* Evan: https://evanschm1dt.itch.io/autobiography
* Justin: https://sensitivegameboy.itch.io/midterm-cant-sleep-
* Michael: https://devllapi.itch.io/autobiography-sample
* Aleksei: https://pendrill.itch.io/midterm-proto?secret=ioORP0FP0oHRLEvElo3eH6w7Vo
* Max: https://anonm.itch.io/midterm-prototype-1?secret=RgqDAkefPs8Z7o6b3r4VVHEtNbo
* Jack: https://github.com/JakofAllSpaydes/MidTerm2016
* Mike: https://michaelfegreus.itch.io/terrarium-building?secret=6cSFSXJIRgJ3bf9BEPKukwOXk
* Charles: https://speedboosttorchic.itch.io/midterm-prototype?secret=g3zx103Fb7AJSswwMxIAwPmG2xc

***
***

# WEEK 04 homework, due Oct 4

## journal 04: write "user stories" for your midterm project https://github.com/radiatoryang/fall2016_intermediategamedev/wiki/Journal-04:-Midterm-planning---user-stories

## start prototyping in Unity
- Terrain tool is STILL BANNED unless you have a really good compelling reason for using it
- prototype a player controller / camera angle... remember we did character controllers 3 ways on Tuesday https://github.com/radiatoryang/fall2016_intermediategamedev/tree/master/week04/Assets/scripts
- try to prototype your unique mechanic... do you know how to code it? what do you need help with? could you simplify it?
- prototype a simple test level to test the mechanic (e.g. a world of platforms to test a jumping mechanic)

***
link to GitHub repos below (no need to build-out WebGL players this week)... full midterm details are further down below
***
Kenrick: https://github.com/tsekenrick/midtermProject

Jack: https://github.com/JakofAllSpaydes/MidTerm2016

Aleksei: https://github.com/Pendrill/PersonalStory_M

Rahul: https://github.com/RahulJoshi1997/Week-4to7-MidTerm

Justin: https://github.com/JustinHa22/Midterm-Project

Mike: https://github.com/michaelfegreus/intermediatedevelopment_midterm_terrarium

Evan: https://github.com/evanschm1dt/Autobiography

Max: https://github.com/anondotm/Midterm

Braden: https://github.com/bradengammon/bobst-library

June: https://github.com/IdesOfJune/midterm

Loren: https://github.com/CuteandScary13/IntGameDevMidterm.git

Charles: https://github.com/SpeedBoostTorchic/Midterm

Michael: https://github.com/devllapi/autobiography

***
midterm details below here
***

# midterm project: AUTOBIOGRAPHICAL GAME

- make a 1-5 minute single player game about something that happened / something you did in real-life

- keep the concept simple... examples from past semesters: 
helping someone move, snowboarding, cooking pasta, finding your phone, learning how to skate, getting out of bed, running to catch the bus, standing alone at a boring party, being depressed and doing chores, visiting your mom's 1st grade class, running through airport security to catch a flight, going to a Drake concert with vomiting friends, doing yoga, getting lost in the mall

- keep the concept SCHOOL-APPROPRIATE and NOT CREEPY
- must be character-based (first person or third person)
- must be playable using keyboard and/or mouse
- you must model at least 1 character and 1 collectible or powerup in Maya (no character animation)
- code at least 1 "mechanic" other than basic movement (picking things up, throwing things, pressing buttons)... try to avoid jumping platformers

# midterm deliverable: due Thursday, October 20 (in ~2-3 weeks)
- WebGL player (publicly accessible)
- GitHub repo
- "public release": share to social media, send it to friends / family, maybe even make Frank Lantz play it
- 3 paragraph writeup: (1) description of your game, (2) development story / log / process, (3) how your public debut playtest went

***

# WEEK 3 HOMEWORK, due Sep 27

## make a Rube Goldberg machine
- static camera or physically-based camera is OK
- no code allowed, code is banned
- Terrain tool is definitely banned
- 7 "phases" (e.g. 20 dominos = 1 phase)
- you must model at least 3 objects in Maya and physically-simulate them (funnel, ramps, half-ramp?)
- add school-appropriate music (Ok GO music is banned)
- no default Unity colors (no default Unity light-gray)
- example: https://nsalaway.itch.io/rube-goldberg?secret=umkC9rXw9O5YkXbbGslLPfwmk

## read 10PRINT ch. 25, do journal 03 https://github.com/radiatoryang/fall2016_intermediategamedev/wiki/Journal-03:-10PRINT-ch.-25

***
add links to Rube Goldbergs and Goldberg git repositories below here
***

* Kenrick Tse: https://haemofeliac.itch.io/rube-goldberg-machine?secret=9xATFSrCnuQFV4RQvkOpoa1W4Yc
https://github.com/tsekenrick/rubeGoldberg

* Rahul Joshi: https://rahuljoshi.itch.io/rube-goldberg?secret=vU4FXNUHOUihZR0fQQm5tJMGc https://github.com/RahulJoshi1997/Week-3-RubeGoldberg

* Jack Guo:
https://syndesu.itch.io/rube-goldberg?secret=ac19u7nLqaRkcGTx3ZBQzTOI
https://github.com/JakofAllSpaydes/RubeGoldberg

* Aleksei Waddington:
https://pendrill.itch.io/rubes-elevator
https://github.com/Pendrill/RubeGoldbergMachine

* June: 
https://github.com/IdesOfJune/RubeGold.git
https://idesofjune.itch.io/goldberg

* Charles:
https://speedboosttorchic.itch.io/rube-goldberg-machine?secret=OHP83V8y10ZNyWvzbsA6LTgvQIY
https://github.com/SpeedBoostTorchic/Rube-Goldberg-Machine

* Mike:
https://michaelfegreus.itch.io/miniature-golf-rube-goldberg?secret=apAFqhxHsmdYKm9kfnWwERt0H8Q
https://github.com/michaelfegreus/week03_rubegoldberg

* Justin: 
https://sensitivegameboy.itch.io/rube-goldberg-machine-
https://github.com/JustinHa22/Rube-Goldberg

* Evan:
https://evanschm1dt.itch.io/rube-goldberg-machine
https://github.com/evanschm1dt/rubeGoldberg

* Michael:
https://devllapi.itch.io/rube-goldberg
https://github.com/devllapi/goldberg

* Max:
https://anonm.itch.io/rube-goldberg?secret=zDFgeNbkiBKfwY9EA4nmFTclfM
https://github.com/anondotm/Rube-Goldberg

* Braden:
https://github.com/bradengammon/rube-goldberg-machine

*Spencer:
https://rpgbuzzword.itch.io/rubegoldberg?secret=xzH0tgI1pmsAOadXmMVxbTM4nM
https://github.com/dispencer152/RubeGoldberg
       
# WEEK 2 HOMEWORK, due Sep 20

### complete vector math handout (both sides)

### journal 02: 10PRINT ch. 10 https://github.com/radiatoryang/fall2016_intermediategamedev/wiki/Journal-02:-10PRINT-ch.-10,-due-Sep-20

### finish treasure hunt lab
- example from last semester: https://livicole.itch.io/treasurehunt

### from now on, you MUST upload Unity projects to a GitHub repo and link to it!

***
upload treasure hunt WebGL games below here + link to your github repo
***

* Rahul: https://rahuljoshi.itch.io/tom?secret=JwBItZEEFQRrDKFaKGcAz4oU https://github.com/RahulJoshi1997/Week-2-TreasureHunt

* Kenrick: https://haemofeliac.itch.io/treasure-hunt?secret=P954Mk3LxEyFnJJajijXoB5Eqk
https://github.com/tsekenrick/treasureHunt

* Jack: https://syndesu.itch.io/treasure-hunt?secret=cNQ0oZrkhUoZJyerWFaRyT7qa54
https://github.com/JakofAllSpaydes/TreasureHunt

* Aleksei: https://pendrill.itch.io/treasure-hunt-dreams
https://github.com/Pendrill/TreasureHunt3D

* Charles: https://speedboosttorchic.itch.io/treasure-hunt-project?secret=iptwCXzUPQOtPBLkEHfPu4Xw6k
https://github.com/SpeedBoostTorchic/TreasureHunt

* Evan: https://evanschm1dt.itch.io/treasure-hunt
https://github.com/evanschm1dt/treasureHunt

* June: https://idesofjune.itch.io/treasure-hunt
https://github.com/IdesOfJune/HoboPool

* Mike: https://michaelfegreus.itch.io/treasure-hunt?secret=poHUby1r4npbd2qjYL7hsO5CRFk
https://github.com/michaelfegreus/week02_treasurehunt

* Justin: https://sensitivegameboy.itch.io/cloud-control-
https://github.com/JustinHa22/Treasure-Hunt-HW

* Michael: https://devllapi.itch.io/treasure-hunt
https://github.com/devllapi/pirateadventure
       
* Max: 
https://anonm.itch.io/treasure-hunt?secret=4M5HzRCDsdO7tjzmk6cHr2t38
https://github.com/anondotm/Treasure-Hunt

* Loren
https://cuteandscary13.itch.io/25d-adventure?secret=yh2gN8yfvmC8JxiF1aPonaZLu0
https://github.com/CuteandScary13/2.5D_Adventure.git

* Spencer
https://rpgbuzzword.itch.io/treasure-hunt?secret=4L0Hs0JQXwQqv8fbHdP4sL3T8g
https://github.com/dispencer152/SharkDetective.git

* Varsha
https://ksai.itch.io/fairy-adventure

              
# WEEK 1 HOMEWORK, due Sep 13
### complete handouts "Unity Interface and 3D space", "Intro to Code 4+5", "syntax and punctuation", "reading apis"
### journal 01: "the door problem", read and write a short response https://github.com/radiatoryang/fall2016_intermediategamedev/wiki/Journal-01:-The-Door-Problem,-due-Sep-13
### make a "poetic landscape"
- using the Unity Terrain tool, make a landscape ([Unity manual + guide here](https://docs.unity3d.com/Manual/terrain-UsingTerrains.html))
- add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
- make a custom skybox [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- add custom music (school-appropriate) [video tutorial HERE](https://www.youtube.com/watch?v=OvM5kW8PdGo)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- compose or paste a fitting poem or lyrics (cite the author if you didn't write it) using UI Text objects (http://docs.unity3d.com/Manual/script-Text.html)
- static camera ONLY! no player controllers or input allowed
- EXAMPLE: https://avvids.itch.io/poetic-landscape

***
UPLOAD A WEBGL PLAYER ONTO ITCH.IO AND LINK TO IT BELOW!
***

* (example) Robert: https://radiatoryang.itch.io/shapeshit
* Kenrick: https://haemofeliac.itch.io/int-game-dev-poetic-landscape
* Jack: https://syndesu.itch.io/poetic-landscape?secret=Y8Pb2uTnm9eeWyWHg9ZeO3PQ
* Rahul: https://rahuljoshi.itch.io/screensaverthingmuybien?secret=06Og8UTAHoDMh6RfmOmWEtxkc
* Charles: https://speedboosttorchic.itch.io/igd-poetic-terrain-assignment?secret=AFxAwCRTJV7JYqBQZm9GD2Mheyk
* Aleksei: https://pendrill.itch.io/poetic-landscape-my-way
* Michael: https://devllapi.itch.io/poetic-landscape?secret=IxibaBYaLQlELAsAAJwqyn7jwk
* Justin: https://sensitivegameboy.itch.io/vapor-wave-terrain
* June: https://idesofjune.itch.io/terrain-project
* Braden: https://bgammon.itch.io/poetic-landscape
* Evan: https://evanschm1dt.itch.io/poetic-landscape
* Mike F.: https://michaelfegreus.itch.io/week01-landscape?secret=vyd4iYYB4Mlc36REBMdg9wMTfxs
* Max: https://anonm.itch.io/poetic-landscape?secret=DyTLHVCW4Q6aab7tR2iA88yKjk
* Loren: https://cuteandscary13.itch.io/poeticlandscape?secret=aL85L6ZLScrvMocN3nYT28C16eM
* Varsha: https://ksai.itch.io/random-tree?secret=64FP0buEBWKI1gAXFd5KmbY
* Spencer: https://rpgbuzzword.itch.io/poetic-landscape?secret=kaMlKMF0Jj6QwFQ6QiX9Y2UuhtA
