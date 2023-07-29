# Modding Bomb Tag
Modding Bomb Tag is done through Javascript, where certain components of the game are made available to your mod through the global `window` object.




## Creating your first mod
In order to create your first mod, you're going to have to create a new javascript file. It can be named whatever you want, something like `myMod.js`. Then, open it and paste the following lines at the very top of the file.
```js
// @id mymod
// @name My Mod
// @version 1.0
// @description An example mod for Bomb Tag
// @author Me
```

This defines some extra information about your mod that can be shown in the mod preview window so users can more accurately manage mods.

Any javascript code below these lines will be automatically run whenever the page is opened, so we'll have to define a mod to make sure that the game can actually manage our mod.

Below the previous lines, we're going to add the following to create a mod and add it to the game.

```js
const myMod = {
    onInit: (scene) => {},
    onStart: (scene) => {},
    onUpdate: (scene) => {},
    maps: [],
    abilities: []
}
BombTag.modManager.addMod(myMod);
```

Now, let's go over what each of these properties do.

When you're making your mod, you likely won't need to use all five of these, which is perfectly fine. The mod manager will check to see if your mod has one of these properties before using it, so you can feel free to remove any number of them to suit your needs.

The `onInit` function gets called when the Phaser game scene hits it's `preload` phase. In this section, you should try to load and import images and other assets that will get used during the game. It's kinda a function that gets run before anything else in the game does, so things like the players and the game won't exist during this point.

