### you will be making something kind of like what Vlambeer did for "Nuclear Throne"... read this: http://rami-ismail.squarespace.com/blog/2013/04/02/random-level-generation-in-wasteland-kings

![](http://www.vlambeer.com/wp-content/uploads/2013/04/level3.gif)

### EXAMPLE FROM PAST SEMESTER: https://rahuljoshi.itch.io/floor-generator?secret=dadn6bQ43QKOu0uNqd101Cayw

***

# STEP 1) make a simple tile prefab placeholder in Unity

Make a simple flat cube (scale: 5, 1, 5) and convert it into a prefab (drag-and-drop from Hierarchy into Project tab)... our "grid" will be in increments of 5

Remember: Prefabs are GameObjects that live outside of scenes. More info on Prefabs: http://docs.unity3d.com/Manual/Prefabs.html // short video tutorial: https://unity3d.com/learn/tutorials/modules/beginner/editor/prefabs-concept-usage

# STEP 2) make a new script called "Pathmaker.cs", and translate this pseudocode into C# code:

More info on "instantiate": http://docs.unity3d.com/Manual/InstantiatingPrefabs.html

<pre>
// put this on a small sphere, it will drop a "breadcrumb" trail of floor tiles
PathMaker.cs:

DECLARE CLASS MEMBER VARIABLES:
Declare a private integer called counter that starts at 0;
Declare a public Transform called floorPrefab, assign the prefab in inspector;
Declare a public Transform called pathmakerSpherePrefab, assign the prefab in inspector; // you'll have to make a "pathmakerSphere" prefab later

// in one example on Monday, we generated the entire world instantly in Start()... in this case, we will generate it during Update instead, so we see the world unfold in front of us
UPDATE:
If counter is less than 50, then:
    Generate a random number from 0.0f to 1.0f;
    If random number is less than 0.25f, then rotate myself 90 degrees;
    ... Else if number is 0.25f-0.5f, then rotate myself -90 degrees;
    ... Else if number is 0.99f-1.0f, then instantiate a pathmakerSpherePrefab clone at my current position;
    // end elseIf
    Instantiate a floorPrefab clone at current position;
    Move forward ("forward" in local space, relative to the direction I'm facing) by 5 units;
    Increment counter;
Else:
    Destroy self;
</pre>

# STEP 3) implement it, test it, stabilize it
- **IMPLEMENT AND TEST:** 
   - save your scene!!! the code could potentially be infinite / exponential, and crash Unity
   - put pathmaker.cs on a sphere, configure all the prefabs in the Inspector, and test it to make sure it works
- **STABILIZE**: code it so that all the Pathmakers can only spawn a grand total of 500 tiles in the entire world; how would you do that?
   - (hint: declare a "public static int" and have each Pathmaker check this "globalTileCount", somewhere in your code? if there are enough tiles, maybe they should self-destruct)

# STEP 4) tune it
- how long should a pathmaker live? etc.
- how would you tune the probabilities to generate lots of long hallways?
- tweak all the probabilities that you want... what % chance is there for a pathmaker to make a pathmaker? is that too high or too low?
- review our idea of probability "buckets"... e.g. we had 50% chance to spawn a slow NPC, and 50% chance to make a fast NPC, instead of 95% chance of making a medium NPC?... in games, we like extremes and edges, we often want to avoid homogeneous "muddy middle" averages

# STEP 5) randomize it even more
- randomize 2 more variables in Pathmaker.cs for each different Pathmaker... you would do this in Start()
- maybe randomize each pathmaker's lifetime? maybe randomize the probability it will turn right? etc. if there's a number in your code, you can randomize it

# STEP 6) art pass, usability pass
- move the game camera to a position high in the world, and then point it down, so we can see your world get generated
- CHANGE THE DEFAULT UNITY COLORS, PLEASE, I'M BEGGING YOU
- add more detail to your original floorTile placeholder -- and let it randomly pick one of 3 different floorTile models, etc. so for example, it could randomly pick a "normal" floor tile, or a cactus, or a rock, or a skull
   - **MODEL 3 DIFFERENT TILES IN MAYA! DON'T STOP USING MAYA OR YOU'LL FORGET IT ALL**
- add a simple in-game restart button; let us press [R] to reload the scene and see a new level generation
- with UI Text, name your proc generation system ("AwesomeGen", "RobertGen", etc.) and display text that tells us we can press [R]

***

# bonus optional tasks if you want to do more
- (intermediate) position the camera to center itself based on your generated world... one way: keep a list of all your spawned tiles, then calculate the average position of all of them, then move your camera to that averaged center and make sure fieldOfView is wide enough?
- (intermediate) learn how to use UI Sliders (https://unity3d.com/learn/tutorials/topics/user-interface-ui/ui-slider) and let us tweak various parameters and settings of our tech demo, then let us click a UI Button to reload the scene, so we don't need the keyboard anymore
- (advanced, time-consuming) add a second "wall" pass to your proc gen after it generates all the floors
   - raycast downwards around each floor tile (that'd be 8 raycasts per floor tile, in a square "ring" around each tile?)
   - if the raycast "fails" that means there's empty void there, so then instantiate a Wall tile prefab
   - repeat until walls surround your entire floorplan
       - (you'll get a lot of pointless repeat raycasts, but the "proper" way to do this would involve keeping a bitmap or 2D array of your entire map space, etc.)
       - (another way to add walls: (1) while instantiating floors, also instantiate walls around every floor tile, unless there's already a floor tile detected via raycast... (2) when FloorMaker moves, it "tunnels" through walls and deletes any wall it moves into)