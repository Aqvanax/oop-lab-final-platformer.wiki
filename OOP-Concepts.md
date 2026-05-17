# OOP Concepts

## 1. Abstraction

Abstract classes hide implementation complexity behind a clean interface.

**`Entity`** defines the shared contract for every game actor without knowing which concrete type it is:

```java
public abstract class Entity {
    protected float x, y;
    protected int maxHealth, currentHealth;
    protected boolean alive;
    protected Rectangle2D.Float hitbox;

    public void hurt(int damage) { ... }   // shared damage logic
    public boolean isAlive()     { ... }
    public Rectangle2D.Float getHitbox() { ... }
}
```

`Entity` does not contain any movement or animation code. It does have a protected `drawHitbox(Graphics g)` debug helper (draws the collision rectangle in red), but all production sprite rendering belongs to subclasses.

**`Enemy`** adds a second layer of abstraction for all enemy types:

```java
public abstract class Enemy extends Entity {
    protected void applyGravity(int[][] lvlData) { ... }   // concrete — shared
    protected boolean isWallAhead(int[][] lvlData) { ... } // concrete — shared
    protected boolean isWalkableTileAhead(int[][] lvlData) { ... }

    public abstract void update(int[][] lvlData, Player player); // each enemy decides its own AI
    public abstract void draw(Graphics g, int xLvlOffset);
}
```

Callers in `Playing.update()` work only through `Enemy` — they never need to know whether an enemy is a `Pig` or a `Cannon`.

---

## 2. Encapsulation

Each class manages its own state; external code can only observe or trigger behavior through a narrow public API.

**`Player`** hides all physics mechanics as private fields:

```java
private int coyoteTimer;                          // grace ticks after leaving edge
private static final int COYOTE_TIME = 6;

private int jumpBufferTimer;                      // ticks an early jump press stays valid
private static final int JUMP_BUFFER_TIME = 8;

private boolean invincible;
private int invincibleTick;
private static final int INVINCIBLE_DURATION = 90; // ticks of post-hit protection

private int hitFlashTick;                         // ticks of HIT animation
```

External code only calls:
- `player.setLeft(true)` / `player.setRight(true)` — from keyboard input
- `player.setJump(boolean)` — manages key-held state internally
- `player.setAttacking(boolean)` — guards double-trigger
- `player.takeDamage()` — checks invincibility internally; external callers cannot bypass it

**`Cannon`** encapsulates its shoot timer privately; `Playing` never queries it:

```java
private int shootTimer;
// Cannon.update() increments shootTimer and calls shoot() internally
// at every CANNON_SHOOT_DELAY (420 ticks = 3.5 s)
```

---

## 3. Inheritance

Subclasses reuse shared logic from parent classes and override only what differs.

### Entity → Player

`Player` inherits `x, y, hitbox, maxHealth, currentHealth, alive, hurt()` from `Entity` and adds all player-specific fields (animation, physics, input flags).

### Entity → Enemy → Pig / Cannon

`Enemy` inherits the hitbox and health system from `Entity`, then adds:
- `applyGravity()` — shared by `Pig` (Cannon does **not** call this — it is stationary)
- `isWallAhead()`, `isWalkableTileAhead()` — patrol helpers used by `Pig`
- `updateAnimationTick(maxFrames)` + `onAnimationEnd()` hook — shared animation driver

**`Pig`** overrides `update()` with patrol + attack AI, and overrides `hurt()` to enter the HIT animation state:

```java
@Override
public void hurt(int damage) {
    super.hurt(damage);
    state = alive ? PIG_HIT : PIG_DEAD;
    ...
}
```

**`Cannon`** overrides `update()` with direction-tracking + periodic shooting, and overrides `hurt()` to produce only a visual flash + shake effect without reducing HP:

```java
@Override
public void hurt(int damage) {
    hitFlashTick = HIT_FLASH_DURATION;  // no super.hurt() call — Cannon is immortal
    shakeTick    = SHAKE_DURATION;
}
```

### State → Menu / Playing / Paused / GameOver

All four game screens inherit from `State` and share the reference to `Game`. They must implement all 8 abstract methods (`update`, `draw`, `keyPressed`, `keyReleased`, `mouseClicked`, `mousePressed`, `mouseReleased`, `mouseMoved`).

---

## 4. Polymorphism

A single call dispatches to different implementations based on the runtime type.

**Enemy loop in `Playing.update()`:**

```java
// Playing.update()
for (Enemy e : enemies) {
    e.update(collisionLayer, player);  // calls Pig.update() or Cannon.update()
}
enemies.removeIf(Enemy::shouldRemove);

// Playing.draw()
for (Enemy e : enemies) {
    e.draw(g, xLvlOffset);            // calls Pig.draw() or Cannon.draw()
}
```

`Playing` never inspects the concrete type. A `Pig` patrols and attacks on contact; a `Cannon` tracks the player and fires projectiles — all through the same two method calls.

**State dispatch in `Game.update()`:**

```java
switch (Gamestate.state) {
    case MENU:      menu.update();     break;
    case PLAYING:   playing.update();  break;
    case PAUSED:    paused.update();   break;
    case GAME_OVER: gameOver.update(); break;
}
```

Each `State` subclass updates only what it owns. `Paused` draws on top of `Playing`'s frame — the overlay is achieved by calling `playing.draw(g)` before `paused.draw(g)`, reusing `Playing`'s polymorphic rendering.
