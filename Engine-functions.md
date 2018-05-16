Here are public functions from the rumble library that you can use in your mini-game!

### keyDown(keys.something)
Return boolean if the key is down. This is usefull when making movement controlls for a character. You can check if a key is down in the loop function and ajust your varaibles accordingly. This also works for mobile players.

Use the keys variable to check for multible keys that are supposed to perform the same action at the same time.
`keys.action` can be `W, Space or Arrow up.`

```javascript
/* Example */
if(keyDown(keys.right)) player.x++;
```

### checkCollision(obj1, obj2)

Check a collision between two objects. Provide the sprite, x and y coordinates for both objects.
Returns false or from what direction the first object is colliding from.
Directions: fromLeft, fromRight, fromTop, fromBottom

```javascript
/* Example */
var obj1 = {x: 20, y: 20, sprite: t("guy")};
var obj2 = {x: 10, y: 20, sprite: t("guy")};

var colliding = checkCollision(obj1, obj2);

if(colliding) // Do something
//or
if(colliding.fromLeft) // Do something
```

### playSound(name, volume)
Play a previously imported sound. Volume does not have to be provided, and will default to .4.
```javascript 
/* Example */
playSound("nom_0", .6); // Plays audio!
playSound("nom_1"); // Plays audio!
```

### failed(ms)
Call failed mini-game. This should be done if the mini-game objective has been failed. Does not have to be called manually if the game is time-based. If a number is entered, the fail trigger wont happend until that much time (in milliseconds) has passed. This can allow you to have a game over screen, after the player has failed.
```javascript
/* Example */
failed(300) // Wait .3 seconds and then display game over.
failed(0) // Immediately display game over.
```

### cleared(ms)
Call cleared mini-game. This should be done when the objective is completed and the mini-game is not timedWin based. If a number is entered the mini-game will wait that many milliseconds until it triggeres the cleared screen. Player input will be disabled during this time and losing because of the time running out has been disaled. This can allow you to have a win animation lasting over the usual time limit.
```javascript
/* Example */
cleared(300) // Wait .3 seconds and then clear game, move over to next mini-game.
cleared(0) // Immediately clear game, move over to next mini-game.
```

### importSound(path)
**Note: Link your sound files in the sounds variable in your minigame instead**

Import a sound file. Default directory is /sounds/ Use playSound() to play the sound. If you want to change pitch or anything advanced, use s(name) to get direct access to the variable.

