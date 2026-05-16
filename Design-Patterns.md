# Design Patterns — Các mẫu thiết kế trong dự án

Dự án áp dụng 4 design pattern, phần lớn xuất hiện tự nhiên khi giải quyết các vấn đề thực tế của game. Trang này giải thích từng pattern: vấn đề nó giải quyết, cách nó được implement, và điều gì sẽ xảy ra nếu không dùng nó.

---

## 1. State Pattern

### Vấn đề cần giải quyết

Game có nhiều "màn hình" khác nhau: Menu, Playing, Paused, Game Over. Mỗi màn hình phản ứng khác nhau với cùng một input (ví dụ: nhấn Esc trong Playing → Paused; nhấn Esc trong Paused → Playing).

**Cách đơn giản nhưng tệ:**
```java
// Game.java — nếu không dùng State Pattern
String currentScreen = "MENU";

public void update() {
    if (currentScreen.equals("MENU")) {
        // update menu logic
        if (startButtonClicked) currentScreen = "PLAYING";
    } else if (currentScreen.equals("PLAYING")) {
        // update game logic
        if (escPressed) currentScreen = "PAUSED";
        if (playerDead && livesLeft == 0) currentScreen = "GAME_OVER";
    } else if (currentScreen.equals("PAUSED")) {
        // update pause logic
        if (resumeClicked) currentScreen = "PLAYING";
    } else if (currentScreen.equals("GAME_OVER")) {
        // update game over logic
        if (retryClicked) currentScreen = "PLAYING";
    }
    // Thêm màn hình mới → phải sửa if-else này
}
```

Vấn đề:
- `Game.java` phình to theo số lượng màn hình
- Logic của Menu bị lẫn lộn với logic của Playing
- Thêm màn hình mới → phải sửa `Game.java`

### Giải pháp: State Pattern

```mermaid
classDiagram
    class Game {
        -Menu menu
        -Playing playing
        -Paused paused
        -GameOver gameOver
        +update() void
        +render(g) void
    }

    class Gamestate {
        <<enumeration>>
        MENU
        PLAYING
        PAUSED
        GAME_OVER
        QUIT
        +state Gamestate
    }

    class State {
        <<abstract>>
        #Game game
        +update()* void
        +draw(Graphics g)* void
        +keyPressed(KeyEvent e)* void
        +keyReleased(KeyEvent e)* void
        +mouseClicked(MouseEvent e)* void
        +mousePressed(MouseEvent e)* void
        +mouseReleased(MouseEvent e)* void
        +mouseMoved(MouseEvent e)* void
    }

    class Menu {
        +update() void
        +draw(g) void
        +keyPressed(e) void
    }

    class Playing {
        +update() void
        +draw(g) void
        +keyPressed(e) void
    }

    class Paused {
        +update() void
        +draw(g) void
        +keyPressed(e) void
    }

    class GameOver {
        +update() void
        +draw(g) void
        +keyPressed(e) void
    }

    Game --> Gamestate : "đọc state hiện tại"
    Game --> Menu
    Game --> Playing
    Game --> Paused
    Game --> GameOver
    State <|-- Menu
    State <|-- Playing
    State <|-- Paused
    State <|-- GameOver
```

### Cách hoạt động

```java
// Game.java — dispatch đơn giản dựa trên enum
public void update() {
    switch (Gamestate.state) {
        case MENU:      menu.update();     break;
        case PLAYING:   playing.update();  break;
        case PAUSED:    paused.update();   break;
        case GAME_OVER: gameOver.update(); break;
        case QUIT:      System.exit(0);    break;
    }
}
```

**Chuyển state:** Mỗi State tự quyết định khi nào chuyển:
```java
// Playing.java — tự chuyển sang Paused
case KeyEvent.VK_ESCAPE:
    Gamestate.state = Gamestate.PAUSED;
    break;

// Playing.java — tự chuyển sang GameOver
if (player.getLives() <= 0) {
    Gamestate.state = Gamestate.GAME_OVER;
}

// GameOver.java — tự chuyển về Playing
if (retryClicked) {
    playing.resetAll();
    Gamestate.state = Gamestate.PLAYING;
}
```

**Lợi ích thực tế:**
- `Menu.java` chỉ chứa logic của menu — không biết Playing tồn tại
- `Playing.java` chỉ lo game logic — không biết cách vẽ pause overlay
- Thêm màn hình `Settings` mới → tạo class mới extend `State`, thêm enum value — không sửa `Game.java`

