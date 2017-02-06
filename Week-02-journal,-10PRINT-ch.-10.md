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