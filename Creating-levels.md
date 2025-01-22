Bullet's Hell has a few custom assets to assist in the creation of levels. They will be listed here.

# How to make a level

For a very, _very_ quick level, duplicate Scenes/example.tscn, open it and press F6. If you want to know at all about what just happened, read the rest of the article.

## The very basics

Create a new 2D scene, then drag Scenes/Player/player_wrapper.tscn into the editor window, and click "Play Selected Scene" in the top right or press F6. The game will launch and you will be controlling a bullet. He is moving, but there's no frame of reference yet.

## Obstacles

Drag Scenes/Damage Model/damage_model_canvas.tscn into the scene. Nothing will appear to happen. This new node controls the logic for the path of destruction left by the player, so it won't do anything until we add some obstacles and start playing.

Then, right click in the scene tree to add a Node2D and name it something like "ObstacleViewParent", then give it the script Scripts/Obstacle/ObstacleViewParent.gd.

Finally, drag Scenes/Obstacles/wood_polygon.tscn under the new Node2D.

That's it! You now have an obstacle made of wood.

## Editing Obstacles

Ok, but what if I don't want it to be a square? What if I want cinder blocks? As long as the necessary resources exist for a given type of Obstacle, you can change a lot just from editing the properties of the new wood_polygon instance you just added to the scene (should be called Polygon2D... something)

### Shape
Select the Polygon2D and look at the bar at the top of the editor viewport.
![Screenshot 2025-01-19 144254](https://github.com/user-attachments/assets/a1fb2939-164a-4a41-906e-ed6778c2c398)

As long as you have the cursor on the top left selected (purple arrow), you can select any of the 3 Polygon2D editing tools (red arrow) that show up whenever you select a polygon node. Use the blue tool to manipulate points and add points to edges, changing the shape of the obstacle.

### Properties
With the polygon selected, look at the inspector panel on the right. If the polygon is an instance of wood_polygon.tscn, it will have a property at the top of the inspector called "params" set to ObstacleParams/Wood.tscn. This determines what will happen to the player when they touch this obstacle. So, you can change it out for other resources, or even make new ones (right click in the file browser -> create resource -> type in "ObstacleParams" in the search bar). However, this won't change the look of the obstacle.

The polygon also has two drop down boxes further down the inspector panel: Texture and Material. The Texture box determines how textures should be scaled and positioned on this polygon, while the Material section contains more complex data about how it should look. 

If the texture looks too large or too small, change the Scale parameter under the Texture drop-down.

Some obstacle types already have configured materials. Right click on the material under the Material drop-down in the polygon's inspector to load a different material. For example, if you changed the params to ObstacleParams/Cinderblock.tscn, there should be a matching resource called Materials/Cinderblock.tscn.

And that's it! This guide isn't going to cover making new materials, which can be pretty time consuming. But if you edit the properties of the ObstacleParams or Materials resources loaded by your polygon, you can change the behavior of existing materials globally.

## Power Ups

To add power ups to a level, go to Scenes/Power Up Trigger and place a scene labeled with the right power up (e.g. speed_boost_trigger.tscn for a speed boost) into the level. From here, you can use the inspector panel and the editor tools to move, scale, rotate, and change the shape of the trigger zone, and you can also enable editable children on the trigger to change its look and contents. See the guides on creating power ups and player code for more.

## Structures (as of branch beach_level_asset)

Most people who think they might be getting shot at stay in these weird things called "buildings". Luckily, most buildings are pretty similar to Scenes/Obstacle/structure_example.tscn if you follow a few rules, and then the bullet can navigate it easily.

structure_example has a few different components.
![Screenshot 2025-01-22 104239](https://github.com/user-attachments/assets/ad86caf8-dfc5-4bd4-9d2b-b50965d2a1c0)

First is the Floor. The Floor has had it's Ordering modified in the inspector panel so that it draws with a priority of -1000. This makes it draw beneath most objects in the game, including the player. Nodes in this part of the tree should be purely visual, though it might also be a nice place to put decorative props that break when the player touches them. It's also convenient to put polygons here that could be under Walls instead, but you wanted them to draw below the player instead of on top.

Next is the InnerWalls. These walls are Obstacles and so the InnerWalls node has the ObstacleViewParent attached. Refer to instructions on Obstacles for modifying these internal walls.

Next is Walls. These walls are not necessarily Obstacles, but the node still has ObstacleViewParent attached. The reason for this is that they respond to a specific channel in the damage model for bullet holes. While they don't necessarily impede the player on their own (we'll address how to change this), the player can still leave a visual mark on them of a bullet hole. To make these walls display the regular damage model, give the individual wall polygons a ShaderMaterial with the DamageTexture shader and set the "channel" property to 0.

Finally is StructureBounds. This area determines what region is considered "inside" the structure and holds the Ceiling polygons. When the player enters this area, it hides itself and all of its children and a bullet hole is drawn, and vice-versa when the player exits. The effect is of the ceiling being removed when the player penetrates the walls. The area can be shaped to match:
 - The outside of the walls (good for thin walls)
 - The center of the walls (bullet holes draw halfway "up" the walls in isometric perspective.
 - Something completely arbitrary (hidden areas like New Super Mario Bros)

## In conclusion

This is a pretty rough project so far. Practice getting the flow down for creating new obstacles and try to create something fun to navigate.