---

## 2. Template Method Pattern

### Vấn đề cần giải quyết

Pig và Cannon đều là Enemy. Chúng đều cần: áp dụng gravity, kiểm tra ai ở trước mặt, animate. Nhưng cách AI của chúng hoàn toàn khác nhau.

**Nếu không có Template Method:**
```java
// Pig.java — phải tự làm gravity
public void update(int[][] lvlData, Player player) {
    // Copy gravity code từ Cannon (hoặc ngược lại)
    if (!isEntityOnFloor(hitbox, lvlData)) inAir = true;
    if (inAir) {
        velocityY += Constants.GRAVITY;
        // ...
    }
    patrol(lvlData); // AI riêng của Pig
}

// Cannon.java — lại copy gravity code
public void update(int[][] lvlData, Player player) {
    // Trùng lặp gravity code
    if (!isEntityOnFloor(hitbox, lvlData)) inAir = true;
    if (inAir) {
        velocityY += Constants.GRAVITY;
        // ...
    }
    shoot(); // AI riêng của Cannon
}
```

### Giải pháp: Template Method trong `Enemy`

```mermaid
classDiagram
    class Enemy {
        <<abstract>>
        +update(lvlData, player)* void
        +draw(g, xLvlOffset)* void
        +hurt(damage) void
        #applyGravity(lvlData) void
        #isWalkableTileAhead(lvlData) boolean
        #isWallAhead(lvlData) boolean
        #isPlayerInRange(player) boolean
        #updateAnimationTick(maxFrames) void
        #onAnimationEnd() void
    }

    class Pig {
        +update(lvlData, player) void
        +draw(g, xLvlOffset) void
        +hurt(damage) void
        -patrol(lvlData) void
        -updateState(player) void
        -tryHitPlayer(player) void
        #onAnimationEnd() void
    }

    class Cannon {
        +update(lvlData, player) void
        +draw(g, xLvlOffset) void
        +hurt(damage) void
        -shoot() void
        #onAnimationEnd() void
    }

    Enemy <|-- Pig : "kế thừa applyGravity,\nisWalkableTileAhead,\nupdateAnimationTick"
    Enemy <|-- Cannon : "kế thừa\nupdateAnimationTick"
```

**Template methods trong `Enemy` (được tái sử dụng):**

```java
// Enemy.java — viết một lần, Pig và Cannon đều dùng
protected void applyGravity(int[][] lvlData) {
    if (!isEntityOnFloor(hitbox, lvlData)) inAir = true;
    if (inAir) {
        velocityY += Constants.GRAVITY;
        if (velocityY > Constants.MAX_FALL_SPEED) velocityY = Constants.MAX_FALL_SPEED;
        if (canMoveHere(hitbox.x, hitbox.y + velocityY, hitbox.width, hitbox.height, lvlData)) {
            hitbox.y += velocityY;
        } else {
            hitbox.y = getEntityYPosAboveFloor(hitbox, velocityY);
            inAir = false;
            velocityY = 0;
        }
    }
}

protected void updateAnimationTick(int maxFrames) {
    aniTick++;
    if (aniTick >= aniSpeed) {
        aniTick = 0;
        aniIndex++;
        if (aniIndex >= maxFrames) {
            aniIndex = 0;
            onAnimationEnd(); // hook method — subclass override nếu cần
        }
    }
}

protected void onAnimationEnd() { } // default: không làm gì
```

**Hook method `onAnimationEnd()`:** Đây là điểm mở rộng của Template Method — Enemy không bắt buộc subclass override, nhưng cung cấp chỗ để "cắm vào":

```java
// Pig.java — override hook để xử lý HIT animation xong
@Override
protected void onAnimationEnd() {
    if (state == PIG_HIT) {
        state = alive ? PIG_IDLE : PIG_DEAD;
        aniIndex = 0;
    }
}

// Cannon.java — override hook để kết thúc SHOOT animation
@Override
protected void onAnimationEnd() {
    if (state == CANNON_SHOOT) {
        shooting = false;
        state = CANNON_IDLE;
    }
}
```

**Cách Pig.update() dùng template methods:**
```java
// Pig.java
@Override
public void update(int[][] lvlData, Player player) {
    if (!alive) { /* handle death */ return; }

    applyGravity(lvlData);          // từ Enemy — không copy
    patrol(lvlData);                 // riêng của Pig
    updateState(player);             // riêng của Pig
    updateAnimationTick(animations[state].length); // từ Enemy — không copy
    tryHitPlayer(player);            // riêng của Pig
}
```

