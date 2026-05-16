# OOP Concepts — Các khái niệm OOP trong dự án

Trang này phân tích 4 trụ cột OOP — **Abstraction, Encapsulation, Inheritance, Polymorphism** — thông qua code thực tế của dự án. Mỗi khái niệm đi kèm:
- Định nghĩa ngắn
- Nơi áp dụng trong code
- Giải thích tại sao thiết kế như vậy, không đơn giản hơn

---

## 1. Abstraction — Trừu tượng hóa

> **Định nghĩa:** Ẩn đi chi tiết cài đặt cụ thể, chỉ expose những gì cần thiết qua interface/abstract class.

### 1.1 Abstract class `Entity`

`Entity` đại diện cho mọi "vật thể có thể va chạm và có máu" trong game — Player, Pig, Cannon đều là Entity.

```mermaid
classDiagram
    class Entity {
        <<abstract>>
        +hurt(damage) void
        +isAlive() boolean
        +getHitbox() Rectangle2D.Float
        #initHitbox(w, h) void
    }
    note for Entity "Entity KHÔNG biết mình là\nPlayer hay Enemy.\nNó chỉ biết: có vị trí,\ncó hitbox, có máu."
```

**Tại sao `Entity` phải là abstract?**

Vì không có thứ gì trong game là "một Entity thuần" — bạn không thể `new Entity()` vì Entity không biết mình trông như thế nào, không biết mình di chuyển thế nào. Nó chỉ đóng gói những gì chắc chắn giống nhau: vị trí `(x, y)`, hitbox, máu.

**Nếu không có `Entity`** — mỗi class phải tự định nghĩa hitbox riêng:
```java
// Không có Entity — code sẽ trùng lặp khắp nơi:
class Player {
    private float x, y;
    private Rectangle2D.Float hitbox;
    private int health;
    private void initHitbox() { ... }  // copy
}
class Pig {
    private float x, y;
    private Rectangle2D.Float hitbox;
    private int health;
    private void initHitbox() { ... }  // paste
}
```

### 1.2 Abstract class `Enemy`

`Enemy` là tầng trừu tượng thứ hai — nó biết rằng mình là kẻ thù, có AI cơ bản (gravity, patrol checking), nhưng không biết mình là Pig hay Cannon.

```java
// Enemy.java — abstract methods bắt buộc subclass implement
public abstract void update(int[][] lvlData, Player player);
public abstract void draw(Graphics g, int xLvlOffset);
```

`update()` và `draw()` là **abstract** vì mỗi loại kẻ thù có hành vi và hình ảnh khác nhau hoàn toàn — Pig tuần tra và tấn công cận chiến, Cannon đứng yên và bắn đạn.

### 1.3 Abstract class `State`

`State` trừu tượng hóa khái niệm "màn hình của game" — Menu, Playing, Paused, GameOver đều là State.

```java
// State.java — skeleton cho mọi game state
public abstract void update();
public abstract void draw(Graphics g);
public abstract void keyPressed(KeyEvent e);
// ...
```

`Game.java` chỉ cần gọi `currentState.update()` và `currentState.draw(g)` — không cần biết đang ở màn nào.

---

## 2. Encapsulation — Đóng gói

> **Định nghĩa:** Gộp dữ liệu và các phương thức thao tác dữ liệu đó vào cùng một class, kiểm soát truy cập từ bên ngoài bằng access modifier.

### 2.1 Encapsulation trong `Player` — Game Mechanics

`Player` là ví dụ điển hình nhất về Encapsulation trong dự án. Các kỹ thuật game phức tạp được **ẩn hoàn toàn** bên trong class — bên ngoài chỉ cần gọi `player.update()` và `player.render()`.

Sơ đồ dưới thể hiện ý tưởng cốt lõi: **Playing.java chỉ thấy 3 methods đơn giản (xanh lá), toàn bộ cơ chế phức tạp nằm ẩn bên trong (vàng) và không thể truy cập từ ngoài**.

