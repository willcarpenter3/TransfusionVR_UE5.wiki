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
