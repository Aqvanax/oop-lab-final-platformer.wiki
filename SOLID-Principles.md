# SOLID Principles

## S — Single Responsibility Principle

> A class should have only one reason to change.

**Well-applied:**

| Class | Single responsibility |
|---|---|
| `Entity` | Shared identity: position, health, hitbox |
| `HelpMethods` | Tile-level collision queries only |
| `LoadSave` | Sprite sheet loading from disk |
| `AudioManager` | Sound effect generation and playback |
| `TmxLoader` | Parsing `.tmx` map files |
| `GameOverlay` | Drawing the HUD lives/hearts only |
| `Projectile` | Cannonball movement and collision state |

**Acknowledged trade-off — `Playing.java`:**

`Playing` handles enemies, projectiles, the door, camera, player respawn/death, level progression, and input delegation. This violates SRP in a strict sense, but it is the typical trade-off for the central "game world" class in a small project. Splitting it further (e.g., a `CameraSystem` or `LevelProgression` class) would add indirection without meaningful benefit at this scale.

---

## O — Open/Closed Principle

> Classes should be open for extension, closed for modification.

**Enemy extension point:**

Adding a new enemy type requires only creating a new class that extends `Enemy`. `Playing` works against `Enemy` references — its update and draw loops do not need to change:

```java
// Playing.java — unchanged when new enemies are added
for (Enemy e : enemies) e.update(collisionLayer, player);
for (Enemy e : enemies) e.draw(g, xLvlOffset);
```

**State extension point:**

Adding a new game state (e.g., a settings screen) requires:
1. Creating a new class that extends `State`
2. Adding a constant to `Gamestate` enum
3. Adding one `case` branch to `Game.update()` and `Game.render()`

No existing state class needs modification.

**OCP limitation — enemy placement:** The update and draw loops are open for extension, but `loadEnemiesForCurrentLevel()` hard-codes enemy positions per level using `if (level == 0) { ... } else if (level == 1) { ... }`. Adding a new enemy type or a new level requires modifying this method. Level content is not open for extension without modification.

---

## L — Liskov Substitution Principle

> Objects of a subclass must be usable wherever the parent type is expected, without breaking correctness.

**Enemy hierarchy — maintained:**

`Pig` and `Cannon` both satisfy the `Enemy` contract:
- Both implement `update(int[][], Player)` and `draw(Graphics, int)`
- Both respond to `hurt()` (though differently: `Pig` takes HP damage; `Cannon` only triggers visual effects)
- Both expose `shouldRemove()` which `Playing` polls each tick. `Pig` sets it to `true` after its death animation finishes; `Cannon` never sets it — it is immortal and remains in the list permanently. Both behaviours are valid returns from `shouldRemove()` and cause no unexpected side effects in the caller.

`Playing` can substitute any `Enemy` subtype in its list without unexpected behaviour.

**State hierarchy — maintained:**

All four subclasses fully implement the `State` contract (all 8 abstract methods). `Game` dispatches to them via an enum switch on `Gamestate.state` — each state's `update()` and `draw()` follow the contract consistently, so swapping in any conforming subclass would not break the dispatch logic.

---

## I — Interface Segregation Principle

> Clients should not be forced to depend on methods they do not use.

**Trade-off in `State`:**

`State` is an abstract class with 8 abstract methods. Most states do not use all of them — for example, `Paused` provides empty bodies for four methods it has no use for:

```java
// Paused.java — forced to implement methods it does not use
@Override public void update()                     { }   // no per-tick logic needed
@Override public void keyReleased(KeyEvent e)      { }
@Override public void mousePressed(MouseEvent e)   { }
@Override public void mouseReleased(MouseEvent e)  { }
```

Note: `mouseClicked` and `mouseMoved` **are** implemented in `Paused` — they handle button hover and click for the Resume/Main Menu buttons.

A stricter ISP design would split `State` into separate interfaces (`Updateable`, `Drawable`, `KeyHandler`, `MouseHandler`) and let each state implement only what it needs. For a small project with four states, the current approach is an accepted pragmatic compromise.

---

## D — Dependency Inversion Principle

> High-level modules should depend on abstractions, not on concretions.

**Well-applied:**

- `Playing` stores enemies as `CopyOnWriteArrayList<Enemy>` — it depends on the `Enemy` abstraction.
- `utilz` package never imports from `entities`, `gamestates`, or any other game package — it is a pure utility layer with no upward dependencies.

**Partial violation — `Game` field declarations:**

`Game` declares its four screens as concrete types (`private Menu menu`, `private Playing playing`, `private Paused paused`, `private GameOver gameOver`), not as `State`. The field declarations do not follow DIP. In `Game.update()` and `Game.render()` the calls stay within the `State` contract (`update()`, `draw()`), but `Game.windowFocusLost()` calls `playing.windowFocusLost()` directly — a `Playing`-specific method absent from `State`. Using concrete types is a pragmatic choice that avoids casting when Playing-specific methods need to be called.

**Acknowledged violation — factory creation in `Playing`:**

`Playing.loadEnemiesForCurrentLevel()` directly instantiates concrete enemy classes:

```java
enemies.add(new Pig(ctrX(6),  standY(10, PIG_HITBOX_H)));
enemies.add(new Cannon(21 * TILE_SIZE, 6 * TILE_SIZE - CANNON_DRAW_H, -1, projectiles));
```

This couples `Playing` to `Pig` and `Cannon` at the creation point. The canonical DIP fix would be a factory or builder that returns `Enemy` references — but since all level configurations are hard-coded and there is no runtime-configurable enemy type, the direct instantiation is a deliberate simplification rather than an oversight.
