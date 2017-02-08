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

***

Nick:

Software studies as stated in the reading are more geared towards not as much the execution of code within a program but instead how the execution enfolds and how the system interprets the code across a potentially larger variety of systems.  Platform studies is about how code is executed on certain systems and how different systems will interpret the code.  This is relevant to game development because it is useful to know how the code in one system will be interpreted in another and how the code will flow from different programs.

The function of the "10" in 10Print code is to represent the line numbers for each set of code such that if the programmer wishes to go back and look at certain lines or certain sections of code in increments of 10, he/she can easily do so.  We most likely do not use a similar process today since this is a very outdated method and would not lead to the greatest level of efficiency in coding as well as the lack of necessity for line numbers already integrated in lines of code.

10Print works by going through lines of code line by line in increments of 10.  Each separate line has a function written right after the line number in counts of "10" and that function will determine the outcome of the line of code.  The "1" in the RND function is to produce the same output of the RND function when it is called.  The number 205.5 is thrown in there to show that all math in BASIC is done with floating point numbers and that the program simply rounds up or down. 

***

Sam:

Software Studies is a higher level of abstraction of the code that focuses on the function, form, and cultural context of the code. Platform studies is a lover level study focusing on the computation levels the code runs on such as operating system and platforms.

The 10 in the code represents the line number of the code that will execute. They go in multiple of 10 to allow for more code to be edited in between. I would guess the reason this practice is not used today is because we've advanced past needing to use it. We can edit code and the line in which they run will adjust itself. 

The program prints character 205.5 repeatedly, which actually responds to both \ and /. This is because it is exactly halfway between 205 and 206. The 1 tells the program which seed to use so it runs the same on every computer. 

***

Simon:

Software studies attempts to think of code within a cultural context, as well as the traditions and best practices that led to the code being written the way it was. I understand platform studies to be more worried with the technical history of what the code was running on, and how that effects the way the code was written. 

The 10 in the 10PRINT code is there to indicate where this line of code was within the program. The Commodore64 did not allow you to scroll up to access code you already wrote, so the line markers are there to allow a programmer to edit code they've already written, or access parts of the program that are not visible on the screen. 

RND(1) makes the program pick a random number between 0 and 1, which when added to 205.5 will either result in the program displaying a \ or /. These characters are set to specific integer values, 205 and 206. BASIC always rounds down so if the RND(1) value is less than 0.5 the computer will truncate 205.5 to 205, but if the RND(1) value is greater than 0.5 it will truncate the value to 206. 

***
Kate Smith:

Software studies focuses usually on applications and whole pieces of software, such as games, rather than zeroing in specifically on lines of code. Platform studies focuses on the physical computer side of the equation, including the hardware system, operating system, and virtual machines used to run code. This is definitely relevant to game development, since we develop our games as pieces of software to be run on hardware.

The “10” in the 10PRINT code stems from the conventional line numbering system of the time, where lines were numbered in increments of 10 so that additional lines can easily be inserted if need be. I assume we don’t use this today because in all the coding languages I’ve studied, the number of the line doesn’t seem to affect the code all that much (at least the way we write code today).

10PRINT prints the characters ‘\’ and ‘/’ over and over again, choosing which to print based on a pseudorandom number that comes from a seed based on aspects of the computer. The 1 in the RND function tells the program to use the current seed to generate a random number, and 205.5 is right between ‘\’ and ‘/’ in ASCII characters, so the 10PRINT code then tells the computer whether to round that number up or down depending on the random number generated by RND.

***

Molly:

Software Studies, as I understand it, analyzes code, but focuses more on the cultural meanings and understanding processes involving code, rather than focusing on specific code. Platform Studies concerns itself more with the computers and operating systems and such that code runs on. This is certainly relevant to games, as we program our games with a certain understanding of the processes uses to write that code, and we program our games to run on certain pieces of hardware.

The 10 in 10PRINT is the line marking, a way to tell what line the code is being written on, allowing for easy branching and editing of code in BASIC. We have easier and cleaner ways to do such things in modern code programs, so manually inserting the line number isn't necessary anymore.

10PRINT prints the characters \ and / over and over again until it's stopped. 10 is the line number, PRINT tells the code to print the results to the screen when run, RND(1) produces a random number between 0-1, the number 205.5 when added to the result of RND(1) determines whether or not 205.5 will round down to 205 or round up to 206, and CHR$ then turns numerical code into ASCII, turning the result of 205.5's rounding from 205 to \ or 206 to /.

***

Gabe:

In brief, software studies is the analysis of code and software in any context for its cultural meanings. A simple software studies analysis of any code would be to say spaces in the code, despite rendering no meaning to the computer itself, highlight the nature of code still needing human sense in its design aesthetic. Platform studies is the analysis of more abstract code constructs in terms of how they can achieve goals given the constraints and offordances of a platform context. How platforms and code mutually influence each other, to my understanding.

the 10 in the 10print program is a line marker. Why it's 10 I believe is convention, normally code would be written in BASIC with line markers incrementing in 10's. Also editing controls were more constrained such that scrolling through your whole code was difficult, so referencing specifically like this made sense. We don't use markers like this today because our tools have advanced.

