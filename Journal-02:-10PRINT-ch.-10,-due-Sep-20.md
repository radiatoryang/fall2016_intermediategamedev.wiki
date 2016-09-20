### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in ~100 words:

- what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
- summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
- what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

***
add your ~100 word response below; don't forget to SIGN YOUR NAME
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

Evan:

In BASIC, 10 is the first line.  This is so that if more code must be added between lines, there's space for it.  We don't use this anymore because technology has moved forward, and we can simply add new lines if we need to edit in more code.

10PRINT takes the number 205.5 and adds a random number between 1 and 0 to it.  The end result of this is a maze made out of / and \ characters which continues to generate infinitely (as the line of code loops back to its start after finishing).

The primary difference is that software studies focus more on programs written for various hardware, while platform studies focus on the hardware itself.  While these both involve the study of code, the nature of that code changes.  I think how relevant platform studies are to game development really depends on the developer's area of focus.  Certainly, there's value in understanding how a platform works; that said, it's certainly not essential.  I can make a game just fine using Unity without understanding how Unity itself was coded.

***

Braden:

The first "10" names the line number so it can be referenced by the GOTO statement to create the program's loop. Apparently someone wasn't fond of this freedom of control flow, so today we use languages with more rigid control structures such as while loops.

The program is one line, line 10. Line 10 prints either character 205 or 206, each with 50% probability, and then runs line 10 again. The random function generates a float between 0 and 1. Any value between 205.0 and 205.99.. will round to 205, and any value between 206.0 and 206.99.. will round to 206. Thus 205.5 is chosen to give the two characters equal probability of being printed.

Software study: focuses on the implications of what code is doing in the real world. Platform study: focuses on how a platform shapes the kind of software that can run on it. Both are important. The content of your game is what the player experiences, and the platform determines how they experience it.

