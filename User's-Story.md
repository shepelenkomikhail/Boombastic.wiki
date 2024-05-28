# Outline

* [In Main Menu](https://szofttech.inf.elte.hu/software-technology-2024/group-1/boombastic/-/wikis/User's-Story#in-main-menu)
* [In Game](https://szofttech.inf.elte.hu/software-technology-2024/group-1/boombastic/-/wikis/User's-Story#in-game)
* [Powerup Actions](https://szofttech.inf.elte.hu/software-technology-2024/group-1/boombastic/-/wikis/User's-Story#powerup-actions)
* [In Pause Menu](https://szofttech.inf.elte.hu/software-technology-2024/group-1/boombastic/-/wikis/User's-Story#in-pause-menu)
* [In End of the Game Screen](https://szofttech.inf.elte.hu/software-technology-2024/group-1/boombastic/-/wikis/User's-Story#in-end-of-the-game-screen)

# Details

As a player

### In Main Menu

| I WANT TO | GIVEN | WHEN | THEN |
|-----------|-------|------|------|
| Choose a map | I am in the main menu | I click on a desired map visual | The program puts a tick by the selected map visual |
| Choose a character | I am in the main menu | I click the arrow buttons | The program slides through available characters |
| Choose a name | I am in the main menu | I click the input field for player name and write the name of the player | The program assigns the name to the player |
| Add a player | I am in the main menu | I click the "+" (add player) button | The program adds one more player to the game |
| Remove a player | I am in the main menu | I click the ":wastebasket:" button | The program removes the last added player |
| Display the controls | I am in the main menu | I click the "![image.png](uploads/2a0afa60fdc7f28eb1dd17dd478ca4b3/image.png){width="22" height="22"}" button | The program displays the control keys for specific player |
| Set win condition | I am in the main menu | I click the input field for needed win count and either decrease or increase the amount of needed wins | The program sets a win condition for the game |
| Start the game | I am in the main menu | I click the "Start Game" button | The program initializes the game |

### In Game

| I WANT TO | GIVEN | WHEN | THEN |
|-----------|-------|------|------|
| Control the player | I am in the game | I press the designated control key for movement | The program redraws the player on new position |
| Place the bomb | I am in the game | I press the proper key for placing the bomb | The program adds the bomb to the map and after some time the bomb explodes |
| Pause the game | I am in the game | I press the pause button on the top-right | The program pauses the game and shows the pause menu |
| Pick up collectibles | I am in the game | I am standing on the same field as collectible (powerups, curses) | The program applies a powerup or a curse to the player |
| Move the player to an obstacle-occupied tile | I am in the game and there is an obstacle on the tile I want to move to | I press the designated control key for movement | The program does not initiate any movement |

##### Powerup Actions

| I WANT TO | GIVEN | WHEN | THEN |
|-----------|-------|------|------|
| Detonate the bomb | I am in the game and I have the powerup | I press the bomb placement key one more time after placing the last bomb | The program detonates the bombs |
| Place an obstacle | I am in the game and I have the powerup | I press the obstacle placement key | The program adds a new obstacle to the map |
| Move through the walls, boxes, and bombs | I am in the game | I have the "Ghost" powerup | The program allows the player to pass through walls, boxes, and bombs |

##### In Pause Menu

| I WANT TO | GIVEN | WHEN | THEN |
|-----------|-------|------|------|
| Exit from the game | I am in the game | I open the pause menu and choose back to menu | The program exits to main menu |
| Restart the game | I am in the game. | I open the pause menu and click "Restart" | The program reloads the same game |
| Resume the game | I am in the pause menu | I click "Resume game" button | The program resumes the game |

##### In End of the Game Screen

| I WANT TO | GIVEN | WHEN | THEN |
|-----------|-------|------|------|
| Display the winner | I am in the end of the game screen | Only one player remains alive | The program displays the winner |
| Exit from the game | I am in the end of the game screen | I open the pause menu and choose back to menu | The program exits to main menu |

