# Game States
Each of these states will have a Entry method (initialize stuff), an Execute method (called in update), an FixedExecute method (called in FixedUpdate) and an Exit method (reset the game, etc).

## gameState_Intro
_Startup only_
### Entry
Our singletons will start here.
### Fixed/Execute
Empty for now.
### Exit
Set itself to inactive. Things should cleanup after themselves, Rob does things differently but I think this is better.

## gameState_Menu
_A lot of different canvas elements in here (check UI below)_
### Entry
Load and setup player data, (saved decks/banks(w/e)) we can use PlayerPrefs for this.
### Fixed/Execute

### Exit
Save player data to PlayerPrefs, likely setup some kind of server here.

## gameState_Gameplay
_This is where the fun happens_
### Entry
Initialize game, get powers from each players bank, randomize them and insert them into an list for drawing.
### Fixed/Execute
Could check for keypresses here and bring up/hide UI such as options/quit. Also check gameover status and assign winner/loser.
### Exit
Clean up, reset lists etc...

## gameState_Win
_Feelsgoodman_
### Entry
### Fixed/Execute
### Exit

## gameState_Lose
_Feelsbadman_
### Entry
### Fixed/Execute
### Exit

# User Interface
_Each state mentioned above may have one or more UI elements_

## Intro_UI
splashScreen ---> mainMenu (changeState)

## Menu_UI
mainMenu ---> playGame (changeState)

         ---> powerSelection ---> mainMenu

         ---> quitGame

## Play_UI
playGame ---> options ---> mainMenu (changeState)

                      ---> quitGame

                      ---> playGame ---> winGame (changeState)

                                    ---> loseGame (changeState)

## Win_UI
winGame ---> mainMenu (changeState)

## Lose_UI
loseGame ---> mainMenu (changeState)
