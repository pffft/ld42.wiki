# Projectile API

## Overview

`Projectile`s are most commonly created to be fired in any of the [`Shoot`](Sequence-API#aisequences-that-fire-projectiles) [`AISequence`](Sequence-API)s.

The general way of defining a new `Projectile` is in-line, in the following way:

```C#
new Projectile {
  Size = Size.MEDIUM,
  Speed = Speed.FAST,
  ...
  AngleOffset = -30f
}
```

Such a `Projectile` could be fired with the following [`AISequence`](Sequence-API):

```C#
new Shoot1
(
  new Projectile 
  { 
    Size = Size.MEDIUM 
  }
);
```

## Customizeable Variables

Below is a list of the variables you can set.

### Start

The spawning location of this `Projectile`. This is of type `ProxyVector3`, which accepts `Vector3`s, but also specifies a few "live" locations defined in `AISequence`. These consist of the following:

* `PLAYER_POSITION`: The current position of the Player.
* `DELAYED_PLAYER_POSITION`: If the `AISequence` `PlayerLock` is set to true, then returns the position of the Player as of the time when that method was called. Otherwise, returns the same as `PLAYER_POSITION`.
* `LEADING_PLAYER_POSITION`: The current position of the Player, plus their current velocity. Can be used to "lead" ahead of players slightly. This is slightly jittery because it depends on the Player's input, but is more accurate than `SMOOTHED_LEADING_PLAYER_POSITION`.
* `SMOOTHED_LEADING_PLAYER_POSITION`: Like `LEADING_PLAYER_POSITION`, but smooths the Player's input data over a few frames. This gets updated every time it is called; therefore, if you use this variable infrequently, your `Projectile` might be using a significantly out of date Player position. It's best to use this if you have rapid-fire `Projectile`s that value appearing smooth over being accurate.
* `BOSS_POSITION`: The current position of the Boss.
* `RANDOM_IN_ARENA`: Randomly chooses any position that is valid in the current arena's shape and size.

There are additionally a few constants referring to positions in the arena that may be useful, and can be found in `World.Arena`. They take the form `[DIRECTION]_[DISTANCE]`, where `[DIRECTION]` is one of:

* NORTH
* SOUTH
* EAST
* WEST

and `[DISTANCE]` is one of:

* CLOSE
* MED
* FAR

There is a constant for the center of the arena in `World.Arena`, conveniently named `CENTER`. 

By default, `Start = BOSS_POSITION` so that `Projectile`s originate from the Boss's current position. However, any `Vector3` is valid. Keep in mind that the `x` component of the `Vector3` refers to the left-right location, the `z` component to the up-down location, and the `y` component to the height above the arena. Because the `Projectile`s have a height, it is recommended to set the start position to be nonzero, or else they will visually clip into the ground. Every constant described so far has its `y` component equal to a constant, `BOSS_HEIGHT`, defined in `World.Arena` to combat this; it is recommended that any custom positions use this `y` value as well.

### Target

Provides the initial direction that the `Projectile` will aim at. This is of type `ProxyVector3`, just like `Start`, and is in absolute coordinates (that is, it is not relative to `Start`). 

By default, `Target = DELAYED_PLAYER_POSITION`, and so `Projectile`s will by default respect the `PlayerLock` move. If you explicitly want your `Projectile` to always follow the Player, you can set `Target = PLAYER_POSITION` instead. 

### AngleOffset

The amount of (clockwise) degrees offset from the zero line this `Projectile` will fire. The zero line is defined as the vector originating at `Start` and ending at `Target`. For example, if you have `Start = new Vector3(0, 0, 0)` and `Target = new Vector3(0, 0, -1)`, the zero line will be pointing straight south in the arena. If you then were to have `AngleOffset = 45` with the same `Start` and `Target`, the firing line is rotated 45 degrees clockwise to point south-west. 

This parameter is commonly used to vary the orientation of a `Projectile` without needing to change the `Target` every time; for example, if you wanted to sweep an arc of `Projectile`s from -30 to +30 degrees relative to the Player's position, you would have to do some complex math involving trigonometry to get `Target` to be correct. Instead, you can simply do:

```C#
For(-30, 30, 1, 
  angle => new Shoot1(new Projectile { AngleOffset = angle })
)
```

By default, `AngleOffset = 0`.

### Speed

How fast this `Projectile` moves. There is an enum representing valid `Speed` values in `BossCore.Speed`. `BossCore` is included by default in the templates, and so is usually referred to as just `Speed`. The speed values are defined in units per second. 

By default, `Speed = Speed.MEDIUM`, for a speed of 25 units per second.

### Size

How large this `Projectile` is. Valid `Size` values are found in the `Projectiles.Size` enum, and are reproduced below:

* `TINY`: 1 unit (in diameter)
* `SMALL`: 1.5 units
* `MEDIUM`: 2 units
* `LARGE`: 2.5 units
* `HUGE`: 3 units

For default `Projectile`s, this also affects the damage the `Projectile` does, as well as its color. 

Damage is determined using the formula `(INDEX + 0.5) * 2`, where `INDEX` refers to the position of the `Size` in the list above (with `TINY = 0`). For example, to find the damage of a `Size.SMALL` projectile, you start by looking up its index in the list above. Because it is index number `1`, we conclude it does `(1 + 0.5) * 2 = 3` damage.

The color of the `Projectile` is determined by its `Size`, unless otherwise specified. `TINY` and `SMALL` `Projectile`s are blue; `MEDIUM` `Projectile`s are orange; and `LARGE` and `HUGE` `Projectile`s are orange-red. To help aid in identification, every built-in subclass of `Projectile` (such as `ProjectileHoming`) picks a custom color to apply to every `Projectile` of its type (such as purple for `ProjectileHoming`). If you want a custom color for your `Projectile`, see [how to subclass `Projectile`](#Subclassing-Projectile).

By default, `Size = Size.SMALL`.

### MaxTime

The amount of time (in seconds) this `Projectile` will stay in play before disappearing. Normally, a `Projectile` will die when it either collides with the Player (or their shield), or when it goes too far off of the arena. There is an additional time limit that you can set via `MaxTime`. 

When a `Projectile` dies due to being active for longer than `MaxTime` seconds, it will call the `OnDeathTimeout` callback. 

By default, `MaxTime = 10`.

### Damage
### Velocity

The `Velocity` value will be set to (roughly):

```C#
Velocity = Speed * (Target - Start).normalized
```

You shouldn't really touch this value in the constructor or object initializer, because the default value will overwrite any customization you do here. If you want to specify a direction the `Projectile` moves in, you should set `Start` and `Target` appropriately; if you want more complex behavior for moving a `Projectile`, such as varying the `Velocity` over time, see [how to subclass `Projectile`](#Subclassing-Projectile).

## Customizeable Events

### OnDestroyTimeout
### OnDestroyOutOfBounds
### OnDestroyCollision

## Builtin Projectile Types

### Projectile
### ProjectileHoming
### ProjectileCurving
### ProjectileLightning
### ProjectileReverse
### ProjectileDeathHex

## Subclassing Projectile

Essentially all the fields are virtual to provide the ability to customize the set/get values. CustomUpdate, CustomMaterial, CustomCreate are methods you can override to implement custom behavior.