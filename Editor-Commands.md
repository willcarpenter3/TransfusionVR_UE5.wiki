# List of Existing Editor Commands

This is a list of commands that can be utilized in editor for the purpose of debugging. Access this command line by pressing the ~ key in the top left of your keyboard, and type any of these commands

**Location:** `Content>Transfusion>Blueprints>Globals>VRGameMode`

* `Editor_StartArenaMatch`
    * When in a level with a LevelManager class, calls the start game event on that class

* `Editor_SetTimeScale <timescale>`
    * Pass in a float for the time scale value and the game speed will match that multiplier. For example, if you input “Editor_SetTimeScale 5” - the game would run at 5x speed

* `Editor_ChangeLevel <LevelName>`
    * Very powerful - instantly changes to the level with the passed in name. You’ll have to know the level name ahead of time unfortunately, but some critical level names are HubLevel and MainMeuLevel

* `Editor_KillAllEnemies`
    * Does what it says, kills all enemies currently alive in the level

# How to Create a New Editor Command

1. Create a new function in one of the following classes: VRPawn, VRGameMode, a specific Level Blueprint, or Transfusion_GameInstance. Most of ours currently exist in VRGameMode, so that's probably a good place for it. If one of these doesn't work for any reason, and you're unsure, reach out to Will C.
    * **Convention:** I want us to prefix all of our function names with `Editor_` if we want them to be editor commands. This will help when using them in game as the editor will auto-complete the name of functions it recognizes - so if you type in `Editor_` you can find all of our custom debug functions
    * Also, ideally, it'd be nice if you added the editor function to a category so we can keep those functions together.
2. Check the "Exec" tickbox under Advanced in the Details pane of the function. This tickbox makes the engine recognize it as an editor command.
![image](https://github.com/user-attachments/assets/73fc4424-bf2a-47c1-bf2a-dd63945cf24d)

3. Program whatever logic you want the function to do. If you need parameters, just add variables to the function, as far as I can tell it's that easy!

Here's an example of the logic:
![image](https://github.com/user-attachments/assets/eb93b3a4-4e0c-440a-b458-1326f7136241)


