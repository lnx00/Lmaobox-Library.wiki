### `lnxLib.TF2.Prediction`

Movement prediction and simulation for entities

## Functions

- `.Player(player, ticks, deviation?)` Predicts the player movement and returns it as a table `{ pos : Vector3[], vel: Vector3[], onGround: bool[] }`.
- `.Projectile(player, speed, gravity, t)` Predicts the projectile trajectory if the given player would fire their projectile weapon. Returns `{ pos : Vector3[], vel: Vector3[] }`.