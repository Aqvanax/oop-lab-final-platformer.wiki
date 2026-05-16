# Architecture — Kiến trúc tổng thể

## 1. Class Hierarchy — Sơ đồ kế thừa

Đây là toàn bộ cây kế thừa của dự án. Hai nhánh quan trọng nhất là **Entity** (mọi vật thể trong game) và **State** (mọi trạng thái game).

```mermaid
classDiagram
    class Entity {
        <<abstract>>
        #float x, y
        #int maxHealth, currentHealth
        #boolean alive
        #Rectangle2D.Float hitbox
        +hurt(damage) void
        +isAlive() boolean
        +getHitbox() Rectangle2D.Float
        #initHitbox(w, h) void
        #updateHitbox() void
    }

    class Player {
        -BufferedImage[][] animations
        -boolean left, right, attacking
        -boolean inAir, invincible
        -int coyoteTimer, jumpBufferTimer
        -int invincibleTick, hitFlashTick
        -float velocityY
        +update(lvlData) void
        +render(g, xLvlOffset) void
        +takeDamage() void
        +checkAttackHit(enemies) void
        +respawn(x, y) void
        +setJump(pressed) void
    }

    class Enemy {
        <<abstract>>
        #int aniTick, aniIndex, aniSpeed
        #int state
        #boolean inAir
        #float velocityY, spawnX
        #int walkDir
        #boolean shouldRemove
        #applyGravity(lvlData) void
        #isWalkableTileAhead(lvlData) boolean
        #isWallAhead(lvlData) boolean
        +update(lvlData, player)* void
        +draw(g, xLvlOffset)* void
    }

    class Pig {
        -BufferedImage[][] animations
        -int attackCooldown
        -boolean moving
        -patrol(lvlData) void
        -updateState(player) void
        -tryHitPlayer(player) void
        +update(lvlData, player) void
        +draw(g, xLvlOffset) void
        +hurt(damage) void
    }

    class Cannon {
        -BufferedImage[][] animations
        -int shootTimer, shootDir
        -List~Projectile~ projectiles
        -int hitFlashTick, shakeTick
        -shoot() void
        +update(lvlData, player) void
        +draw(g, xLvlOffset) void
        +hurt(damage) void
    }

    Entity <|-- Player
    Entity <|-- Enemy
    Enemy <|-- Pig
    Enemy <|-- Cannon
```

```mermaid
classDiagram
    class State {
        <<abstract>>
        #Game game
        +update()* void
        +draw(g)* void
        +keyPressed(e)* void
        +keyReleased(e)* void
        +mouseClicked(e)* void
        +mousePressed(e)* void
        +mouseReleased(e)* void
        +mouseMoved(e)* void
    }

    class Menu {
        -List~Star~ stars
        +update() void
        +draw(g) void
    }

    class Playing {
        -Player player
        -LevelManager levelManager
        -List~Enemy~ enemies
        -List~Projectile~ projectiles
        -Door door
        -int xLvlOffset
        +update() void
        +draw(g) void
        +setPlayerDead() void
        +resetAll() void
    }

    class Paused {
        +update() void
        +draw(g) void
    }

    class GameOver {
        -boolean victory
        +update() void
        +draw(g) void
        +setVictory(v) void
    }

    State <|-- Menu
    State <|-- Playing
    State <|-- Paused
    State <|-- GameOver
```

---

## 2. Package Dependency — Ai phụ thuộc vào ai?

```mermaid
graph LR
    MainClass -->|new| Game
    Game -->|owns| GamePanel
    Game -->|owns| Menu
    Game -->|owns| Playing
    Game -->|owns| Paused
    Game -->|owns| GameOver
    Playing -->|owns| Player
    Playing -->|owns| LevelManager
    Playing -->|"owns List"| Enemy
    Playing -->|"owns List"| Projectile
    Playing -->|owns| Door
    Pig -.->|extends| Enemy
    Cannon -.->|extends| Enemy
    Cannon -->|"adds to"| Projectile
    Player -->|uses| HelpMethods
    Enemy -->|uses| HelpMethods
    LevelManager -->|uses| TmxLoader
    LevelManager -->|uses| LoadSave
    Player -->|calls| AudioManager
    Pig -->|calls| AudioManager
    Cannon -->|calls| AudioManager
```