```mermaid
flowchart LR
    subgraph EXT["Playing.java — nhìn thấy"]
        A1["setJump(true)"]
        A2["takeDamage()"]
        A3["update(lvlData)"]
    end

    A1 --> CT
    A1 --> JB
    A2 --> INV
    A3 --> CT
    A3 --> JB
    A3 --> INV

    subgraph INT["Ben trong Player class  —  private, Outside KHÔNG thể chạm vào"]
        CT["COYOTE TIME\nprivate coyoteTimer\nprivate COYOTE_TIME = 6\n\nSau khi bước ra khỏi mép:\nvẫn có thể nhận 6 ticks để nhấn nhảy"]
        JB["JUMP BUFFER\nprivate jumpBufferTimer\nprivate JUMP_BUFFER_TIME = 8\n\nNhảy 8 ticks trước khi chạm đất:\ngame tự động kích hoạt khi chạm sàn"]
        INV["INVINCIBILITY FRAMES\nprivate invincible\nprivate invincibleTick\nprivate INVINCIBLE_DURATION = 90\n\nSau khi bị đánh: miễn dịch 90 ticks\nkhông mất thêm mạng liên tiếp"]
    end

    style EXT fill:#0d2a0d,color:#90ee90,stroke:#44aa44
    style INT fill:#2a1800,color:#ffcc77,stroke:#aa6600
    style CT  fill:#1a1200,color:#ffe088,stroke:#886600
    style JB  fill:#1a1200,color:#ffe088,stroke:#886600
    style INV fill:#1a1200,color:#ffe088,stroke:#886600
```

```java
// Player.java — toàn bộ coyote time logic ẩn bên trong
private int coyoteTimer;                    // private — ngoài không thấy
private static final int COYOTE_TIME = 6;  // private — ngoài không thấy

private void updatePhysics(int[][] lvlData) {
    boolean onFloor = isEntityOnFloor(hitbox, lvlData);
    if (!inAir && onFloor) {
        coyoteTimer = COYOTE_TIME;  // reset timer khi đứng trên sàn
    } else if (coyoteTimer > 0) {
        coyoteTimer--;              // đếm ngược khi lơ lửng
    }
    // Nhảy được nếu coyoteTimer > 0 dù đã rời sàn
    if (jumpPressed && (!inAir || coyoteTimer > 0)) {
        velocityY = JUMP_SPEED;
        coyoteTimer = 0;
    }
}
```

**Tại sao phải private?** Nếu `coyoteTimer` là `public`, code trong `Playing.java` có thể vô tình set `player.coyoteTimer = 0` → xóa grace period → nhân vật không nhảy được ở mép → gameplay bug. Encapsulation ngăn điều này.

#### Jump Buffer (Đệm lệnh nhảy)

```java
// Player.java — jump buffer hoàn toàn ẩn bên trong
private int jumpBufferTimer;
private static final int JUMP_BUFFER_TIME = 8;

public void setJump(boolean pressed) {
    if (pressed && !jumpKeyHeld) {
        jumpBufferTimer = JUMP_BUFFER_TIME; // kích hoạt buffer ngay
    }
    jumpKeyHeld = pressed;
}

// Khi chạm đất, tự động nhảy nếu buffer còn hiệu lực:
if (jumpBufferTimer > 0) {
    velocityY = JUMP_SPEED;
    inAir = true;
    jumpBufferTimer = 0;
}
```

Người dùng nhấn Space trước khi nhân vật chạm đất 8 ticks → game vẫn nhảy. Playing.java không cần biết điều này tồn tại.

#### Invincibility Frames (Khung miễn dịch)

```java
// Player.java
private boolean invincible;
private int invincibleTick;
private static final int INVINCIBLE_DURATION = 90; // 90 updates = 0.75 giây

public void takeDamage() {
    if (invincible || !alive) return;  // bảo vệ từ bên trong
    currentHealth--;
    if (currentHealth > 0) {
        invincible = true;
        invincibleTick = 0;
    }
}
```

`Playing.java` chỉ gọi `player.takeDamage()` — không cần check `isInvincible()` trước. Player tự quản lý trạng thái miễn dịch của mình.

### 2.2 Encapsulation trong `AudioManager`

