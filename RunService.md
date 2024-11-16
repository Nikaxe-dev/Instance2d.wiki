`RunService` is the module responsible for running the actual game itself. On `RunService.frame(deltatime)` it computes the logic for every instance, then draws every instance inside the `Screen`.

# Properties
* `TargetFrameRate`: The target fps of the game. It isn't actually used inside the framework, just used when your making the gameloop run.
* `GameSpeed`: The speed the game runs at. It wont effect deltatime, only the deltatime given. (Dont set this as a percentage.)

# Functions