# Unreal Engine Blueprints for Beginners

Five interactive Blueprint exercises in one third-person arena, built with Unreal Engine 5.9.

![The character jumping across the arena after picking up the cap](Docs/Arena.jpg)

## Play

Clone the repository or download and extract the ZIP. Open **BluePrints_1.uproject** in Unreal Editor 5.9. The starting map is **Content/ThirdPerson/Maps/ThirdPersonMap**. Press **Alt + P** to play.

Move with **WASD** or the arrow keys, look around with the **mouse**, and jump with **Space**. Press **E** near the door or cap. Press **Esc** to stop playing in the editor.

## Explore the Blueprints

Each example has its own folder under [Content/Blueprints](Content/Blueprints).

| Folder | What to try |
| --- | --- |
| 01_DoorBlueprint | Open the door, walk through, close it and test collision. |
| 02_HatPickupBlueprint | Pick up the blue cap and see it attach to the character. |
| 03_DamageBox | Stand in the red and blue zones and watch the health bar change. |
| 04_SoccerBlueprints | Push the ball into the goal to trigger a particle effect. |
| 05_HitActorBlueprint | Walk into a rotating obstacle to see the ragdoll reaction. |

The player logic lives in [BP_ThirdPersonCharacter](Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter.uasset). Starter Content is already included. Third-party content remains subject to its respective licenses.