---

## 3. Game Loop Pattern

### Vấn đề cần giải quyết

Game cần chạy liên tục, cập nhật physics và vẽ frame mà không block UI thread của Java (Event Dispatch Thread).

### Giải pháp: Fixed Timestep Game Loop

```mermaid
graph TD
    A["MainClass.main()\nnew Game()"] -->
    B["Game constructor\nnew Thread(this).start()"]
    B --> C["Game.run()\nchạy trên game thread riêng"]
    C --> D["Tính deltaU, deltaF\ndựa trên System.nanoTime()"]
    D --> E{deltaU >= 1?}
    E -->|"Có"| F["update()\nPhysics + AI + Collision\n120 lần/giây"]
    E -->|"Không"| G{deltaF >= 1?}
    F --> G
    G -->|"Có"| H["gamePanel.repaint()\nVẽ frame\ntối đa 60 FPS"]
    G -->|"Không"| I["Thread.sleep(1)\ngiải phóng CPU"]
    H --> I
    I --> D
```

```java
// Game.java — Fixed Timestep Game Loop
@Override
public void run() {
    double timePerFrame  = 1_000_000_000.0 / FPS_SET;  // 60 FPS
    double timePerUpdate = 1_000_000_000.0 / UPS_SET;  // 120 UPS

    long previousTime = System.nanoTime();
    double deltaU = 0, deltaF = 0;

    while (true) {
        long currentTime = System.nanoTime();
        deltaU += (currentTime - previousTime) / timePerUpdate;
        deltaF += (currentTime - previousTime) / timePerFrame;
        previousTime = currentTime;

        if (deltaU >= 1) { update(); deltaU--; }
        if (deltaF >= 1) { gamePanel.repaint(); deltaF--; }

        Thread.sleep(1);
    }
}
```

**Tại sao 120 UPS thay vì 60 UPS?**

Physics constants được tuning cho 120 UPS:
```java
// Constants.java
public static final float GRAVITY       = 0.13f;  // cộng 120 lần/giây
public static final float JUMP_SPEED    = -6.5f;  // áp dụng ngay lập tức
public static final float WALK_SPEED    = 1.3f;   // pixel/update
```

120 UPS = 120 lần gravity cộng mỗi giây → vật lý mượt và chính xác hơn 60 UPS. Nếu đổi sang 60 UPS mà không điều chỉnh `GRAVITY`, nhân vật sẽ rơi chậm hơn và nhảy cao hơn.

**Vấn đề Micro-bouncing:** Nếu game loop không fixed timestep, khi nhân vật đứng trên sàn, `velocityY` liên tục được cộng với `GRAVITY` rồi lại reset về 0 mỗi frame. Với frame time không đồng đều, đôi khi `velocityY * frameTime` lớn đủ để "chui qua" sàn và lại bị đẩy lên — nhân vật rung lắc. Fixed 120 UPS giải quyết điều này.

---

## 4. Singleton-like Pattern — `AudioManager`

### Vấn đề cần giải quyết

Nhiều class cần phát âm thanh (`Player`, `Pig`, `Cannon`, `Playing`). Nếu mỗi class tự tạo và quản lý audio system riêng:
- Tốn RAM (nhiều instance)
- Không kiểm soát được volume/mute toàn cục
- Khó test (phải mock nhiều nơi)

### Giải pháp: Static Utility Class (Singleton-like)

```mermaid
classDiagram
    class AudioManager {
        <<utility>>
        -Map~Integer, byte[]~ sfxCache$
        -boolean initialized$
        -boolean muted$
        +init()$ void
        +play(sfxId)$ void
        +setMuted(m)$ void
        -generateJump()$ byte[]
        -generateAttack()$ byte[]
        -generateHit()$ byte[]
        ...
    }

    class Player {
        +takeDamage() void
    }
    class Pig {
        +hurt(damage) void
    }
    class Cannon {
        -shoot() void
    }
    class Playing {
        +update() void
    }

    Player ..> AudioManager : "play(SFX_JUMP)\nplay(SFX_HIT)"
    Pig ..> AudioManager : "play(SFX_ENEMY_DIE)"
    Cannon ..> AudioManager : "play(SFX_CANNON)"
    Playing ..> AudioManager : "play(SFX_LEVEL_DONE)"
```

