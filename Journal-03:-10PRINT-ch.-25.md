JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

100-ish words, sign your name

***
add journals below here
***
Spencer: A good port must adhere to the purpose for which it is needed. Most times, communities will port games from one console or OS to another for the very desire of exposing that game to a new audience who greatly desires it. In this way, ports must present the game in its original glory. Also, porting a game means its intended use has expanded beyond its original platform, so usability tools must be implemented to ensure that it can be enjoyed on any additional platforms.

In the port from the Commodore 64 to the TRS-80, the authors had to manipulate the RND function, since it operated differently in Color BASIC. Instead of choosing a random number between 0 and argument X, this version of RND starts with 1, so RND(1) would only produce 1. Therefore, the authors had to change the function to RND(0) in this port.

Esoteric languages are programming languages created to study the aesthetic complexities of code itself, and aren't use for functional means.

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
Michael: I feel that a good port in game development is one that maintains the core design philosophies of the original product while still adapting to the needs of the new hardware. For me personally, a port is made or broken based on the way that control schemes are transferred over. Although control schemes can easily be altered in a different menu to be more comfortable, the port should still recognize the priority of actions the player will be taking. Obtuse methods of doing a task that would otherwise be simple on an earlier version would make the port a bad port for example. 

One of the changes that authors made in the Perl port of 10print is using two backlashes instead of one when running the line of code itself. Although the Perl port is still able to recognize what is a slash or backslash based on the random number generated, the code is restructured so that the slashes are actually replaced with two slashes. The reasoning behind this change was that Perl's graphical system had an awkward method of kerning the letters when printed. When 10print would run, the slashes would match up in different ways. 

An esoteric programming language is one that finds a unique yet often inefficient way of writing code. The purpose of these languages is likewise not to promote conciseness or efficiency, but to make a statement about the ways in which code is already written in a traditional setting. 

***
Kenrick:

In game development, I believe a good port is one that preserves the core gameplay and philosophy of the original game, but optimizes for the merits/demerits of each medium. For example, a good PC port would take advantage of the PC’s superior processing power by providing higher fidelity graphics, and a console port might reinvent its UI/HUD with more wheel selection elements, which make more intuitive sense with an analog stick control scheme.

In the Applesoft BASIC port, PETSCII diagonal-line characters don’t exist, and therefore \ and / have to be used to form maze walls instead. The arithmetic involved to generate the 50/50 between a \ or / is also more complex, because the ASCII values are not adjacent.

Esoteric programming languages employ unique and often inefficient methods of writing code. These languages are generally not designed for utilitarian purposes, but are rather a study on the aesthetics of code and experimenting with the boundaries of its capabilities.

***
Jack:

In my opinion, a ‘good’ port should retain the essence of the original game. For artistic games that strive to deliver a cinematic or narrative experience to its players, the control scheme may not be as important, and should be adapted to better fit the platform. However, games in other genres may have been designed to deliver different philosophies and experiences to the player. I believe that it is rather subjective, but it should strive to ultimately deliver similar emotional experiences as opposed to physical ones.
 
When porting 10PRINT to the Apple II, they had to change the way that the code selected the “/” and “\” characters due to the differing ASCII values of these characters. Since they are no long adjacent (having instead the vales of 47 and 92), the code must select a random number (between 0 and 2), truncate it to either 0 or 1, then having it multiply by 45 then adding 47, resulting in either 47 or 92. 

An esoteric programming language is one that does not focus on the utility or efficiency of its language. Rather, it serves as a means to experiment with the limitations and aesthetic design of code in itself. 

***
Loren:
<p>1. This is hard, because you're essentially asking "what's the most important part of a game?" Simplistically, gameplay is the most important, with an emphasis on mechanics.</p>
<p>2. In coco, the numbers for the sides of the maze were not one apart, so they had to make the math 45*(1/0)+47.</p>
<p>3. Esoteric languages are ones that are made with the idea of challenging our understanding of how coding languages function/could function.</p>

***
Justin:
I believe a good port has two qualities. The ported game’s system and logical process is simple enough to bring into a new program. And the new programs constraints and tools can help imitate and simplify the original code. 

While using Perl and Javascript, the authors realized that the kerning, space between the character, varied between different combinations of backslash and slash. They found that the characters valued at 9585 and 9586 could be used to make the maze instead. 

Esoteric programming languages are not used for efficiency or actual coding, rather they help explore new coding methods and help discuss the idea of coding itself. 

***
Mike:
What makes a port considered "good" is a strictly non-binary matter. Depending on the perspective and approach, a variety of different ideologies and methodologies might be considered as the right way to port. Ports might have a number of different, equally valuable approaches, including: to carry over the code in a way that is closest to the original format as possible; to reinterpret the code as one reinterprets a language in translation; to recreate the code in a more efficient or practical manner.

When porting to the Perl language, the authors swapped the traditional ASCII backslash and slash characters with the Unicode 9585 and 9586 characters (which are represented as extended forwards and backwards diagonal lines). The classic backslash and slash did not extend to the corners of their allotted character space on-screen, leaving unappealing spacing between the lines in the mural. The port's 9585 and 9586 characters, on the other hand, extend to connect with one another. This change was made to give a closer simulation of the original Commodore 64 printing of the line.

An esoteric programming language is one considered outdated or less efficient. Modern and more efficient languages have come to eclipse these older formats. The authors describe esoteric languages as having a unique capability of providing a foil for contemporary languages, revealing a perspective, cultural context, and alternative way of thinking about code as a whole.