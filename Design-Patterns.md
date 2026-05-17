# Design Patterns

## 1. State Pattern

**Problem:** A game has multiple distinct screens (menu, gameplay, pause, game over) each with completely different input handling and rendering logic. Nesting all cases inside `if/else` blocks makes the code fragile and hard to extend.

**Solution:** Each screen is a separate class that encapsulates its own logic. A global `Gamestate.state` enum value selects the active state; `Game.update()` and `Game.render()` delegate to it.

```java
// Gamestate.java
public enum Gamestate {
    PLAYING, MENU, PAUSED, GAME_OVER, QUIT;
    public static Gamestate state = MENU;   // mutable global switch
}

// Game.update()
switch (Gamestate.state) {
    case MENU:      menu.update();     break;
    case PLAYING:   playing.update();  break;
    case PAUSED:    paused.update();   break;
    case GAME_OVER: gameOver.update(); break;
    case QUIT:      System.exit(0);    break;
}
```

**Transitions** are triggered inside each state class:
- `Playing.keyPressed()` → `Gamestate.state = Gamestate.PAUSED` (Esc key)
- `Playing.update()` → `Gamestate.state = Gamestate.GAME_OVER` (player out of lives)
- `GameOver` → `playing.resetAll()` + `Gamestate.state = Gamestate.PLAYING` (restart)

**Known limitation:** `Gamestate.state` is a `public static` mutable field. Any class anywhere in the codebase can read or write it directly — there is no central context object controlling transitions. In a stricter State Pattern implementation, only the context (Game) would be allowed to change the active state. Here, transitions are scattered: `Playing`, `Menu`, `GameOver`, and `Paused` all write to `Gamestate.state` directly. This works but gives up the encapsulation benefit of a true State Pattern.

**Paused rendering reuse:** The `PAUSED` render path calls `playing.draw(g)` first, then `paused.draw(g)` on top — the pause overlay is drawn over a live game frame without duplicating rendering code.

---

## 2. Template Method Pattern

**Problem:** `Pig` and `Cannon` share structural behavior (animation tick counting, end-of-animation callbacks) but their AI logic is completely different.

**Solution:** `Enemy` defines a concrete `updateAnimationTick(maxFrames)` method and an overridable `onAnimationEnd()` hook. Subclasses call the shared tick counter and override only the end-of-animation response.

```java
// Enemy.java — concrete shared method
protected void updateAnimationTick(int maxFrames) {
    aniTick++;
    if (aniTick >= aniSpeed) {
        aniTick = 0;
        aniIndex++;
        if (aniIndex >= maxFrames) {
            aniIndex = 0;
            onAnimationEnd();   // ← hook
        }
    }
}

// Enemy.java — default hook (no-op)
protected void onAnimationEnd() { }

// Pig.java — override: exit HIT state after animation completes
@Override
protected void onAnimationEnd() {
    if (state == PIG_HIT) {
        state = alive ? PIG_IDLE : PIG_DEAD;
        aniIndex = 0;
        prevState = state;
    }
}

// Cannon.java — override: return to IDLE after SHOOT animation
@Override
protected void onAnimationEnd() {
    if (state == CANNON_SHOOT) {
        shooting = false;
        state = CANNON_IDLE;
    }
}
```

`applyGravity()` is another concrete method in `Enemy` available for subclasses that need it. `Pig` calls it every update; `Cannon` does not — it is stationary.

---

## 3. Game Loop Pattern

**Problem:** Physics and AI must run at a consistent rate regardless of how fast the display can render frames.

**Solution:** A fixed-timestep accumulator separates logic updates (120 UPS) from rendering (60 FPS). Both run on a single dedicated background thread.

