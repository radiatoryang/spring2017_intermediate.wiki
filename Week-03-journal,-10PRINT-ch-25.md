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
      
           