10Print works as such. Beginning with it's line marker, it then states PRINT which outputs the argument that follows to the screen, in this case being the character on the keyboard associated with the number given inside CHR$(). In the program this number is between 205.5 and 206.5 since the RND(1) statement inside CHR$() is adding the current seed of the computer to 205.5. These numbers correspond with either \ or /, which becomes what the program outputs. the semicolon after the statement indicates it should be printed directly after the current displayed string, and the colon indicates an entirely new statement, GOTO 10, which loops the program by executing line 10, the line of the program. The reason the number is 205.5 specifically is that since RND(1) outputs a float between 0 and 1, .5 is your midpoint, therefore half of the time the result added is a number either above or below 206. Final result is a maze pattern endlessly printed to the screen and being added to.

***

Turner:

Software Studies and Platform Studies fall under an umbrella of the recently named “Critical Code Studies,” or CCS.  CCS looks to understand the social, political, theoretical, and historical implications that come about from looking at the human significant choices in code in the form of variable names and comments.  Software Studies seeks to understand this code at a software higher level, looking amongst applications and vanilla software.  Platform Studies looks at code at a much deeper, machine oriented level, were much of the same human influence from the computer's era can be observed.  I do not believe Software Studies or Platform Studies to be decisive in our understanding of code as Game Designers and I question its application.  However, as the world progresses to a more technology driven society, I see that this topic will grow as younger generations look at our older generations first baby steps into computer technology.

Back in BASIC versions of computer coding and software development, it was common practice to leave space before and after the start of code.  The purpose of this was so that new lines of code could be inserted and added before the starting line or after.  BASIC code would not allow for changing lines of code without starting from scratch, which is why it was common practice to leave “10” and later “8” as the starting code line.  The number “10” in this code represents this line space.  We don't do this anymore because the software that we use to develop and test code has evolved to human needs.  The code is malleable until it is finally built and ported

The program prints '\' or '/' depending on if the program rounds down 205.5 + 1 or 205.5 + 0 based on RND(1). (206 prints one, 205 the other.)  RND(1) chooses either 1 or 0 and adds it to the number, giving the print function its “direction.”

***

Tyler:

Software studies focuses on functionality and processes of programs, while platform studies investigates the lower architecture on which those functions rest, such as an operating system or a hardware system. Taking the essence of these as lenses seems like it would be helpful—while we often think so much about the function of our games and how they work, we tend to forget about their platform context—what does this game engine do best? what is different about playing on a PC? what do we need to do differently to make the VR integration feel natural?

The 10 in the 10PRINT code provides a line number for the function. It’s used as an easy reference for programmers to navigate their code when scrolling is limited. It seems like now we have programming environments that manage organization and line numbering better for us, and we have other ways to loop the same line of code.

The 10PRINT code prints either a forward slash or back slash (/ or \), then repeats. The 1 in the RND function is the max float that can randomly be chosen, so between 0 and 1. Because the number will be between 0 and 1, the number can be between 205.5 and 206.5. 205.5-206 (non-inclusive) will round down to 205 and generate the back slash when it is input into CHR$(). 206-206.5 will round down to 206, generating the forward slash, so they have an equal chance of being printed.

***

GRANT:

Software studies takes a look at the code itself, understanding how functions and statements work together and how the code can be understood in a cultural context. Meanwhile, platform studies looks into the hardware, virtual machine, and operating systems that said code is run on.

The purpose of the 10 in 10Print is meant to help space out the lines in case people wanted to add lines of code in between during program development. This was also common in writing books and magazines at the time. However, the line numbering would become problematic, especially with the RENUM extension since additional lines could ruin any meaningful or deliberate code line placement, for example, if the code needed to run at specifically line 100.

The code will generate a maze of characters on the screen by taking a numerical value and printing the corresponding character, running endlessly because of the GOTO 10 statement. It will print either / or \ because of the 205.5 + RND(1), which will round to either 205 or 206 due to how floats are truncated into integers. 

***

Easton:

The difference between software and platform studies is what aspect of computing each one focuses on. Software "investigates processes," meaning they look at the systems within code, but they also explore more abstract concepts related to programming such as the way the code is written and how writing code changes as culture does. Platform resides at a "lower computational level," exploring the way code runs on machines. Both are crucial concepts to game development and game design, as they serve as the foundation for not only understanding what a computer can do, but what people can do with computers.

The "10" is a line number. At the time in BASIC, it was THE number to use ngl. It allowed programmers to access previous lines of code as there was no ability to go back in BASIC on the Commodore64. Today we are truly #blessed to have the ability to scroll through code much more efficiently and access and edit lines without needing to reference the line number of our code. It was a necessity at the time it was implemented, but an outdated method in today's context.