```java
// AudioManager.java — bên ngoài chỉ thấy play()
public static void play(int sfxId) { ... }  // public

// Toàn bộ cơ chế tạo âm thanh ẩn bên trong:
private static byte[] generateJump() { ... }    // private
private static byte[] generateAttack() { ... }  // private
private static final Map<Integer, byte[]> sfxCache = new HashMap<>(); // private
```

Bên ngoài chỉ cần: `AudioManager.play(AudioManager.SFX_JUMP)`. Không cần biết âm thanh được tạo ra bằng sóng sin, cách caching, hay thread nào phát âm.

### 2.3 Encapsulation trong `HelpMethods`

```java
// HelpMethods.java — ẩn thuật toán collision phức tạp
public static boolean canMoveHere(float x, float y, float width, float height, int[][] lvlData) {
    // Kiểm tra 4 góc hitbox với offset 0.1f để tránh float rounding
    float offset = 0.1f;
    return !isSolid(x+offset, y+offset, lvlData) &&
           !isSolid(x+width-offset, y+offset, lvlData) &&
           !isSolid(x+width-offset, y+height-offset, lvlData) &&
           !isSolid(x+offset, y+height-offset, lvlData);
}
```

Player và Enemy không biết "4 góc" hay "offset 0.1f" — chúng chỉ hỏi: "Tôi có thể di chuyển đến đây không?"

---

## 3. Inheritance — Kế thừa

> **Định nghĩa:** Class con kế thừa thuộc tính và phương thức từ class cha, có thể override để tùy chỉnh hành vi.

### 3.1 Nhánh Entity

```mermaid
classDiagram
    class Entity {
        <<abstract>>
        #float x, y
        #Rectangle2D.Float hitbox
        #int maxHealth, currentHealth
        #boolean alive
        +hurt(int damage) void
        +isAlive() boolean
        +getHitbox() Rectangle2D.Float
        #initHitbox(float w, float h) void
        #updateHitbox() void
    }

    class Player {
        Thêm: animations, velocityY
        Thêm: coyoteTimer, jumpBuffer
        Thêm: invincible, attacking
        Override: hurt() — thêm invincibility
        Thêm mới: takeDamage(), checkAttackHit()
        Thêm mới: respawn(), setJump()
    }

    class Enemy {
        <<abstract>>
        Thêm: state, aniTick, walkDir
        Thêm: inAir, velocityY, spawnX
        Thêm: shouldRemove
        Tái sử dụng: hurt() từ Entity
        Thêm: applyGravity(), isWalkableTileAhead()
    }

    class Pig {
        Override: update() — patrol AI
        Override: draw() — sprite direction
        Override: hurt() — thêm HIT animation
        Override: onAnimationEnd() — transition states
    }

    class Cannon {
        Override: update() — tính shootTimer
        Override: draw() — visual flash + shake
        Override: hurt() — immune to damage
    }

    Entity <|-- Player
    Entity <|-- Enemy
    Enemy <|-- Pig
    Enemy <|-- Cannon
```

**Điều gì được kế thừa và điều gì được override?**

| Class | Kế thừa từ cha | Override / Thêm mới |
|-------|---------------|---------------------|
| `Player` | `x, y, hitbox, alive, currentHealth` từ Entity | `takeDamage()` (thêm invincibility), logic nhảy/tấn công hoàn toàn mới |
| `Enemy` | `x, y, hitbox, alive, maxHealth` từ Entity | `hurt()` tái sử dụng, thêm `applyGravity()`, `isWalkableTileAhead()` |
| `Pig` | `applyGravity()`, `isWalkableTileAhead()`, `isWallAhead()` từ Enemy | `update()` với patrol AI, `hurt()` thêm HIT state |
| `Cannon` | Cấu trúc class từ Enemy | `hurt()` hoàn toàn override — Cannon bất tử, chỉ flash khi bị đánh |

### 3.2 Nhánh State

```mermaid
classDiagram
    class State {
        <<abstract>>
        #Game game
    }

    class Playing {
        Thêm: Player, LevelManager, enemies, projectiles
        Thêm: camera (xLvlOffset)
        Thêm: death/levelComplete logic
    }

    class Menu {
        Thêm: animated stars (Star inner class)
        Thêm: button hover effects
    }

    class Paused {
        Thêm: overlay dim + resume/quit buttons
    }

    class GameOver {
        Thêm: boolean victory (thắng/thua)
        Thêm: retry/quit buttons
    }

    State <|-- Playing
    State <|-- Menu
    State <|-- Paused
    State <|-- GameOver
```

