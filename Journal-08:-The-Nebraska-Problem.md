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

- Why does Muratori call it "The Nebraska Problem"?
He was driving through Nebraska and noticed a feature of the distribution of corn plants in corn fields.

- What do you think Muratori's AAA job title would be? (see week 1 reading, "The Door Problem")
Environment Artist.

- In the end, what implementation does Muratori use, and why?
Muratori chose to use a staggered concentric intersection. He was satisfied with the visual results he could achieve with a sufficiently low number of points.

- In your opinion, did Muratori spend too much time on this problem, or the right amount of time? Why?
I have no real judgement to make here. Muratori spent time on this problem until he was satisfied with his solution. If personal satisfaction is important, then he spent the required, or "right", amount of time.
