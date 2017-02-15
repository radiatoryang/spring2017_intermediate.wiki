JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

***
add responses below

***
GRANT:

1. A good port in game development maintains the original games interface, usability, and aesthetic design. The game's playability shouldn't be hampered between ports. The controls should be sensibly mapped between consoles and its functionality must not be lost or changed when translated. If the player has the respective system for that port, the port should be well done enough that the player won't desire an entirely new system just to play the game.

2. In the Perl port of 10 Print, the code uses Unicode 9585 and 9586 of the PETSCII characters. This decision was made in order to better simulate a maze on screen. The original and Apple II versions of the code had back and forward slashes that didn't fully extend to the limits of their character space, losing the aesthetic simulation of the maze. These new sets of characters connect on the screen, helping the maze illusion.

3. Certain languages strive for minimalism so that they can be used universally while also utilizing the least number of constructs possible. For example, Brainfuck possesses only seven commands that each correspond to punctuation characters.
***

***
Matthew

1. A good port maintains the integrity of the original code. It is up to the programmer to determine what gives it its integrity originally which will always be a biased response. It could be the readability, the functionality, the aesthetic outcome, the interface, the usability, etc. The phrase it “is dependent on the dissolution 
of the translator’s ego: an absolute humility toward the [code]" was a good way to put it.

2. One change they had to make was the characters to use since the same slash character was not available on all platforms. The Perl code they used to exhibit the effect other characters made on the program was substantial. Not only did it drastically change the aesthetic output, it also greatly affected the way the code was written and it's aesthetics/readability.

3. Esoteric Programming Languages are used to explore the limits of programming languages, their design, and the ability to express through the language itself and not necessarily its output. They can be artistic in and of themselves.
***

***
Nick

1. A "good" port in terms of game development is when a game's central focus and concepts are retained accurately throughout the entire program.  A good port is one that can fluidly and efficiently transfer all means of aesthetics, controls, and interface that the player will be receiving on the other end in a near identical fashion that they would experience on the original platform.

2.One change made from 10Print to a separate platform was the change in usage of character 9585 and 9586.  These two characters were also diagonal lines that were adjacent to one another similar to the characters on the Commodore 64.  Thus were also capable of producing the maze but with a far greater aesthetic look to it since they could completely encapsulate one another to give off the look of a "close" gap.

3.Esoteric programming languages are those that involve some of coding's more aesthetic properties.  They exist such that programmers can pay special attention to the aesthetics of their code instead of other values.
       
***

Simon

1. A good port, in the context of game development, is when a game is playable in a state that feels like the original version, or in some cases feels closer to the intention of the original development staff. One example would be Space Invaders, as the original version's hardware was what caused the game to speed up upon enemies dying. A good port would keep this feature intact, despite it arising from a bug in the original hardware. 

2. The Color Computer used the RND function differently, so in order to port 10PRINT to Color BASIC the authors had to input a different seed into the RND function to replicate the function of the original program. 

3. Esoteric programming languages highlight the aesthetic qualities within code, and try and push programming language design to the extremes. Brainfuck looks really interesting, and I'm curious to see which 7 functions they chose to include. 

***

Turner

1. A good port retains the mechanics and rules of the game while modifying the art (through texture resolution and polygon changes) and the code, to best run on a new system swiftly and efficiently.  The reading mainly focuses on the coding aspect and translation of it, however, the ultimate goal of all ports remains the same: a copy of the original gameplay experience.

2. Because of the lack of a universal slash character on different computers, when the Perl was ported, it used two new characters to better create the maze on screen.  The new characters were the PETSCII, Unicode, 9585 and 9586. Because of this change, the maze design appeared differently on screen as the lines became more "solid" on the platform, amplifying the effect of the original maze design.

3. Esoteric code is an uncanny collision of artistic expression and technology.  The codes themselves are not very practical (which is why they are unknown and unused).  However, they have the ability to be quirky, weird, or abstract.  One such language is "Piet" which uses bitmaps making the code look like abstract art.

***

Kate Smith

A “good” port in game development is generally held to be one that keeps to the same feel as the original game. Though through porting, controls and graphics may change, a “good” port does its best to evoke the same feel as the original.

In their port of 10PRINT to the Apple II, the programmers had to go through a more elaborate mathematical process in order to determine which character to use, ‘/’ or ‘\’ since the characters they needed to use on that system were not adjacent in ASCII values. They had to get a random float of a minimum of 0 and smaller than 2, which was then converted to 0 or 1. Next the value was multiplied by 45 and 47 was added so that the end selection is either the number 47 or 92, the ASCII values for the slash and backslash characters.