> **Quy tắc quan trọng:** Package `utilz` là lớp hạ tầng — nó không import gì từ các package khác. Mọi class đều có thể dùng `utilz`, nhưng `utilz` không biết gì về `Player`, `Enemy`, hay `Playing`.

---

## 3. Game Loop — Vòng lặp trò chơi

Game loop là trái tim của mọi game real-time. Dự án này dùng **fixed-timestep loop** — tách biệt logic update (120 lần/giây) với rendering (tối đa 60 FPS).

```mermaid
flowchart TD
    START([Game khởi động\nMain → new Game]) --> INIT

    INIT["startGameLoop\nnew Thread(this).start()"]
    INIT --> TICK

    TICK["Đo thời gian trôi qua\nelapsed = currentTime - previousTime"]
    TICK --> ACCUM

    ACCUM["Tích lũy delta\ndeltaU += elapsed / timePerUpdate\ndeltaF += elapsed / timePerFrame"]
    ACCUM --> CHK_U

    CHK_U{"deltaU >= 1?\n(đến lượt update chưa?)"}
    CHK_U -->|Có| UPDATE
    CHK_U -->|Không| CHK_F

    UPDATE["update()\nPhysics · AI · Collision Detection\n─────────────────\n120 lần / giây"]
    UPDATE --> DEC_U["deltaU--"]
    DEC_U --> CHK_U

    CHK_F{"deltaF >= 1?\n(đến lượt vẽ chưa?)"}
    CHK_F -->|Có| RENDER
    CHK_F -->|Không| SLEEP

    RENDER["repaint() → draw(g)\nVẽ background · tiles · enemies · player · HUD\n─────────────────\ntối đa 60 FPS"]
    RENDER --> DEC_F["deltaF--"]
    DEC_F --> CHK_F

    SLEEP["Thread.sleep(1ms)\nNhường CPU cho OS"]
    SLEEP --> TICK

    style UPDATE fill:#1a4a1a,color:#90ee90
    style RENDER fill:#1a2a4a,color:#87ceeb
    style CHK_U  fill:#3a2a0a,color:#ffd700
    style CHK_F  fill:#3a2a0a,color:#ffd700
    style SLEEP  fill:#2a1a2a,color:#dda0dd
```

### Tại sao phải tách UPS (120) và FPS (60)?

**Nếu không làm vậy** — dùng `Thread.sleep(16)` cho 60 FPS và gọi `update()` mỗi frame:

```
// Code đơn giản nhưng CÓ VẤN ĐỀ:
while (true) {
    update();       // physics chạy đúng 1 lần
    repaint();      // rồi vẽ
    Thread.sleep(16); // rồi ngủ 16ms
}
```

**Vấn đề xảy ra:**
- `Thread.sleep(16)` không chính xác — hệ điều hành có thể sleep 17ms, 18ms, 19ms
- Trên máy chậm (lag), game update ít hơn → nhân vật di chuyển chậm hơn
- Physics với `GRAVITY = 0.13f` được cộng mỗi update — nếu số lần update thay đổi, nhân vật nảy lên/rơi xuống không đồng đều → **Micro-bouncing** (nhân vật rung lắc trên mặt đất)

**Giải pháp trong dự án** (`Game.java:run()`):
```java
double timePerUpdate = 1_000_000_000.0 / UPS_SET; // 120 UPS
double deltaU = 0;

while (true) {
    long currentTime = System.nanoTime();
    deltaU += (currentTime - previousTime) / timePerUpdate;
    // ...
    if (deltaU >= 1) {
        update();  // chạy đúng 120 lần/giây dù FPS bao nhiêu
        deltaU--;
    }
}
```

---

## 4. Rendering Pipeline — Thứ tự vẽ

Thứ tự vẽ (draw order) rất quan trọng — object nào vẽ sau sẽ đè lên object vẽ trước.

