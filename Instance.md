Instance is a service that allows you to create instances. It is the first one you need to learn. Without it, the engine would be useless.

# Creating an instance
To create an instance, you have to use the `.new()` function.

```js
Instance.new("id", "type", parent)
```

This makes the most basic instance. It doesnt have any properties apart from the ones needed, and can be used as folders for other instances.

# The different classes

There are many different classes, from ones that you can see, to ones that are used for other purposes such as `Cooldown`.
Every class and there functions are in the `Instance` module.

# List of classes

## 2d
* Instance2d

* Sprite2d
* Camera2d

## Event
* Cooldown

## Misc
* Instance
* Service

# Classes
## 2d
* ### Instance2d
[Instance](#Instance) with a `position`, `rotation`, `rotationvelocity`, `velocity`, and `size`.

* ### Sprite2d
[Instance2d](#Instance2d) that is drawn to the screen dependent on its property `DrawData`

```js
{
Id: String,
Type: String,
Class: "Sprite2d",
ParentValue: ```[Instance](https://github.com/Nikaxe-dev/Instance2d/wiki/Instance)```js,
Move: Move(parent),
GetChildren: GetChildren(),
GetDescendents: GetDescendents(),
Script: Script(speed, instance),
Parent: Getter & Setter,
Position: ```[Vector2]()```js
}
```

* ### Camera2d

## Event
* ### Cooldown

## Misc
* ### Instance
* ### Service