The `onStart` function runs directly after the `onInit` function, but this time, the players, game, and everything else should already be created and in the game. Your code can then reference these things via the [Bomb Tag API](#using-the-bomb-tag-api). This is where you would run one time events that happen at the start of the game.

The `onUpdate` function happens constantly during the `update` loop of the Phaser scene. This code *will be run very rapidly*, so it makes sense to avoid putting expensive calculations directly in this loop. This is where things that would happen constantly should happen, or where you should check things over the course of the game.

The `maps` array is an array of custom Map objects, which you can read more about in [Creating your first map](#creating-your-first-map). These maps will then be taken and loaded into the map manager, which should display your maps in the selection screen.

The `abilities` array is much the same as the maps, where each ability gets loaded into the selection screen, with the ability having its own functions and properties that you can read about in [Creating your first ability](#creating-your-first-ability)


## Using the Bomb Tag API
The `window.BombTag` object exposes a lot of useful properties for making your mod. This section will go over a few of them!

```js
// Expose variables to window and globalThis
window.BombTag = {
    modManager: modManager,
    gameObjects: GameObjects,
    variables: Variables,
    constants: CONSTANTS,
    playerManager: playerManager,
    game: game,
}
```

### Mod Manager
The `modManager` property is very important for registering your mod (as described in [Creating your first mod](#creating-your-first-mod)), but it isn't very useful for anything outside of that, and can be ignored for most mods. It contains many utility functions dealing with registering mods, but also has some exports for classes that might be useful if you're trying to modify how Maps and Abilities work at the most basic level possible.

### Game Objects
The `gameObjects` property used to be more useful in the past, but is now delegated to only holding the smoke particles that follow the player with the bomb. If you register any new gameObjects into the scene, or we add any new objects into the scene, this object is where you can find them!

### Variables
The `variables` object mainly holds properties that dictate the current flow of game events, with the most important things being the `bombTime` and `maxBombTime` properties, that manage how long it will be before the bomb explodes!

### Constants
The `constants` object holds many constant numbers that manage some basic things about the game, like the speed that the players move at, as well as the knockback, jump height, gravity, and much more. Modifying these things before the game starts (i.e in the `onInit` function) is strongly recommended, as many things only read these properties a single time when the game begins.

### Player Manager
The `playerManager` class is basically a container for the players in the game, boasting four important properties, those being `playerConfigs`, `players`, `localPlayers`, and `netPlayers`.

All three of the player properties (`players`, `localPlayers`, and `netPlayers`) all contain a javascript [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) of players, where the random UUID of the player is mapped to the player object. The three different maps all reference the same players, but filter them differently, with `localPlayers` and `netPlayers` both filtering for either players who are playing locally on the same computer, or on a remote computer with the Online Play feature. The `players` object simply contains all players.  
You can iterate over these players with `players.forEach(player => {})`, or by getting individual players with `players.get()` and providing one of the UUIDs.

The `playerConfigs` property is much easier to deal with, being an easy array of the things selected in the selection screen, like the color, ability string, and the uuid.

### Game
The `game` property contains the entire [Phaser Game](https://newdocs.phaser.io/docs/3.60.0/Phaser.Game) object, which has all of the scenes and other content for the game stored inside of it. This property really shouldn't be used much in games, but can be used to provide some much needed quality of life features in a mod.



## Creating your first ability
In order to create your first ability, you're going to need to have a Mod object as outlined in [Creating your first mod](#creating-your-first-mod). Then, modify your mod to have the following code.

```js
// Remember to have your mod details above this point!
class MyAbility extends BombTag.modManager.classes.Ability {
    static ID = "myability";
    static Name = "My Ability";
    cooldown = 3000;
    
    Setup(player) {
        super.Setup(player);
    }

    Use() {
        super.Use();
    }
}

const myMod = {
    abilities: [MyAbility]
}
BombTag.modManager.addMod(myMod);
```

We're going to take this code and modify it to make a brand new Levitation ability, which will reverse gravity for the current player.

First off, in `Setup`, we're going to add in an invisible particle that will follow the player around, so we can create particles whenever the ability is used.
```js
Setup(player) {
    super.Setup(player);
    this.particle = this.player.scene.add.particles(0, 0, "smoke", {
        color: [this.player.color],
        speed: 100,
        blendMode: 'ADD',
        emitting: false,
    });
}
```

Now that we have some particles that we can use later, we'll have to add some code to the `Use` function that will actually flip the gravity of our player.

```js
Use() {
    // Show those particles that we did before in a big burst
    this.particle?.explode(10, this.player.x, this.player.y);
    // Reverse the player's gravity
    this.player.setGravityY(-BombTag.variables.currentMap.gravity*2);
    super.Use();
}
```

If you were to try and use the ability now, you would quickly find that there's no way for you to come back down, which is why there's an extra property on most abilities called `duration` and an extra function to go with it called `End()`, which triggers once the duration runs out on the ability.

```js
class MyAbility extends BombTag.modManager.classes.Ability {
    static ID = "myability";
    static Name = "My Ability";
    cooldown = 5000; // Make sure to change your cooldown to be longer than whatever duration you choose!
    duration = 3000; // NEW PROPERTY 

	Setup(player) {
		super.Setup(player);
		this.particle = this.player.scene.add.particles(0, 0, "smoke", {
			color: [this.player.color],
			speed: 100,
			blendMode: 'ADD',
			emitting: false,
		});
	}

	Use() {
		this.particle?.explode(10, this.player.x, this.player.y);
		this.player.setGravityY(-BombTag.variables.currentMap.gravity*2);
		super.Use();
	}

    // NEW FUNCTION
    End() {
        this.player.setGravityY(BombTag.variables.currentMap.gravity);
    }
}
```

With all of this done, you should be able to see your player fly up into the sky when you use your ability, then fall back down to the floor after five seconds!


However, you might find that it's not very fun to be stuck up in the air, which is a reasonable conclusion, so what if we make it affect *everyone else*?

```js
Use() {
    this.particle?.explode(10, this.player.x, this.player.y);
    BombTag.playerManager.players.forEach(otherPlayer => {
        if (otherPlayer != this.player) {
            otherPlayer.setGravityY(-BombTag.variables.currentMap.gravity*2);
        }
    })
    super.Use();
}

End() {
    BombTag.playerManager.players.forEach(otherPlayer => {
        if (otherPlayer != this.player) {
            otherPlayer.setGravityY(BombTag.variables.currentMap.gravity);
        }
    })
}
```

Now, it's important to remember that other abilities might also be affecting the same properties as you. In this case, changing every other player's gravity conflicts with the default Speed ability, causing for some strange behavior when both of the effects are applied. It's important to realize what could ruin other abilities, and design your abilities around that.

If you give the new code a try, you should see that all of the other players float up into the sky, before coming crashing back down. You've done it! You've made your first modded ability! Make sure to change the `ID` and the `Name` so that the ability shows up nicer in the selection screen and doesn't cause any conflicts with other mods!

If you're looking for where to go next, [Using the Bomb Tag API](#using-the-bomb-tag-api) describes what other properties you can use in your ability, or you can check out the built in abilities to look at some examples and get inspiration for new abilities!  
(*Just remember that the project code is written in Typescript instead of Javascript, which has some differences between the code typings*) 

## Creating your first map
Unfortunately, map editing is an incredibly annoying topic with Bomb Tag mods, as there's currently no way to embed multiple files into one mod, meaning that every single part of your mod needs to either be inside it, or hosted externally (on some form of raw file hosting site).

This section will go over both self-contained maps and using external file hosting. Let's start with actually making our map first though.

### Making the Tilemap
In order to make the tilemap that we'll be using, you'll need a few things, the first being the [Tiled](https://www.mapeditor.org/) map editor, and the second being a tileset. A tileset is basically an image that contains the blocks that you'll be using in your Map. You can find free ones on [OpenGameArt](https://opengameart.org/), or draw one yourself!

For this tutorial, we'll be using [this wonderful tileset](https://opengameart.org/content/arcade-platformer-assets) by [GrafxKid](https://opengameart.org/users/grafxkid). We're going to be tweaking it a little bit to have a transparent background instead of a purple one though. Most image editing programs can do this, and I would highly recommend [GIMP](https://www.gimp.org/) if you don't already have one.

Once the image has a transparent background, open up Tiled, and create a new Map with the default settings of Orthagonal, CSV, and Right Down. You can then change the width and height of the tiles to match the tileset that you're using. For this, set it to 16x16, because that's the size of the tiles in our example tileset.

Then, mess around with the width and height of the map. This will determine how big your map will be. The "infinite" button doesn't quite work with Bomb Tag, so you'll have to figure out a resolution (you can change it later if you regret your guess of how big your map will be).
If you want to follow along exactly, then you can set the size to be 30 tiles wide by 20 tiles tall.

Now that you're in, you should see an empty canvas for us to paint on! Import the tileset into the project by clicking on "New Tileset" at the bottom right. Type in a name for it (you'll need to remember this name for later), and check the box labelled "Embed in map" before selecting the image file.

For this example, I simply named it "tiles", but if you're using multiple tilesets then you'll need to name them something more descriptive.

Now that it's in, you should be able to see a grid of your tiles in the bottom right. If you click on one of them and you have the stamp selected at the top, you should find that you can paint your currently selected tile.

This isn't going to be a full tutorial on Tiled though, so we're going to have to skip to the Bomb Tag specifics.

First, you're going to need at least two different layers, usually three. The first layer should be your background layer, and should have anything that you want to go behind the players and the tiles. Go ahead and rename it in the layer menu! Below, you can see the background layer that I ended up creating for this example!

![An image showing the Tiled map editor with one layer and a nice background painted on it](https://github.com/ugackMiner53/bomb-tag/assets/55325485/28b9bb26-5eb2-44e7-9799-a39e1456f224)

Now that you have this layer, you're going to need to do two things. In the bottom left, there should be a menu talking about "Custom Properties". Go ahead and click the plus icon below that, and a popup should appear. In the popup, go ahead and set the type to `string`, then type in "tileset". After that, you should be able to click OK and the property should show in the bottom left. Set the property's value to the same name as your tileset that you created earlier!

Now, repeat the same process, but this time select `bool` as the type, set the name to "collides" and set the value to false. This makes it so that players will pass through this layer of the tilemap.

![A close up of the Custom Properties Tiled menu, showing the collides and tileset properties](https://github.com/ugackMiner53/bomb-tag/assets/55325485/89a2d02c-708f-4216-9014-eed16718f8e2)

Now, repeat those last three steps on a new layer, this one named either Foreground or something of the same nature. This layer will be the one that players interact with, so collision tiles and things of that nature should show up here.

Make sure to change "collides" to be `true` on this layer, instead of `false` like we did on the background, becasue we want players to be able to walk on this layer.

By this point, your map should be looking something like this.

![A screenshot of the Tiled map editor with two layers, a foreground and background. Platforms are strewn about and you can see the previous custom properties menu in the bottom left](https://github.com/ugackMiner53/bomb-tag/assets/55325485/86d32d4a-002c-49b7-9e93-b680f36e0020)

And by this point, you're basically done! You can go back and add in more layers and more details in order to make it really come alive, and that's where your potential as a map maker can shine!

![An image of the finished map, with decorations around the platforms](https://github.com/ugackMiner53/bomb-tag/assets/55325485/55a7ba14-e003-4357-873a-7bdca9363e2a)

### Exporting the tilemap
Now that you have your tilemap made, you're going to need a way to get it out of Tiled and put it into Bomb Tag. To do this, start by going up to File and then chosing Export (or just hitting <kbd>Ctrl</kbd>+<kbd>E</kbd>). Then, in the file saving dialog, instead of "All Files", select JSON, and save the file as `examplemap.json`.

**A WARNING**: The exported JSON file contains the relative path of the image used in the tilemaps. *YOU DO NOT NEED THIS*, and it may leak your username on your computer (which some people may perfer to keep anonymous). You can easily remove it by opening up the JSON file in any text editor and removing it from the "image" path inside the "tilesets" path.

### Importing into Bomb Tag
There are two main ways that you can import your map into the game, either by using an external file hosting website, or by packing the files inside the mod. Pick whichever way is better for you.

<details><summary>With a file hosting website </summary>

If you have a file hosting website where you can upload the raw JSON file to, then upload your JSON file there, along with your tileset image if you're using one that isn't from this tutorial.

Then, we'll need to create a mod, with the same setup from [Creating your first mod](#creating-your-first-mod).

```js
// Remember to have your mod details above this point!
const myMap = {
    id : "mymap",
    name: "My Map",
    tilemap : "LINK TO YOUR TILEMAP JSON FILE",
    images : [
        { name : "YOUR TILESET NAME HERE", data : "LINK TO YOUR TILESET IMAGE" },
    ]
},

const myMod = {
    maps: [myMap]
}
BombTag.modManager.addMod(myMod);
```

With that extrordinarily simple setup, your map should now be in the game! Go ahead and run it to check it out!
</details>


<details><summary>Packed into the mod</summary>

Packing the image and the tilemap into the mod allow for it to be played without internet or any other dependencies, at the cost of ruining your mod and making it impossible to navigate.

To start, you're going to need to create a mod, with the same setup from Then, we'll need to create a mod, with the same setup from [Creating your first mod](#creating-your-first-mod).

```js
// Remember to have your mod details above this point!
const myMap = {
    id: "mymap",
    name: "My Map",
    tilemap: /* Replace with your JSON */,
    images: [
        { name: "YOUR TILESET NAME HERE", data: "" },
    ]
},

const myMod = {
    maps: [myMap]
}
BombTag.modManager.addMod(myMod);
```

Next, you're going to open up your map's JSON file, and copy all of the contents of it. Then, paste it directly into the `tilemap` property. It should be acting like a Javascript object, instead of a string.

I would recommend maybe throwing it into a JSON minifier or compressor website first, in order to reduce the massive amount of space it takes up in the file. Removing most of it for display, it should look something like below, just with a lot more properties and data between "data" and "width".

```js
const myMap = {
	id: "mymap",
	name: "My Map",
	tilemap: {"compressionlevel":-1,"height":20,"infinite":false,"layers":[{"data":[243,244,...], "width":30},
	images: [
		{ name: "tiles", data: "" },
	]
}
```

Now that we have that, you can either host the image externally by following the other section, or, if you really want to put everything in a single file, then take your image and convert it to base64 by using one of the many websites or programs available.

*NOTE: Make sure that the base64 string you get starts with "data:image", otherwise Bomb Tag won't detect it as normal. Look at the "Base64 Image source" on [this site](https://www.base64encoder.io/image-to-base64-converter/) for reference.*

With your massive base64 string in hand, paste it into the `data` property in images. If you're using multiple tilesets, do this for each one of them.

Now, holding your gigantic file, you should be able to load it into Bomb Tag and see your map in the game!
</details>
<br><br>



There are more properties that your map can have though, beyond just the basics above. You can add the following properties to change different things about the map.

```js
const map = {
    scale: number;
    gravity: number;
    jumpHeight: number;
    speed: number;
    knockback: number;
}
```

| Property Name | What it does |
|---------------|--------------|
| `scale` | Changes the size of the entire map to be larger for bigger values and vice versa |
| `gravity` | Changes how fast the players fall on the map |
| `jumpHeight` | Changes how high the players can jump on the map |
| `speed` | Changes how fast the players can move on the map |
| `knockback` | Changes how far players are thrown after one of them is tagged |

In this case, running the mod shows that the map is way too tiny, with the bombs looking like giants that can't really move around the map. Changing the scale value to 3 made it big enough that the players could move around nicely without running into things.