```mermaid
graph TD
    A["1. Background\n(bầu trời gradient + lâu đài silhouette)\ndrawBackground()"] -->
    B["2. Tiles / Map\nlevelManager.draw(g, xLvlOffset)"] -->
    C["3. Door\ndoor.draw(g, xLvlOffset)"] -->
    D["4. Projectiles (đạn pháo)\nfor projectile : projectiles"] -->
    E["5. Enemies (Pig, Cannon)\nfor enemy : enemies"] -->
    F["6. Player (King)\nplayer.render(g, xLvlOffset)"] -->
    G["7. HUD / UI Overlay\noverlay.draw(g, player)\n(lives, health bar, level info)"]
```

**Tại sao Door phải vẽ sau Tiles nhưng trước Enemy?**
- Nếu Door vẽ trước Tiles → các ô gạch sẽ đè lên cửa → cửa bị ẩn
- Nếu Door vẽ sau Enemy → Enemy sẽ bị đè bởi cửa → kẻ thù biến mất sau cửa

---

## 5. Camera System — Hệ thống camera cuộn

Game có map rộng hơn màn hình. Camera theo dõi nhân vật bằng cách tính `xLvlOffset` — khoảng cách map cần dịch sang trái khi vẽ.

```mermaid
graph LR
    A["Player di chuyển\nra gần biên phải/trái\n(35% hoặc 65% màn hình)"]
    B["checkCloseToBorder()\ntính toán delta\nxLvlOffset mới"]
    C["Clamp: 0 ≤ xLvlOffset ≤ maxLvlOffsetX"]
    D["Mọi object vẽ với\n(x - xLvlOffset)"]
    A --> B --> C --> D
```

```java
// Playing.java — checkCloseToBorder()
float playerCenter = player.getHitbox().x + (player.getHitbox().width / 2f);
float diff = playerCenter - xLvlOffset;

if (diff > rightBorder)       // nhân vật gần mép phải
    xLvlOffset += diff - rightBorder;
else if (diff < leftBorder)   // nhân vật gần mép trái
    xLvlOffset += diff - leftBorder;
```

**Dùng `float` (không phải `int`) để tránh Sub-pixel shimmer:** Nếu `xLvlOffset` là `int`, mỗi pixel camera dịch chuyển là 1px nguyên — khi nhân vật đi tốc độ `1.3f px/update`, camera phải "nhảy" 1px rồi đứng yên, tạo hiệu ứng giật nhẹ. Dùng `float` thì camera trượt mượt mà.

---

## 6. Collision Detection — Phát hiện va chạm

Hệ thống va chạm dùng phương pháp **AABB (Axis-Aligned Bounding Box)** với **Binary Collision Layer**.

```mermaid
graph TD
    A["Level.tmx / Level data"] -->|"TmxLoader phân tích"| B["collisionLayer: int[][]"]
    B -->|"0 = không cản\n1 = cản đường"| C["HelpMethods.isSolid(x, y, layer)"]
    C --> D["canMoveHere(x, y, w, h, layer)\nKiểm tra 4 góc hitbox"]
    D -->|"true"| E["Entity di chuyển đến vị trí mới"]
    D -->|"false"| F["getEntityXPosNextToWall()\nhoặc getEntityYPosAboveFloor()\nĐẩy entity về sát tường/sàn"]
```

**Tại sao dùng offset `0.1f` trong `canMoveHere()`?**

```java
// HelpMethods.java
float offset = 0.1f;
float leftX   = x + offset;      // không phải x + 0
float rightX  = x + width - offset;
```

Nếu dùng `x + 0` (chính xác góc hitbox): do số float có sai số làm tròn (floating-point rounding), điểm góc có thể "rơi vào" tile bên cạnh mặc dù nhìn thị giác thì không va chạm. `offset = 0.1f` tạo ra vùng đệm nhỏ để bỏ qua sai số này.

**Tại sao `isEntityOnFloor()` check `bottomY + 1.0f` (không phải `+ 0`)?**

Khi entity đứng trên sàn, `hitbox.y + hitbox.height` bằng đúng `tileY * TILE_SIZE`. Nếu check chính xác điểm này, `isSolid()` sẽ trả về `false` (điểm nằm trên biên tile, không nằm trong tile). `+ 1.0f` đẩy điểm check xuống sâu 1px vào tile sàn → detect đúng "đang đứng trên sàn".
