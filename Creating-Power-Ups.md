The Power Up system in the game as of fix-#6 allows for the player to be given power ups with custom timing and other behavior. Here's how it works:

# The Power Up is a scene.

Create a new scene in Scenes/Power Up or duplicate an existing one. The root of the scene should be a Node2D with a script attached. That root _is_ the power up. When this power up is given to the player, the root is added as a child of the player's main Bullet object.

Add an instance of some scene in Scenes/Power Up Trigger to your level. The new node should have a "Power Up" property in the inspector. Set the power up to your new scene.

If you play the level and try to enter the area, either you see the same behavior of the power up you just duplicated, or nothing happens if your power up scene is just a blank Node2D.

# Giving the Power Up behavior.

Add a script to the root node of your power up scene. Save the script in Scripts/Power Up. Give it a "player" field of type Bullet. Then, in _ready, check that the parent is a bullet and set the player field to it.

```
var player:Bullet

func _ready():
  var p = get_parent()
  if (p is Bullet):
    player = p
  else:
    push_error("This script must be on a child of a Bullet!")
    queue_free()
```

If the power up is loaded onto a node that is not underneath the player, it will destroy itself as soon as possible. In Godot, freeing a node from memory will also free all of its children, so this will also clean up any visual effects or other nodes you've added to the scene when they're not needed anymore.

After that _ready call, you have access to the player and all of their state via `player.state`.

# Making the power up go away after a certain period

Most power ups shouldn't last forever, so lets extend our ready function to add some timing to the power up.

```
var player:Bullet

const TIME := 4.0

func _ready():
  var p = get_parent()
  if (p is Bullet):
    player = p
  else:
    push_error("This script must be on a child of a Bullet!")
    queue_free()
  
  get_tree().create_timer(TIME).timeout.connect(queue_free)
```

Now, queue_free is called after 4 seconds from the point that the power up is added to the tree, cleaning up all of the effects.