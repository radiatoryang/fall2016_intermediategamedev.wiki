### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in ~100 words:

- what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
- summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
- what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

***
add your ~100 word response below; don't forget to SIGN YOUR NAME
***
Spencer:

1. The number 10 indicates the line number that will later be used by the GOTO function. It comes from BASIC where editing and reassigning line numbers was more difficult, so numbers were created in increments of 10.

2. 10PRINT randomly chooses either the number 205 or 206 and converts it into its character representation, either a forward slash or backslash. The program ends with GOTO 10, causing it to endlessly repeat and create an interesting pattern that takes up the whole screen.

3. Whereas platform studies concerns the physical hardware or the OS that code will run on, software studies examines code in a much broader context, considering its cultural and societal implications as well as its empirical function.

***

Rahul:
1. It is the line number that allows people to have the code go back to a specific line and to edit the code once its off screen. Not needed now because of scrolling and attaching labels to a specific line.
2. It generates a random number between 0 and 1 which is added to 205.5. Resultant float becomes either 205 or 206 in int, which makes PRINT output slashes. This is looped.
3. SS=studying a process and cultural context, more abstract than a specific code. PS=studies the hardware/OS/virtual machine that a code runs on. Relevance?Not sure until I read more, but it's always nice to know where what I'm doing comes from. Good perspective.

***

Kenrick:

1. The 10 indicates the line number of the program, and it is convention in BASIC for the first line to be labelled 10. Because we now have access to scrolling full-screen editors, this notation is no longer needed.

2. 10PRINT generates a maze using the slash and backslash characters, whose numerical representations are 205 and 206. RND adds a number between 0 and 1 to 205.5, which gives the program a 50% chance to produce either / or \.

3. Software studies employs a macro view of code, including its form and cultural contexts, and looks at code in general rather than specific programs. Platform studies are more of a microanalysis of lower-level computation and the platforms on which code is run. I think game development generally focuses more on higher level programming, so software studies may be somewhat relevant but platform studies seems to be less so.

***

Aleksei: The function of the “10” is the 10Print code is to indicate the line number in which we are currently writing code. This practice is used to reference and access information in specific lines. It was particularly useful when wanting to edit a program in conjunction with a line editor. However now that we have access to scrolling full-screen editors, these conventions are no longer required.

The 10Print line of code will add to the number 205.5 a random number between 0 and 1. That number will then be converted in an integer thus becoming either 205 or 206. In the character set these numbers represent are: \ or / respectively. These characters would be displayed and the code would be repeated indefinitely. The final result would be a maze like structure.

Software studies will focus more on the code written and its purpose. We want to understand the reasons behind the specific choices made regarding how the code was written and what problems it solves for the user. Understanding the code can be helpful for game development as it can give us a better understanding of the tools we are using and what language could be best suited to solve our particular problems.
Platform studies will be more centered towards hardware. We would want to understand the limits of the hardware and, once again, the choices made when defining its purpose. This can be important when trying to determine to what extent we can push the system (with our games).

***

Junege

1. The 10 in this line of code refers to the line number. The GOTO command refers to the number labeled 10, and doing this allows users to go back to an earlier line of code and add/edit as needed. We do not need line numbers in modern day coding as we can now access any line by just clicking on the interface. In this case GOTO 10 would repeat the line that was just executed. 

2. The 10 PRINT line of code generates a bunch of / or \ symbols to generate a maze. The random symbol is to generate a number between 1 and 0 which is added to 205.5. The .5 will either become 205 or 206 which corresponds to \ or /. PRINT is to print the characters, obviously. The line of code is then looped endlessly. 

3. Software studies seems to be a holistic understanding of how code works and outlines what kinds of problems code can solve for the user, and it seems to be a more complex and have a 'higher abstract level' of understanding, as well as investigating how code acts in our culture. Platform studies seems to focus on hardware and what it can achieve in relation to code as well as the systems' capabilities. It seems lower level. Both seem important to game development as we must understand both the limitations of our systems and how it affects our coding. 

***

Jack:

1. The “10” is a conventional starting line number in BASIC. Rather than numbering it in increments of 1, doing it in 10 allows for additional lines to be added in the future. However, since we now have scrolling, full-screen editors, this notation has been deemed unnecessary. 

2. The code works by adding a random number, between 0 and 1, to 205.5. Since the numbers 205 and 206 represent the slash and backslash characters, the random number generator will have a 50/50 chance of producing either character, creating an infinite, maze-like pattern until otherwise stopped.

3. While software studies tend to focus on the ‘big picture’, emphasizing in the abstract processing, form and context of code, platform studies narrow it down to the specifics of hardware and operating systems on which code actually runs. I believe that both are equally important in the realm of game development. While designers may focus on software studies, development teams should also seek to understand and optimize the “lower computational levels” of the platforms. 

***

Justin:

1. The number 10 refers to the line number in which the code was most conventional in terms of editing the code later. This code is no longer necessary because of the use of full-screen scrolling in editors. 

2. 10PRINT randomly chose a number between 0 and 1 and added that value to 205.5. This final number would then determine whether the code generated a slash or backslash character and the end result of this running multiple times was a maze-like structure. 

