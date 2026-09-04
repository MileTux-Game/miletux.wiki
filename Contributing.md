# AI restrictions (Code)
No AI / Agent / LLM use please. The code is bad enough already. If you've used AI for your pull request, it will be closed. If you keep opening AI generated pull requests, it will be considered spam.

# AI restrictions (Assets)
No AI / Agent / LLM use please. AI art looks bad and even if it looked like normal human-made art, it's still worse than AI code. If you've used AI for your pull request, it will be closed. If you keep opening AI generated pull requests, it will be considered spam.

# AI restrictions (Issues)
No AI / Agent / LLM use please. If you've used AI for your issue, the issue will still be investigated but you will be told not to in the future and if you keep opening AI generated issues, it will be considered spam.

# Code
## If Statements
Don't add "== true" or "== false", instead, use "if (variable)" or "if not (variable)"

If possible, use match() statements instead.

## Match Statements
If the match statement thing isn't very understandable (like if you're using numbers to refer to things in an enum) add comments next to the thing so people can understand what it is.

## Comments
Comments are encouraged. While there aren't much right now, I will add them soon. You can use ## comments for documentation on a function or variable or something. Use the word HACK (in all caps) if something is a hack, TODO (in all caps) if something should be added / fixed later, you get the idea. Try to avoid very long comments if possible.

# Assets
## Art Style
Try to do the SuperTux Milestone 1 art style / Grumbel art style

## Music Style (MTM1)
Try to use SuperTux Milestone 1 samples for MileTux Milestone 1 music.

https://github.com/PepperTux/stm1-samples

The link is a pretty mid but full collection of samples (apart from salcon since that uses copyrighted samples)

## Music Style (MTM2+)
Try to use the Airfont 340 soundfont for MileTux Milestone 2 music.

https://musical-artifacts.com/artifacts/633

The link is where Airfont 340 is.

# Levels
These are not part of the assets section due to having specific guidelines.

## Level Guidelines
Most of these are copied from SuperTux 0.3.2's levelguidelines.txt.
1. Don't mix tilesets. (Exception: If there's an obvious reason to mix tilesets, then yes, you can, like a transition between a forest area to a castle area)
2. Clearly distinguish between layers. Players should be able to see what is and is not solid just by looking.
3. Be careful not to create dead ends / softlocks.
4. Don't place any tiles out of view of the camera unless it's a wall that's supposed to extend up.
5. Don't use everything the game offers in one single level.
6. Don't mix enemies from different worlds unless there's an obvious reason to. There should not be a Snowball in a forest level! Misc enemies like Mr Bomb can be placed in any world.
7. Don't make objects that are supposed to be solid not be solid. There should not be a Bonus Block that isn't solid in a level!
8. Try to avoid large amounts of enemies on screen at once (Maximum: 6, unless the area isn't open. Then it's around 3 to 4)
9. Test your levels to make sure they're able to be completed without taking damage.
10. Find the right difficulty! A level that's too easy gets boring too quick, a level that's too hard gets frustrating too quick. Think about which world the level will be placed in too!
11. Don't make your level too short or too long. It should be possible to beat most levels in 50 seconds minimum, 3 minutes maximum, however, the level's length does also depend on the design.
12. Secret Areas should be difficult to get to or hidden behind a wall. If a secret area is visible at first sight, that's fine, but make sure it's hard to get to. If it's hidden behind a wall, the player shouldn't be able to walk into the wall by accident.

### Exceptions
Levels that are not a part of an official worldmap can break the rules above.