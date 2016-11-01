### first, google "The Witness game", and watch a video / or read a preview of this game, if you've never heard of it

### next, read Working on the Witness pt. 7 by Casey Muratori http://mollyrocket.com/casey/stream_0015.html

- Why does Muratori call it "The Nebraska Problem"?
- What do you think Muratori's AAA job title would be? (see week 1 reading, "The Door Problem")
- In the end, what implementation does Muratori use, and why?
- In your opinion, did Muratori spend too much time on this problem, or the right amount of time? Why?

***
add responses below here
***

Charles:

-Muratori's algorithm was developed with the purpose of planting grass in such a way that it looked full to a player. The "Nebraska Problem," as he describes it, is when the grass forms visible cornrow gaps at certain angles, much like looking at a cornfield while driving down a highway in Nebraska.

-Given Moratori's obsession with the optimization of points, he very well might be a Tools or Engine programmer. However, his concern with the appearance of the grass from a player's perspective is actually more akin to an Environment artists's role.

-Moratori decides to abandon random generation entirely and goes with algorithmic procedural generation. Random Generation on a sufficiently large scale will pretty much always produce at least a few problem areas: if you want to guarantee best possible optimization, you need manual control.

-I do feel Moratori spent the right amount of time on this problem. Like he said, he may not use it for the Witness, but knowing what he knows now about optimization will speed later development projects, and most importantly, the knowledge he shared with us will give us greater development insight as well.

***

Aleksei:

He calls it the Nebraska problem because as he was driving down a highway in Nebraska he noticed a cornfield. At first the cornfield presents nothing particular, but from the right angle, the cornfield appears regular and displays the long gap found between them. The resemblance between the properties of the cornfield and the current problems with spacing he was 
having with the grass in The Witness led him to call it the Nebraska problem.

He could probably be considered an Environment artist as he took the grass and created an object of it in the game. However he could also be considered a programmer (possibly core engine or tools) as he needed to optimize the relationship between the number and position of the grass objects in the world.

He would display the grass as concentric rings. However, every three rings, he would create an offset in the ring’s radius which ultimately helped fill some of the gaps while also making the patterns look less like patterns.

The fact that he managed to find a better solution as to how to present grass in the world of The Witness indicates to me that he did not waste his time. It’s hard to say whether he spent too much time or not. What is important is that he found a better solution when he knew a better one existed. (It would also depend how close the project is to its release date, and whether there is enough there to insinuate that there is a better solution out there).

***

Braden:

- He was driving through Nebraska and noticed a feature of the distribution of corn plants in corn fields.

- Environment Artist.

- Muratori chose to use a staggered concentric intersection. He was satisfied with the visual results he could achieve with a sufficiently low number of points.

- I have no real judgement to make here. Muratori spent time on this problem until he was satisfied with his solution. If personal satisfaction is important, then he spent the required, or "right", amount of time.

***
Rahul:

- Because the empty gaps in the grass were reminiscent of Driving down Nebraska and seeing the corn fields and the lines of gaps in them.

- Picking a title for this feels strange since they are doing very technical stuff but it's all about how the game looks. So all this algorithm stuff to cover a ground with grass with few points to save on resources is "Core Engine Programmer" stuff. They don't want to manually place grass so they make the game engine do it. So this is also "Tools Programmer" territory. But they could also be the "Environment Artist" since they are implementing aesthetic elements of the game. So who knows? If I am to arbitrary chose one, I'd say Core Engine Programmer since all this stuff wouldn't need to be done if they weren't worried about the resources taken up by grass rendering.

- He chose a fundamentally different approach that placed points in a structured pattern instead of a random one. What he wanted was an optimal condition where the ground there were as few individual grass points as possible without creating ugly gaps. Going with randomness, hitting this optimal state was just plain unlikely. Thus it was better to go with something deterministic that successfully fulfilled the criteria.

- By spending a lot more time than necessary, he did learn something really cool and unusual. If you are in a huge company breathing down your neck about a deadline, spending time like this probably isn't wise since you may be fired. But if that's not the case then why not? You gotta exercise them brain muscles. Your sustenance is entirely reliant upon it.

***

Max:

- "The Nebraska Problem" was named so because the gaps in space between Nebraskan corn rows reminded Muratori of the gaps in space betweeen his grass patterns."

- I think Muratori would be playing the roles of both an environmental artist and a tools programmer.

- In the end, Muratori places grass on the intersection between concentric ring, staggering every third concentric ring. By placing grass along curves, he assures that linear gaps will no longer occur. By staggering curves, he assures that the non-linear gaps between concentric rings are obscured and the audience cannot perceive the curvature pattern as regular.

- I think that Muratori does not spend too long on this particular issue (assuming that development was not in a dire condition at this point). He not only found a good solution for the specific "Nebraska problem," but also gained insight into the limitations of randomness which will no doubt be useful and save him time in the future.

*** 

June:  

-It is called the Nebraska Problem because from a certain angle, the spaces between the rows of corn that otherwise looked like perfect rows. It reminded him of his blue noise situation, so he decided to dub it "The Nebraska Problem."

-Due to my reading of this article and its subject, I would probably assign him as an Environment Artist.  

-Muratori decides to use staggered concentric intersection packing to generate decent grass coverage while also making the appearance of the grass not too pattern-like, hence the use of a stagger. In this he decided to pursue a less random algorithm to achieve his goal. By making circles he reduces a lot of straight gaps that were present before.  