3. Software studies focus more on the general impact of coding and how it helps societally and culturally. Platform studies delve into the specific hardware and OS that the code will run on. Both of these are equally as important in game development. In the design process, it is important to know what the code will do to the audience and how to make it better making software studies important. Making the game much more efficient and feel better is in the work of platform studies. 

***
Michael:

1. The function of the 10 was to allow coders to return to previous lines of code and edit it where needed. This functionality isn't needed anymore because modern editors allow the user to scroll through the entire code in order to access different parts of it. Even before this accessible, other editors allowed simple labels to be used to highlight key lines of code.
2. The 10print line of code creates a randomly generated maze-like structure made up of forward and backslashes. This is accomplished by adding a random integer between 0 and 1 to the number 205.5. In the context of the Commodore 64, 205 and 206 represent \ and / respectively. Therefore, when rounding up to one of these numbers by adding a random positive integer less than 1, a maze is created based around these two symbols. 
3. Platform studies looks at the hardware of an operating system and how coding affects each element of hardware differently. Software studies, on the other hand, pertains to the understanding of code not just from a technological perspective but a cultural perspective. Software studies allows us to understand how and why understanding of code changes as technology advances. Both are important in regards to game development because platform studies helps identify the strengths and limitations of the hardware we are using, whereas software studies looks at why these changes occurred to begin with. 

***
Max:

The “10” in 10PRINT serves as a line number. When programming BASIC on the C64 it was convention to use ten as a unit of increment, as it allowed for individuals to edit the program by “inserting” additional lines in between the increments, regardless of the current display. Unlike modern computers, the C64 lacked a scrolling editor, meaning that editing earlier code required this practice to accommodate the possibility of inserting line numbers, even late into the program.

10PRINT converts the sum of 205.5 and a randomly-generated number between 0 and 1 into an integer by rounding up or down, subsequently displaying a character corresponding to either 205 (sum<206) or 206 (sum>206). This process is then repeated, forming a pattern.

Software studies investigates processes such as function or even cultural contexts of code, while platform studies examines how platforms embody specific ideas about computation, and the implications that this has on code. Both are relevant to development, as both the implications of our work and the way our work is touched and shaped by our tools is integral to the identity of our work and the ideas that are communicated through our games.

***
Mike F.:

1. The function of the "10" is to allow the coder to have leave open lines for code to be slipped in later on. BASIC was incapable of shifting the lines of code up or down, unlike modern scripting tools that perform this task easily. The ten lines ensured that the coder could come back and fix an issue without overwriting other important lines.

2. The code takes the number 205.5 and adds a randomly selected value between 0 and 1 to that number; the new number then gets truncated down to 205 or 206, depending on what value was added. The 205 and the 206 get represented by "/" and "\," thus giving a 1/2 chance for either a / or a \ to appear onscreen to create a procedurally generated digital mural.

3. Platform studies places a focus on hardware and code performing tasks and functions (like the role of the game engine engineer), while software studies takes a sociological and cultural approach to the implications and context that code language resides in. I think the two are relevant to game development in the way they mirror the duality of the vastly technical, multidisciplinary side of game development, and the abstract and conceptual side of game design.

***

Braden:

The first "10" names the line number so it can be referenced by the GOTO statement to create the program's loop. Apparently someone wasn't fond of this freedom of control flow, so today we use languages with more rigid control structures such as while loops.

The program is one line, line 10. Line 10 prints either character 205 or 206, each with 50% probability, and then runs line 10 again. The random function generates a float between 0 and 1. Any value between 205.0 and 205.99.. will round to 205, and any value between 206.0 and 206.99.. will round to 206. Thus 205.5 is chosen to give the two characters equal probability of being printed.

Software study: focuses on the implications of what code is doing in the real world. Platform study: focuses on how a platform shapes the kind of software that can run on it. Both are important. The content of your game is what the player experiences, and the platform determines how they experience it.

***

Evan:

In BASIC, 10 is the first line. This is so that if more code must be added between lines, there's space for it. We don't use this anymore because technology has moved forward, and we can simply add new lines if we need to edit in more code.

10PRINT takes the number 205.5 and adds a random number between 1 and 0 to it. The end result of this is a maze made out of / and \ characters which continues to generate infinitely (as the line of code loops back to its start after finishing).

The primary difference is that software studies focus more on programs written for various hardware, while platform studies focus on the hardware itself. While these both involve the study of code, the nature of that code changes. I think how relevant platform studies are to game development really depends on the developer's area of focus. Certainly, there's value in understanding how a platform works; that said, it's certainly not essential. I can make a game just fine using Unity without understanding how Unity itself was coded.

***
Loren:
<p>1. the 10 stands for the line number so it can refered to other places in the code, and we don't do this anymore because our editors(?) do it for us.</p>
<p>2. Randomly generates one of diagonal line by using their ASCII number, where the option is either 205 or 206. the range of the random number generator is 0<=x<1, which provides a decimal that is added to the 205.5, which all get truncated later leaving either 205 or 206.</p>
<p>3. Software Studies focuses on how coding is influenced by culture, while platform studies is more about the operating system and other less removed aspects of a computer. I think this relevent to game development, because it's forcing us to look at how our code works not just inside Unity. </p>