JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

100-ish words, sign your name

***
add journals below here
***

Braden:
This must be an opinion question. My opinion is that a good port preserves underlying platform-agnostic elements of the game, and compensates for the weakened elements that were strong on the original platform by making nuanced changes to the game to accentuate what is strong about the port platform.

The authors of the Perl port decide to use characters 9585 and 9586 because they do a better job of suggesting a maze than other diagonal characters available in the character set.

Esoteric programming languages speak to the meta qualities of programming languages themselves. Programming languages prescribe opinions about how things should be programmed. Esoteric languages exist to provide commentary and provoke thought about why those certain sets of opinions are being prescribed.

***

Rahul:
Thinking about Diablo 3 and Overwatch, a good port needs to preserve the game as much as it can but should take into account things like different control schemes and account for them to make sure the game is enjoyable for all platforms.

In the Unicode Perl port, they used Unicode characters that could mimic the PETSCII characters by connecting to each other to form a maze, and they had to add utf8 to avoid errors.

They're languages not made to be practical but more to test the boundaries of coding and to comment on the nature of programing itself.

***
Max:

In game development, good ports are often expected to have a similar (or sometimes better) level of performance from the original program, even if this means sacrificing fidelity. If platforms differ in controls or interface, changes are made so that interaction is intuitive and responsive, which sometimes involves altering the design.

When porting 10PRINT to the TRS-80 color computer, it is necessary to change RND(0) to RND(1), as unlike the RND on the C64 (which automatically chooses between 0 and 1, taking in a seed as an argument), the “CoCo” chooses a number between 1 and the argument “X” in this case, zero.

Esoteric programming languages are “weird” languages that are not necessarily focused on pragmatic values such as efficiency, and are made to explore and express alternate values or aesthetics. 

***
Charles:

While a language "port" may indeed call for an "absolute humility toward the text," I thin the rules are inherently different for video games. Often, porting requires adaptation to completely different hardware and thus, completely different controls and user interface - like when Resident Evil: Revelations made the jump from 3DS to PC, for example. Therefore, a good port tries to preserve the underlying mechanics of a game, but everything else: UI, Controls, Art, Sound Desgin, even Level Design - everything else can, and often must, be changed to account for the change in medium.

When adapting 10 PRINT to more modern languages like Perl and JavaScript, the GOTO function no longer exists. Instead, an infinite while() loop was used to approximate the effect (although "redo" would also have been an option). However, the kearning in modern fonts becomes a concern. Because of the way backslashes and forwardslashes line up, the end result no longer looks maze-like. Therefore,slashes were replaced by Unicode symbols 9585 and 9586. The port to Perl is a quintessential example of preserving the result, rather than the text.

Esoteric languages are languages that are intentionally designed without "clarity" or "efficiency" in mind. Instead, like Post-modern art, they harvest weirdness for aesthetic value. 

***

June: 

A good port in game design strives to keep the essence of a game intact as possible, while optimizing the game's options and other elements such as controls and UI to best suit another platform. You must also keep in mind hardware such as screen resolution, power of a system, and account for variation in platforms such as PC. You don't want the game to 'feel' like it was meant to be played differently. 

When 10PRINT was used on the PERL port, the \ and / characters looked different and thus could not reproduce the glyphs similar to the PETSCII ones, resulting in no maze-like pattern. Instead, the PERL port opted to use Unicode symbols 9585 and 9586 to accurately reproduce the desired effect of having a connected maze without gaps. 

Esoteric program languages seem very non-intuitive and complicated and probably don't have a practical use over more modern languages designed so humans could read, but probably have value in examining code in an aethestic or artistic sense, from what I assume. They are for experimenting and testing the boundaries of code.

***

Aleksei: A good port in game development is usually a port that is taking advantage of all the extra power and capabilities of the new hardware. Console ports to PC are usually expected to have a larger set of options regarding Anti-Aliasing, FOV, FPS and other such things while also offering the ability to rebind keys. The port is expected to perform as well or even better than its original counterpart. 

One of the key changes made to port 10Print to the Apple II was to have the ‘/’ ‘\’ be the walls of the maze since the PESCII diagonal lines “were not available”. The code now needed to find the two non-adjacent numbers that corresponded to forward and backward slash. They got a random number between 0 and 2, truncated it, multiplied it by 45, and then added 47.

An esoteric programming language is a non-efficient way of writing code. These programming languages are used to comment on our current languages and see if there is not a possibility for change.

***