**Tại sao tất cả đều kế thừa `State`?**

`Game.java` cần xử lý đồng nhất tất cả các màn hình:
```java
// Game.java — không cần biết đang ở màn nào
public void update() {
    switch (Gamestate.state) {
        case MENU:      menu.update();     break;
        case PLAYING:   playing.update();  break;
        case PAUSED:    paused.update();   break;
        case GAME_OVER: gameOver.update(); break;
    }
}
```

Nhờ kế thừa, tất cả đều có `update()` và `draw()` — `Game` không cần biết chi tiết của từng màn hình.

### 3.3 Tái sử dụng code qua kế thừa — Ví dụ cụ thể

`Pig.update()` gọi `applyGravity()` — method được định nghĩa trong `Enemy`, tái sử dụng logic rơi tự do mà không cần copy code:

```java
// Enemy.java — một lần viết, mọi subclass dùng
protected void applyGravity(int[][] lvlData) {
    if (!isEntityOnFloor(hitbox, lvlData)) inAir = true;
    if (inAir) {
        velocityY += Constants.GRAVITY;
        if (canMoveHere(hitbox.x, hitbox.y + velocityY, ...)) {
            hitbox.y += velocityY;
        } else {
            hitbox.y = getEntityYPosAboveFloor(hitbox, velocityY);
            inAir = false;
            velocityY = 0;
        }
    }
}

// Pig.java — chỉ cần gọi, không cần copy code
@Override
public void update(int[][] lvlData, Player player) {
    applyGravity(lvlData); // kế thừa từ Enemy
    patrol(lvlData);        // riêng của Pig
    // ...
}
```

---

## 4. Polymorphism — Đa hình

> **Định nghĩa:** Cùng một lời gọi phương thức có thể thực thi code khác nhau tùy thuộc vào kiểu thực sự của object.

### 4.1 Polymorphism qua Enemy List

Đây là ví dụ rõ nhất của Polymorphism trong dự án. `Playing.java` giữ một danh sách `List<Enemy>` chứa cả Pig lẫn Cannon — nhưng xử lý chúng hoàn toàn giống nhau:

```java
// Playing.java — xử lý đồng nhất mọi loại Enemy
CopyOnWriteArrayList<Enemy> enemies; // chứa cả Pig và Cannon

for (Enemy e : enemies) {
    e.update(collisionLayer, player); // Pig.update() hoặc Cannon.update()
}

for (Enemy e : enemies) {
    e.draw(g, xLvlOffset); // Pig.draw() hoặc Cannon.draw()
}
```

**Điều gì xảy ra ở runtime — cùng 1 lời gọi, 2 hành vi hoàn toàn khác nhau:**

```mermaid
flowchart LR
    subgraph PLAYING["Playing.java"]
        L["List~Enemy~ enemies\n(chứa cả Pig lẫn Cannon)"]
        CALL["for Enemy e : enemies\ne.update() và e.draw()"]
        L --> CALL
    end

    CALL -->|"e là Pig"| PIG
    CALL -->|"e là Cannon"| CANNON

    subgraph PIG["Pig.update() — được gọi tự động"]
        P1["applyGravity()"]
        P2["patrol(): tuần tra\nquay đầu ở vách và vực"]
        P3["Nếu Player gần → tấn công cận chiến"]
        P1 --> P2 --> P3
    end

    subgraph CANNON["Cannon.update() — được gọi tự động"]
        C1["Quay về hướng Player"]
        C2["shootTimer tăng đến 420 ticks"]
        C3["Bắn Projectile vào danh sách đạn"]
        C1 --> C2 --> C3
    end

    style PLAYING fill:#0d1f3a,color:#90c8ff,stroke:#3366aa
    style PIG     fill:#0d2a0d,color:#aaffaa,stroke:#336633
    style CANNON  fill:#2a1a0d,color:#ffccaa,stroke:#884400
```