```java
// Game.java — init 1 lần khi start
public Game() {
    AudioManager.init(); // tạo và cache tất cả SFX
    // ...
}

// Player.java — dùng từ bất kỳ đâu
public void takeDamage() {
    AudioManager.play(AudioManager.SFX_HIT);
    // ...
}

// Cannon.java
private void shoot() {
    AudioManager.play(AudioManager.SFX_CANNON);
    // ...
}
```

**Procedural Audio — tạo âm thanh bằng toán học:**

Thay vì load file `.wav` (phụ thuộc file system, phải handle FileNotFoundException), `AudioManager` tạo âm thanh bằng hàm sóng:

```java
// Âm thanh nhảy: sóng sin với tần số tăng dần (rising chirp)
private static byte[] generateJump() {
    int samples = (int)(SAMPLE_RATE * 0.15); // 0.15 giây
    byte[] buf = new byte[samples];
    for (int i = 0; i < samples; i++) {
        float t = (float) i / SAMPLE_RATE;
        float progress = (float) i / samples;
        float freq = 300 + 600 * progress; // 300Hz → 900Hz
        float vol = 60 * (1 - progress);   // fade out
        buf[i] = (byte)(vol * Math.sin(2 * Math.PI * freq * t));
    }
    return buf;
}
```

---

## 5. Observer-like Pattern — Input Handling

### Vấn đề cần giải quyết

Input (bàn phím, chuột) xảy ra trên **Event Dispatch Thread** của Swing, nhưng game logic chạy trên **Game Thread** riêng. Hai thread không được trực tiếp gọi nhau vì race condition.

### Giải pháp: Listener + Delegation

```mermaid
flowchart TD
    subgraph EDT["🎮  Swing EDT — Event Dispatch Thread"]
        direction TB
        INPUT(["Người dùng nhấn phím\nhoặc click chuột"])
        INPUT --> KI["KeyboardInputs / MouseInputs\nimplements KeyListener, MouseListener"]
        KI --> ROUTE{"Gamestate.state?"}
        ROUTE -->|PLAYING| PK["playing.keyPressed(e)"]
        ROUTE -->|MENU|    MK["menu.keyPressed(e)"]
        ROUTE -->|PAUSED|  PAK["paused.keyPressed(e)"]
        PK --> FLAG["player.setJump(true)\nplayer.setLeft(true)\n...\njumpPressed = true ✓"]
    end

    FLAG -->|"Ghi flag vào Player object\n⟵ cầu nối giữa 2 thread ⟶"| READ

    subgraph GT["⚙️  Game Thread — chạy 120 lần / giây"]
        direction TB
        LOOP(["Game.run()\nFixed-timestep loop"])
        LOOP --> UPD["playing.update()"]
        UPD  --> READ["player.update(lvlData)\nĐọc flag từ Player object"]
        READ --> PHY["jumpPressed = true\n→ velocityY = JUMP_SPEED\n→ inAir = true"]
        PHY  --> ANI["Cập nhật vị trí · Gravity\nAnimation · Collision"]
        ANI  --> LOOP
    end

    style EDT  fill:#0d1f3a,color:#90c8ff,stroke:#3366aa
    style GT   fill:#0d2a0d,color:#90ee90,stroke:#336633
    style FLAG fill:#3a2800,color:#ffd700,stroke:#cc8800
    style READ fill:#3a2800,color:#ffd700,stroke:#cc8800
```

```java
// KeyboardInputs.java — Listener pattern
public class KeyboardInputs implements KeyListener {
    private Game game;

    @Override
    public void keyPressed(KeyEvent e) {
        switch (Gamestate.state) {
            case PLAYING: game.getPlaying().keyPressed(e); break;
            case PAUSED:  game.getPaused().keyPressed(e);  break;
            case MENU:    game.getMenu().keyPressed(e);    break;
        }
    }
}
```

`KeyboardInputs` không biết gì về Player hay physics — nó chỉ forward event đến đúng State. Mỗi State tự biết phải làm gì với event đó.

**Thread safety qua `CopyOnWriteArrayList`:**

```java
// Playing.java — dùng CopyOnWriteArrayList thay ArrayList
CopyOnWriteArrayList<Enemy> enemies;
CopyOnWriteArrayList<Projectile> projectiles;
```

Nếu dùng `ArrayList`, vòng lặp `for (Enemy e : enemies)` trong game thread có thể bị interrupt bởi `enemies.add()` hoặc `enemies.remove()` → `ConcurrentModificationException`. `CopyOnWriteArrayList` tạo bản copy khi iterate → an toàn.
