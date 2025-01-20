# The player code

The player's behavior in a level is determined by 2 scripts: Scripts/Player/Bullet.gd and Scripts/Player/BulletState.gd

### Bullet.gd

The job of Bullet.gd is to take input, modify the state, then read it back. 

### BulletState.gd

The job of BulletState.gd is to store the state written by Bullet, and validate it. Currently, this validation is provided in the form of wrapper functions, along the lines `update_x`, that validate input or compute state based on the given inputs. Somewhere in the BulletState script should be comments describing how these functions should be used, like if they should be used on every physics step or only on certain occasions.

## Example: changing the controls

Since Bullet.gd is responsible for input, and inputs are handled once per frame, we should handle BulletState using Godot's basic Input class in the _process function of Bullet.

Below are examples of two implementations for processing input. One for steering keys and another for mouse controls.

```
func _process(delta):
	state.turn_movement_axis(Input.get_axis("ui_left", "ui_right") * 5.0 * delta)
```

```
func _process(delta):
	var mouse_position := get_global_mouse_position()
	var target_vector := mouse_position - position
	
	state.update_movement_axis(target_vector)
```

A more advanced behavior could be something like making an additional "BulletController" with different input modes, then referencing the player can calling player.state.update_movement_axis or player.state.turn_movement_axis based on what the controller wants to do.

## Example: Changing the drag

Currently, the "drag" is actually just a flat penalty on speed each second. In real life, drag depends on the current speed as well.

According to Wikipedia, the drag formula is:

 $$F_d = \frac{1}{2} \rho u^2 c_d A$$

That's a lot of numbers! Though, most of them are constants. Which, as far as I'm concerned, means that we can assume they're 1. The important part is $u^2$. The square of the current velocity is a component of the drag. So, let's look at how drag effects velocity in BulletState:

```
func update_speed(delta:float):
	speed -= drag * delta
	speed = max(speed, 0.0)
```

Velocity is mainly controlled by `speed`, the magnitude of the velocity. We can see here that BulletState validates speed by ensuring that it is positive (again, in practice, this doesn't _always_ end up being the case, just don't freak out if the debugger says that speed is negative for a bit) by saying `speed = max(speed, 0.0)`.

To give speed a more realistic model, we can try adding in `speed * speed` as a component in the subtraction.

```
func update_speed(delta:float):
	speed -= drag * speed * speed * delta
	speed = max(speed, 0.0)
```

As you might imagine, this instantly stops the player, whose default speed of 1000.0 causes a very large speed decrease right as they begin. Even at comically small drag coefficients for ObstacleParams/Air.tres, the slow-down is way too much.

The issue is that speed is in pixels/second. There are a lot of pixels. If we scaled speed by some amount before squaring it, the model should still work and work much more reasonably. We can call this the "drag unit conversion ratio" for speed to this magical drag world.

```
func update_speed(delta:float, max_speed:float):
	var drag_speed := speed / max_speed
	speed -= drag * drag_speed * drag_speed * delta
	speed = max(speed, 0.0)
```

With this new, still not terribly scientific function, the "speed" as far as the drag expression is concerned, is 1 when the player is moving at max speed, a fact that makes me comfortable.

Now, we have to feed whatever we want the max speed to be to all the users of this function. In the case of Bullet.gd, that means replacing `state.update_speed(delta)` with `state.update_speed(delta, INITIAL_SPEED)`, but if another script is using the function, there may be a different top speed in mind for that case. It's ok if the drag isn't totally consistent, just as long as it feels less... gluey.

For consistency, it might be better to give the max_speed argument a default value, maybe the speed of a typical speed boost, then scale everything off of that.

Make sure to set Air.tres back to a reasonable drag coefficient, then press play and the player should glide along much more nicely. I'll probably integrate these with fix-#8 if I get around to it.