**So sánh — nếu không dùng Polymorphism:**
```java
// Nếu không có Polymorphism — code sẽ phải check type liên tục
for (Object o : gameObjects) {
    if (o instanceof Pig) {
        ((Pig) o).updatePig(lvlData, player);
        ((Pig) o).drawPig(g, xLvlOffset);
    } else if (o instanceof Cannon) {
        ((Cannon) o).updateCannon(lvlData, player);
        ((Cannon) o).drawCannon(g, xLvlOffset);
    }
    // Thêm KingPig? Phải sửa Playing.java
    // Thêm FlyingEnemy? Phải sửa Playing.java
    // ...
}
```

Với Polymorphism, thêm loại Enemy mới chỉ cần tạo class mới extend `Enemy` — không đụng vào `Playing.java`.

### 4.2 Polymorphism qua State Dispatch

```java
// Game.java — dispatch đến đúng implementation dù không biết kiểu cụ thể
public void render(Graphics g) {
    switch (Gamestate.state) {
        case PLAYING:
            playing.draw(g);   // Playing.draw() — vẽ map + enemies + player
            break;
        case PAUSED:
            playing.draw(g);   // reuse Playing.draw() làm background
            paused.draw(g);    // Paused.draw() — overlay bán trong suốt lên trên
            break;
    }
}
```

### 4.3 Polymorphism qua Override `hurt()`

`hurt()` được định nghĩa trong `Entity` nhưng có behavior khác nhau ở Pig và Cannon:

| Class | `hurt(1)` làm gì? |
|-------|-------------------|
| `Entity` | Trừ máu, set `alive = false` nếu hết máu |
| `Pig` | Gọi `super.hurt()` + chuyển sang state HIT animation |
| `Cannon` | **Không gọi `super.hurt()`** — bất tử, chỉ flash trắng + rung lắc |

```java
// Cannon.java — override hoàn toàn, bỏ qua super.hurt()
@Override
public void hurt(int damage) {
    hitFlashTick = HIT_FLASH_DURATION; // visual feedback
    shakeTick = SHAKE_DURATION;
    // Không gọi super.hurt() → Cannon không bao giờ chết
}
```

Player tấn công Cannon vẫn gọi `cannon.hurt(1)` giống như gọi `pig.hurt(1)` — nhưng kết quả hoàn toàn khác nhờ Polymorphism.

### 4.4 Runtime Polymorphism — Minh họa JVM dispatch

JVM tự quyết định gọi method nào dựa trên **kiểu thực tế** của object lúc runtime — không phải kiểu được khai báo (`Enemy`). Cùng 1 lời gọi `e.hurt(1)`, nhưng kết quả hoàn toàn khác:

```mermaid
flowchart TD
    A["player.checkAttackHit(enemies)"]
    B["for Enemy e : enemies\ne.hurt(1)"]
    A --> B
    B --> C{"JVM kiểm tra\nkiểu thực sự của e"}

    C -->|"e là Pig"| PIG
    C -->|"e là Cannon"| CANNON

    subgraph PIG["Pig.hurt(1) — có thể chết"]
        P1["super.hurt(1)\ncurrentHealth--"]
        P2{"currentHealth <= 0?"}
        P3["alive = false\nstate = PIG_DEAD\nchờ remove khỏi list"]
        P4["state = PIG_HIT\nphát animation bị đánh"]
        P1 --> P2
        P2 -->|"Có"| P3
        P2 -->|"Không"| P4
    end

    subgraph CANNON["Cannon.hurt(1) — bất tử"]
        C1["KHÔNG gọi super.hurt()\nHP không bao giờ giảm"]
        C2["hitFlashTick = 20\nshakeTick = 16"]
        C3["Flash trắng và rung lắc\nCannon vẫn tiếp tục bắn"]
        C1 --> C2 --> C3
    end

    style PIG    fill:#0d2a0d,color:#aaffaa,stroke:#336633
    style CANNON fill:#2a1a0d,color:#ffccaa,stroke:#884400
    style C      fill:#3a2800,color:#ffd700,stroke:#cc8800
```
