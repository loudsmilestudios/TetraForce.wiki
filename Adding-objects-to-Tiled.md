If you don't have much experience with Tiled or this type of editor, things may seem a little overwhelming and confusing at first. This will be a step by step guide to add your new object or enemy to Tiled after you have the scene made in Godot.

## Loading the files

First you want to load up the map (Will be using maps/overworld.tmx for this tutorial)
<details>
 <summary>Now locate the objects file inside the tiled folder</summary>

 ![](https://i.imgur.com/8ssSeIy.png)
</details>

## Creating a new object

<details>
 <summary>Add a new tile to the objects list</summary>

![](https://i.imgur.com/KjQ4ddi.png)
</details>

It will ask you for an image to use. This will be a 16x16 icon you need to make of your object and store it in tiled/images/objects
Note: This has **NOTHING** to do with your final object. It is used in Tiled as a representation of your object on the map.
<details>
 <summary>See image</summary>

![](https://i.imgur.com/VgjhhzK.png)
</details>

## Linking it to the Godot scene

Okay, now that your object is in the editor, we need to add a new property to tell the game where the scene is located.
Select your object and add a property
<details>
 <summary>On the bottom left corner of the editor for me</summary>

![](https://i.imgur.com/8tS1aVp.png)
</details>

<details>
 <summary>We need this to be a string named path.</summary>

  ![](https://i.imgur.com/D10NkxK.png)
</details>
Every object has this, its how the import script knows where to find your object.


<details>
 <summary>This object has a couple other parameters, but you should end up with something like this.</summary>

![](https://i.imgur.com/59Mo3Jz.png)
</details>

## Placing object on the map

<details>
 <summary>Now, go back to the overworld.tmx tab and select the objects layer.</summary>

![](https://i.imgur.com/50HetWE.png)
</details>

Under the layers you should see some tileset options. Click through until you find objects.
<details>
 <summary>You should see your new object here!</summary>

![](https://i.imgur.com/t6XDaq3.png)
</details>

<details>
 <summary>If you havent already, make sure you are snapping your objects to the grid with these settings.</summary>

![](https://i.imgur.com/KHPrn9Y.png)
</details>

<details>
 <summary>All thats left is to press T or click the insert tile button on the task bar.</summary>

![](https://i.imgur.com/V6ECa7k.png)
</details>

It should let you place your object on the map now.

After you place your object you can save the map and return to godot. It should automatically import everything you just did in tiled. Playing the game will reflect these changes.

Have fun!