The 10PRINT code decides “randomly”(computers can't be random amirite?) between 1 and 0 and adds that to 205.5 to discern which character(between / or \) to print. The 1 acts as the range to choose from (between 1 and 0) and the 205.5 is the value between the (205)\ and (206)/ characters.

***

Ben H:

Software studies looks at the function and processes of specific programs in order to understand cultural context.  Platform studies looks at the machines and environments upon which programs are built in order to glean cultural insight.  This is relevant to game development because understanding the constraints of the platforms we use can help us determine the scope and impact of the software we write.

10 is an identifier for that specific line of code. We do not use a similar system today because computers today have more memory and therefore we can edit full documents in realtime. Lines of code no longer need a number id to be referenced because their location is clear based on just being able to view a document.  

10 PRINT decides on a random number between 0 and 1 and adds that to 205.5, which is then rounded to 205 or 206.  The computer then interprets the 205 or 206 as a forwards or backwards slash, prints it to the screen, and then does it all over again in the next available spot.  The 1 is used by the RND function to limit the scope of finding a random number between 0 and 1.  205.5 is there to ensure if RND produces a number less than .5 then it will be rounded to 205 and other wise it will rounded to 206.  205 and 206 correspond to the characters we wish to print on the screen.

***

Duy: 

Software studies covers the functional and general side of code, and includes the study of processes, function, and form, as well as the cultural context and usage of such codes. Platform studies focuses on the underlying computational level that code uses to run. It studies the hardware, the operating system, and how the design of platforms influences the creative use of code. It’s relevant to game development, as we often have to simultaneously consider the functions and outcomes of our code as well as the execution of it.

The “10” in the code is the line number in BASIC programming, and it allows for additional lines to be inserted if needed, and acts as an anchor for the code to loop. We don’t use it anymore because we now have access to a scrolling full-screen editor and much more versatile methods.

10Print code produces the characters “\” or “/” depending on the value returned by the function RND. The “1” is an argument plugged into the RND function, which will always produce the same result of 0.1855~, which will then be used with the floating point number 205.5 to produce either 205 or 206 through the process of truncating. Ultimately, the characters are printed out at an even probability to create a complex and deterministic maze.

***

Josh:

Software studies is the practice of engaging with code and programming on an aesthetic and cultural level. Rather than treating code as a strictly technical, scientific artifact, it treats it as a very specific reference to the context in which it is created. Platform studies is the process of looking at hardware and how its specifics shape the development of code. For example, platform studies would deal with how the design of games made for the Atari 2600 would categorically differ from those made for the Sega Genesis. Both are relevant to game development, as the history of games follows the history of technological development. Any code written for older games must be considered in their contexts.

10 is a common line marker for Basic, and is used to reference specific points in code. For example, the common "goto 10" refers to the code segment that would function as a loop. Given that all games are coded as loops to some extent, the phrase "goto 10" is an iconic phrase that evokes game development, especially before the emergence of more comprehensive tools and engines.

The 1 in the code sets the boundary on the scope of what the RND function can output. In this specific code fragment, the developer wants to output one of two characters, either a '/' or a '\'. In order to do that, the code is set to output a character whose code is either 205 or 206. The base number is set to 205.5, then a random number is added to it in order to create the variance. In order to guarantee that the only two possible outputs are '/' and '\', the random function needs to be limited to outputting either a 0 or a 1, thus the 1 in the code.

***

Matthew : 

Software Studies studies the higher level, abstracted process of designing software -- the patterns used, the processes, and cultural context in which software is developed. It does not specifically focus on the code that is being written. Platform studies is kind of the opposite. It is the study of low level architecture and systems that software run on but does not investigate the code of software that is being run.

They are definitely important to digital game development and design. As games are software that is designed, has a cultural context, and lots of debate regarding patterns and best practice, it definitely is relevant to look at software studies. Additionally as all digital games are run on some type of hardware, it is important to have some type of understanding of the system that your software is being run on and the technologies that allow for your creations.

The 10 represents the line number as most code was reference by line number rather than abstract tokens that we have now. so GOTO 10 recursively calls the code on line 10. The 1 in RND returns a pseudorandom floating point number between 0 and 1. Its pseudorandom because the same sequence of numbers will appear each time a given input is entered but it appear random to the human eye. The 205.5 in addition to the pseudorandom value will round to either 205 or 206 which combined with the $CHR function returns a single ASCII character (either / or \). 

***
Kas:
Software studies acts as a category for what machines use to think and breathe, what generally humans create to allow machines and computers to function. There are many different purposes for software, but the only way to create and study software is to first create a platform, a device, a machine that can run the software and understand it. In some ways, both categories of study are equally vast and complex. In relation to the human mind, the brain itself is the platform and the software is thought, or language, or communication between neural networks.  In game dev, we must understand the platform before we can begin to communicate with it. Although Unity is in most senses software, for us it also acts as some type of platform.  Yet an engine only tries to emulate the identity of a platform, when at its core it is a complex software that runs on the platform of a personal computer.
10 in 10PRINT has to do with line numbers. At the time, the platform used necessitated manual line numbering, whereas currently our target platforms and software number the lines of code for us.
The number 205.5 acts as the base upon which the RND(1) randomly adds to (either adding 0 or 1). It then rounds and prints either 205 or 206 as an ASCII character, endlessly printing \ or / until interrupted.