```java
final double timePerUpdate = 1_000_000_000.0 / 120;  // ~8.33 ms
final double timePerFrame  = 1_000_000_000.0 / 60;   // ~16.67 ms

while (true) {
    long now = System.nanoTime();
    deltaU += (now - prev) / timePerUpdate;
    deltaF += (now - prev) / timePerFrame;
    prev = now;

    while (deltaU >= 1) {   // catch-up if logic falls behind
        update();
        updates++;
        deltaU--;
    }

    if (deltaF >= 1) {
        gamePanel.repaint();
        frames++;
        deltaF--;
    }
    Thread.sleep(1);   // yield CPU briefly
}
```

All physics constants (`GRAVITY = 0.13f`, `JUMP_SPEED = -6.5f`, `CANNON_SHOOT_DELAY = 420 ticks`) are tuned for 120 UPS so behavior is deterministic across machines.

---

## 4. Static Utility Class — AudioManager

**Problem:** Sound effects must be available everywhere in the game without passing an audio manager reference through every constructor.

**Solution:** `AudioManager` is a fully static class with no instances. It generates all 8 SFX procedurally from mathematical waveforms at startup, caches the raw PCM byte arrays, and plays them on throwaway threads so audio never blocks the game loop.

```java
public class AudioManager {
    public static final int SFX_JUMP = 0, SFX_ATTACK = 1, SFX_HIT = 2,
                            SFX_ENEMY_DIE = 3, SFX_CANNON = 4,
                            SFX_DOOR_OPEN = 5, SFX_LEVEL_DONE = 6, SFX_GAME_OVER = 7;

    private static final Map<Integer, byte[]> sfxCache = new HashMap<>();

    public static void init() { /* generates and caches all 8 SFX once */ }

    public static void play(int sfxId) {
        if (muted || !initialized) return;
        byte[] data = sfxCache.get(sfxId);
        if (data == null) return;
        new Thread(() -> {
            Clip clip = AudioSystem.getClip();
            clip.open(FORMAT, data, 0, data.length);
            clip.start();
        }, "SFX-" + sfxId).start();
    }
}
```

No WAV files are loaded. Each sound is a short PCM buffer generated with sine waves, square waves, or noise — for example, the jump sound is a rising-frequency chirp (300 Hz → 900 Hz over 0.15 s), and the enemy-death sound uses a square wave for a retro feel.

Called globally with: `AudioManager.play(AudioManager.SFX_JUMP);`

---

## 5. Listener Delegation — Input Handling

**Problem:** Swing's Event Dispatch Thread (EDT) delivers keyboard and mouse events asynchronously, while game logic runs on a separate game thread. Direct method calls from event handlers into game state would create race conditions.

**Solution:** `KeyboardInputs` implements `KeyListener`; `MouseInputs` implements `MouseListener` and `MouseMotionListener`. Both hold a reference to `GamePanel` and forward events directly to the active state's handler — no queueing, no `game.update()` involvement.

`KeyboardInputs` switches on `Gamestate.state` and calls the matching state's `keyPressed`/`keyReleased` directly. `MouseInputs` uses an internal `dispatch(Consumer<State>)` helper that does the same switch for all mouse events in one place.

The game thread then reads the resulting flag fields (`left`, `right`, `jumpKeyHeld`, `attacking`, etc.) that were set through the state → player call chain, producing a lightweight shared-memory communication pattern between the EDT and the game thread.

```java
// KeyboardInputs.java — holds a reference to gamePanel, not game directly
@Override
public void keyPressed(KeyEvent e) {
    switch (Gamestate.state) {
        case MENU:      gamePanel.getGame().getMenu().keyPressed(e);     break;
        case PLAYING:   gamePanel.getGame().getPlaying().keyPressed(e);  break;
        case PAUSED:    gamePanel.getGame().getPaused().keyPressed(e);   break;
        case GAME_OVER: gamePanel.getGame().getGameOver().keyPressed(e); break;
    }
}
```

Input events are not queued; only the latest state of each key flag matters. `Playing.windowFocusLost()` calls `player.resetDirBooleans()` to clear stale held-key flags when the window loses focus.
