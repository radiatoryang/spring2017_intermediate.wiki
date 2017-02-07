### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in ~100 words:

- what is the difference between software studies and platform studies? is this relevant to game development? why or why not?
- what is the function of the "10" in the 10PRINT code, why is it there? why do you think we DO NOT use similar practices today?
- summarize briefly how the 10PRINT line of code works, in 1-2 sentences. what does the "1" in the RND function do? why is the number 205.5 in there?

***
add your ~100 word response below; don't forget to SIGN YOUR NAME
***
Marcus:

Software studies looks at software as a functional and aesthetic object, analyzing it as both something made to serve a purpose, the way it serves its purpose, and the cultural and personal contexts that led to its creation.  Platform studies looks deep into the layers of abstraction to break apart the nature of the machines that software runs on.  This difference is relevant to game dev because as we build our games, we have to make a lot of decisions on how to build it.  When we do, we must take into account not only the technical effects of our decisions, but the impact they'll have on the work's audience.

The 10 is a line marker.  Its primary purpose in the code is to give the GOTO command an anchor so that the line of code can loop indefinitely.  We don't use JUMP commands and line markers like this anymore because they cause a lot of bugs--they're far more static than any piece of code in development, so many changes made to the rest of the code require updates to the jumps.  Formal loop structures (for, while, foreach) or recursive techniques are far more versatile.

Until it is interrupted manually, 10PRINT repeatedly prints the characters '\' and '/', alternating between the two randomly.  The 1 argument tells RND() to use the current seed, so this program run on any C64 at any time will produce the same pattern.  Since the two characters printed are ASCII-encoded as 205 and 206, RND() returns a float between 0 and 1, and BASIC casts floats to ints through truncation, adding 205.5 to the result of RND() makes it so that the program alternates between \ and / with even probability.
***

Cameron: 

Software studies are focused on the goal of software, how well it meets that goal, and the means by which is accomplishes the goal. Platform studies look at the goal from a wider perspective, concerned with how to meet the goal regardless of the platform it is running on. Both are important to game development. Different platforms have different technical requirements and different platforms have different audiences which affect the games overall design choices. 

The 10 used to be a commonly used line marker, which provides the GOTO command with an anchor and allows code to be looped until interruption. We no longer use it because while and for loops are far less buggy, both in syntax and logic. 

RND(1) sets the program to use the current seed, allowing for the same pattern regardless of platform. It adds 205.5 so that that it prints either the / or \ character with the same probability. 
***

Snippy 

The difference between software studies and platform studies:
* Software studies: looks at processes, function, form and cultural context at a macro level
* Platform studies: focuses on the lower computational levels - the platforms on which the code runs, and how the specificity of different platforms change the creative production of systems and code

The 10 in the 10PRINT code is the starting line number in BASIC, as most of the programs in the Commodore 64 start with line 10. Line number allow for convenient insertion of code without messing up the line numbers, and also let the programmer return to an earlier part of the program, as Commodore 64 does not allow scrollback.
We do not use similar practices because we have scrollback functions. Bless.

The 10PRINT line of code reads: **10 PRINT CHR$(205.5+RND(1)); : GOTO 10**

The code basically prints the PETSCII characters number 205 and 206 alternately, and because of the way PETSCII is set up these two symbols also duplicate to 109 and 110 as well. The function RND (1) will return a float between 0 and 1, which will be added up to the 205.5 and rounded either up to 206 or down to 205. Both numbers are produced with equal probability, thus the pattern is drawn. 