Esoteric programming languages are made to not be understood. They are artistic and designed to explore the artistic side of expression through programming.

***

MARCUS:

A good port in game dev -- This is a really tricky question isn't it?  It plays at a tension in what games are viewed as--are they art, or are they consumer products?  If they're art, they shouldn't be changed as to preserve the art's history; if they're products, then they ought to be changed frequently as to give the consumers the best version of the product possible.  In practice, many games do take port time as an opportunity to upgrade or add features, so what does that say about the state of the medium as a whole?

When they moved from a PETSCII language to ASCII languages, the characters they needed to alternate between were no longer adjacent on the table.  Therefore, they needed to change the way randomness was treated within the program.

Esoteric languages are created by bored programmers who want to show off--or, as the book puts it: Esoteric languages are created to eschew typical values like readability, expressiveness, or usability in favor of less common values.  They include languages such as Brainfuck and PATH, which both project programming ideas onto 1-dimensional and 2-dimensional space, respectively.

***

Tyler:

1. A good port in game development would usually be something that maintains the essence of the original—the feel of playing that game. Alternatively, programmers porting a game to a new system might take artistic license and potentially improve upon the original. Through the lens of translation, this is a bit icky and devalues the integrity of an original; however, it begs the question whether or not we see developers of the original as auteurs of something that needs to be maintained or as creators of work to be remixed.

2. In Perl, the authors specified that the program should use Unicode characters to allow it to implement the slashes that cover the entire allotted pixel height. The output was closer to the “maze” property of the original and is aesthetically more pleasing than disconnected lines.

3. Esoteric programming languages are minimal or non-standard languages that exist to look at the coding practice itself. They might strive for a certain look or complicate our ideas of complexity in coding.

***

Josh:

1. A good port is one that, rather than replicating the code of the original work in a different context, recreates the substance as precisely as possible. While originals are certainly flawed, their flaws are worth preservation. In the context of videogame archival especially, a good port actively seeks to maintain all of the properties and feel of the original game.

2. The port of 10Print made modifications to the way that the unicode slashes are spaced along the line, in order to more accurately replicate the original look. While it could have been a valid porting decision not to make this specification, in doing so, they were able to preserve more of what made the original program what it was. The fact that this decision is not strictly a positive one (it is probably more neutral, on the whole) is irrelevant to the fact that it is preservationally valuable.

3. Esoteric programming languages are languages whose creational intent isn't necessarily to be a more efficient means of writing code. For example, Ramsey Nasser's قلب, which was developed as the first programming language whose code is written using Arabic characters. This project serves a lot of political and philosophical purposes, more so than attempting to replace any more common language in daily use.

***

Molly:

1. A good port would be one that accurately and effectively translates code designed for one piece of hardware to a different piece of hardware. For example, the game should ideally feel the same even if the kind of controller changes. I think there's a difference, however, between a port and something like a remaster. Remasters are technically ports, but are usually more focused on delivering an improved version of a game than simply moving it to a different platform.

2. When porting 10PRINT to the Apple II, they had to change the code to use the slash and backslash characters instead of the PETSCII diagonal line characters, since those characters don't exist in Apple II.

3. Esoteric programming languages don't really make sense but push code to its more bizarre extremes in order to view code in different ways, usually artistically and/or aesthetically.

***

Gabe:

A good port should ideally perform just as well as the original on the target platform, as well as feel properly adapted for any changes in hardware or control scheme the port might have required. If the port is the same or better experience as the original, it did a good job.

In porting to PATH, the / and \ characters actually serve direct functions in the code as reflectors to control the flow of the code. Due to the nature of the PATH language, it thus became possible to create a 10PRINT port that produced a labyrinth pattern by literally stepping through a labyrinth in the code. Why they did this, I suppose ultimately because they can.

Esoteric programming languages are any language which has a primary purpose other than being most efficient. These languages are often minimalist, and perhaps achieve some more artistic objective in the very nature of how one would go about programming with it.

***

Ben H: 

1. A good port in game development does not merely make sure the piece of software runs on another platform.  It also takes into account and modifies the game's feel and design so that it can be as close as possible to the original intent and vision for the game.  A good port should ideally involve the original designers.

2. The Apple II port of 10 PRINT has to calculate the unicode value of the character to print differently since the values are different and not consecutive in the Apple II's system.

3. An esoteric programming language is one that does not have the same values of efficiency as more widely accepted languages do.  Esoteric programming languages often value a memory efficiency over human readability.  For the most part I think they as interesting experiments in language design.

***

