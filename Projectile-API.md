# Projectile API

## Overview

`Projectile`s are most commonly created to be fired in any of the [`Shoot`](../Sequence-API#aisequences-that-fire-projectiles) [`AISequence`](wiki/Sequence-API)s. To see a list of all the built-in `Shoot` methods, check [here](https://github.com/pffft/ld42/wiki/Sequence-API#aisequences-that-fire-projectiles).

The general way of defining a new `Projectile` is in-line, in the following way:

```C#
new Projectile {
  Size = Size.MEDIUM,
  Speed = Speed.FAST,
  ...
  AngleOffset = -30f
}
```

Such a `Projectile` could be fired with the following `AISequence`:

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
### Target
### AngleOffset
### Speed
### Size
### MaxTime
### Damage
### Velocity

## Customizeable Events

### OnDestroyTimeout
### OnDestroyOutOfBounds
### OnDestroyCollision

## Subclassing Projectile

Essentially all the fields are virtual to provide the ability to customize the set/get values. CustomUpdate, CustomMaterial, CustomCreate are methods you can override to implement custom behavior.