-While he may have spent a long time on the this specific issue, I think it is a good thing to overachieve on something rather than underachieve. Muratori had to utilize a variety of trials and was very persistent and approached the solution through multiple angles. I think this is a good thought process that he can apply to future problems, and is a beneficial exercise in problem-solving.

***
Kenrick:

- Muratori calls the issue of problematic grass density the "Nebraska Problem" because, though the grass appears dense in most viewing angles, certain perspectives allow the player to see lines of exposed area, which is a property reminiscent of the corn fields by the highways of Nebraska.

- His clear involvement with creating environmental assets would classify him as an environmental artist, but the fact that he also studies algorithms for procedurally generating these assets also makes him a tools programmer in part.

- Muratori eventually settles on using staggered concentric intersection packing. This solution consistently gave satisfactory density, and the staggering technique meant that the pattern wouldn't be too obvious. He settled on this fairly ordered algorithm because he realized that randomized algorithms like the blue noise pattern are chaotic and unoptimizable by nature.

- For the sake of the solution's application in the game alone, the problem was probably not worth his time investment. The solution he eventually settled on was not vastly better (in my opinion) than the original method, and probably only marginally cut the processing budget of grass generation. However, the valuable lessons he learned (that chaotic algorithms cannot be optimized), and will apply in his (and our) future work means that the process had great extrinsic value.

***
Jack:

- Muratori calls it “The Nebraska Problem” because it reminded him of his drive down a highway in Nebraska. The density of the corn based on the perspective reminded him greatly of the properties of his own ‘grass problem’ in The Witness, which led him to understandably name it after his highway experience. 

- Despite the fact that implementing grass may feel like the job of an Environment Artist, Muratori’s obsession with optimizing the perfect way to place grass reminds me more of a Core Engine Programmer or a Tools Programmer. 

- In order to control the unpredictability of using a randomized algorithm, Muratori settled with using staggered concentric intersection packing. By staggering every third ring, the gaps would be less apparent and the grass would not look as clearly patterned. 

- I feel as though it’s hard to say whether or not he spent the ‘right’ amount of time. In this case, I believe that Muratori is tackling a rather prominent, yet often overlooked problem. It’s easy to dismiss grass or soil as unimportant background noise, but the slightest deviation from reality can cause the player’s immersion to be broken. As long as he is able to solve this problem without going past any deadlines, I believe that any amount of time will suffice. 
***
Michael
-The problem is called the Nebraska problem because he recalled seeing a set of cornrows while driving down a highway in Nebraska. If one weren't paying attention, it would look as if all the cornrows filled out the density of the field itself and there were no spaces. However, looking at the field at a certain angle will illustrate how many of the rows are simply parallel and give way to lines of sight where the spaces are clearly visible. Since he was having a similar problem with the distribution of grass in "The Witness," he called this the Nebraska Problem. 
-Based on Muratori's concern with the layout of how the game looked based on all angles the player could potentially be at, I would assume that Muratori is an environment artist. I would be equally convinced that he was a core engine programmer because he spends a lot of time analyzing how many points are possible to be rendered in the confines of the game and how to optimize these points. 
-Muratori's final algorithm was using a set of three concentric staggering circles. Specifically, every third ring of these circles was slightly staggered to make the arrangements look less regular and geometric. The concentric circles allow for the rows of grass to cover up potential breaks in the pattern as well, so it remedies the central issue of the Nebraska Problem of being able to identify clear openings or elements of parallel lines.
-I think that the amount of effort and time that went into solving the problem was necessary so long as he had learned something from it in the end. Obviously I would be unable to put an exact limit for how much time he should have spent on it, but the thing that mattered most to me was that through his coding troubles he was able to gain something valuable from the experience. Although the placement of grass will largely go unnoticed by the player, the problem solving stemps that Muratori went through were undoubtedly valuable. 

***
Justin 

Muratori’s algorithm caused gaps when the player would move across the grass. This image was similar to Muratori when he was driving by a corn field in Nebraska on the highway. 

Muratori mentions that he is questioned whenever he codes anything from simple functions to intricate algorithms. So I would guess he works a lot with Engine Programming. But in the case of the Nebraska problem, he seems as if he worked as the Environment Artist for the witness. 

He procedurally generated the grass as concentric rings and would offset the rings’ radius to fill in the gaps. He stopped trying to do random generation because there would always be a problem and felt procedural generation was the best for his display.

I believe the Nebraska problem was a very necessary question to answer sooner or later, and that overall it was best for him to have solved it when working on The Witness. In the end he found a better solution that will be used for future development projects to come. 

***
Mike:

The issue he runs into is referred to as "The Nebraska Problem" because of Muratori found a similar visual phenomenon as he drove cross-state in Nebraska. As he gazed at the corn fields of Nebraska from his position in the vehicle, the crops would line up in patterns from certain viewpoints that would show deep gaps between them. This phenomenon mirrors the issue Muratori faced when using the blue noise to place grass and finding substantial visible gaps from certain angles.

Muratori used programming and procedural generation tools to do the job of an Environment Artist.

Initially, Muratori used a blue noise pattern to perform placement of the grass. Ultimately, however, he opts to use an algorithm that places grass around a radius to give a more even distribution of grass, while maintaining a sense of randomness.

In the circumstance Muratori was working, spending the amount of time and care that he did placing grass was very important. Procedural generation is a core component to The Witness and the experience it offers. In giving time to solving The Nebraska Problem, Muratori focuses on polishing the central "theme" of The Witness.