1. A good port for a game requires the developers to select appropriate input schemes, focusing on usability and not mirroring the controls. For example, porting a game from a controller to a mobile app would involve defining what makes the controls intuitive on a controller and how they can adapt those principles to mobile. A good port as maintains the same or better graphical quality and aesthetic design. The code for a port should be well optimized for the new platform.

2. When they ported 10print to Perl they chose to use the Unicode characters 9585 and 9586 to replace the original Apple II slashes. The new characters extended far enough to eliminate the gap. This made the result look more like an actual maze. 

3. Esoteric programming languages are focused on the aesthetic of the code instead of the output. These languages are usually minimalist either in function or syntax. For example, PATH isn’t able to do much of anything, but the chaotic output serves as a demonstration of the code’s aesthetic. PATH is a useful example of why code is in fact text. 

***

Easton:

1. According to 10PRINT, a good game port preserves the characteristics of the original source and effectively translates them to their new platform. To port a game effectively, the person responsible has to thoroughly understand what features of the program are significant to be conveyed through this new medium.

2. To port 10PRINT to the Apple II, the programmers had to change the characters from the diagonal lines to the forward and backslash characters. The problem with these characters was the weren’t adjacent in their code values. So instead of randomly adding 1 or 0, the program instead randomly multiplies by 45 (which results in 0 or 45 b/c the original value was 0 and 1) and then adds 47 to it, resulting in 47 or 92(the codes for the forward and backslash).

3. An esoteric programming language(also known as “weird languages”) is ~aesthetic~ code. Well, they also mostly try to subvert the standard conventions of computing syntax by developing their own entire design. Ultimately they aim to push the limits of computers and how we perceive our interaction and utility of them.

***

Duy:

1. A good port in game development should have a few key qualities. First, and most importantly, it should be able to keep the game’s functionality. It should be playable and retain all the key gameplay functions when being ported to a different platform. Then, the port should have other important qualities like a usable interface, or the underlying programming to highlight the designer’s creativity for the game.

2. For porting 10PRINT to Apple II, because Apple II doesn’t have the diagonal-line characters, slash and backslash characters are used instead, which have the ASCII value of 47 and 92 instead of 255 and 256. Therefore, the math involved is quite different. A float between 0 and less than 2 is generated through (RND(1)*2), that value is truncated down to either 0 or 1 through INT, and then that value will multiply by 45 and add 47, and the end result is either 47 or 92, which will produce the same result as the original 10PRINT.

3. Esoteric programming languages are new, inventive, and sometimes “weird” languages that works and looks differently, in order to test the limits of programming. Examples of this type include PATH and Piet. These languages are used to essentially achieve a similar set of results but with a different approach, be it minimalism or universality.

***

Sam: 

1. A good port of a game would be able to run correctly across all consoles. The correct sacrifices might need to be made to adjust to different hardware, so a good port would try to compensate for various hardware. A port must be able to run well no matter the hardware. 

2. For the Unicode Perl port of 10PRINT uses 9585 and 9586 to account for PETSCII characters.

3. Esoteric Programming Languages are intentionally confusing to explore the limits of programming languages.  


***


Snippy 

1. A good port should adhere to the specificities of its platform but also produce the same results and experiences as the original. For example, if the 10PRINT is ported onto Perl, it shouldn't matter that the code looks exactly the same as the original code as each port is unique, but it should produce the same pattern as the original Commodore 64 10 PRINT. It should replicate this pattern at the same speed, from the same direction, etc.

2. For the TRS-80, the authors used RND(0) instead of RND(1). That's because the RND command in the TRS-80 takes a random number between 1 and the argument X. So basically it's RND(X) (1-X) instead of RND(1) (0-1). If the authors kept it as RND(1) to be faithful to the original, it would just return 1 as a result, and (pseudo)randomness is no longer possible to create the pattern.

3. Esoteric Programming Languages are created to explore the limits of programming language, at the price of efficiency and clarity.


***
Kas:
1. A good port manages to be both faithful to the original game by maintaining its feel and specific platform-related features. At the same time as preserving the game, it should also be adapting to the new hardware with improvements wherever needed (such as graphical updates or fixes to unnecessary bugs). 

2. By porting from PETSCII to ASCII, the slash character was lost in the process. This meant that in the Perl version, the new line characters changed the spacing and created a different looking version of 10PRINT.

3. Esoteric Programming Languages strive to create a more expressive environment for the user to communicate through code. Many of them are more visually and aesthetically oriented than their more practical counterparts. For example, the Shakespeare programming language allows the user to construct code in the guise of a Shakespeare play. 
