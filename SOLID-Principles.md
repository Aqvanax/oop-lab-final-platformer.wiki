# SOLID Principles — Phân tích 5 nguyên tắc trong dự án

**SOLID** là 5 nguyên tắc thiết kế hướng đối tượng được đặt ra bởi Robert C. Martin. Trang này phân tích từng nguyên tắc trong context của dự án này — bao gồm cả những chỗ áp dụng tốt lẫn những chỗ còn hạn chế.

---

## 1. SRP — Single Responsibility Principle

> **Nguyên tắc:** Mỗi class chỉ nên có **một lý do để thay đổi** — tức là chỉ chịu trách nhiệm cho một việc duy nhất.

### Áp dụng tốt trong dự án

```mermaid
graph TD
    A["Entity\nResponsibility:\nQuản lý state vật lý\n(position, hitbox, health)"]
    B["HelpMethods\nResponsibility:\nThuật toán collision detection\n(AABB, tile checking)"]
    C["AudioManager\nResponsibility:\nSinh và phát âm thanh\n(generate + cache + play)"]
    D["LevelManager\nResponsibility:\nQuản lý vòng đời level\n(load, next, reset)"]
    E["GameOverlay\nResponsibility:\nVẽ HUD\n(lives bar, health display)"]
    F["LoadSave\nResponsibility:\nĐọc tài nguyên từ file\n(sprite sheets, maps)"]
    G["Constants\nResponsibility:\nLưu trữ hằng số cấu hình\n(TILE_SIZE, GRAVITY, SCALE)"]
```

**Ví dụ cụ thể — Entity vs HelpMethods:**

Nếu không tách:
```java
// Entity.java — NẾU vi phạm SRP (làm quá nhiều thứ)
public class Entity {
    protected float x, y;
    protected Rectangle2D.Float hitbox;

    // Entity tự làm collision detection — VI PHẠM SRP
    public boolean canMoveTo(float newX, float newY, int[][] map) {
        int tileX = (int)(newX / TILE_SIZE);
        int tileY = (int)(newY / TILE_SIZE);
        return map[tileY][tileX] == 0;
    }

    // Entity tự load ảnh — VI PHẠM SRP
    public BufferedImage loadImage(String path) {
        return ImageIO.read(new File(path));
    }
}
```

**Nếu Entity làm collision detection:** Khi logic collision cần thay đổi (ví dụ: thêm one-way platforms), phải sửa `Entity.java` — nhưng `Entity` không phải chỗ đặt logic đó. Ai dùng `Entity` cũng bị ảnh hưởng dù chỉ đổi collision.

**Cách dự án làm đúng:**
```java
// Entity.java — chỉ quản lý state
public abstract class Entity {
    protected float x, y;
    protected Rectangle2D.Float hitbox;
    protected int currentHealth, maxHealth;
    protected boolean alive;
    // KHÔNG có collision logic, KHÔNG load ảnh
}

// HelpMethods.java — chỉ làm collision
public class HelpMethods {
    public static boolean canMoveHere(float x, float y, float w, float h, int[][] lvlData) { ... }
    public static boolean isEntityOnFloor(Rectangle2D.Float hitbox, int[][] lvlData) { ... }
    public static float getEntityYPosAboveFloor(Rectangle2D.Float hitbox, float speed) { ... }
}

// LoadSave.java — chỉ load tài nguyên
public class LoadSave {
    public static BufferedImage GetSpriteAtlas(String fileName) { ... }
}
```

**Lý do mỗi lần thay đổi chỉ chạm 1 class:**
- Đổi collision logic → chỉ sửa `HelpMethods`
- Đổi cách load ảnh → chỉ sửa `LoadSave`
- Đổi health system → chỉ sửa `Entity`
- Đổi âm thanh → chỉ sửa `AudioManager`

### Phân tích `Playing.java` — Ranh giới mờ nhạt

`Playing.java` chịu trách nhiệm: quản lý enemies, cập nhật camera, xử lý input game, quản lý projectiles, kiểm tra level complete, vẽ background. Đây là class lớn nhất (~350 dòng) và là nơi duy nhất trong dự án có thể nói là hơi vi phạm SRP nhẹ. Đây là **trade-off** chấp nhận được trong dự án quy mô nhỏ — tách thêm sẽ tạo nhiều class nhỏ khó navigate.

---

## 2. OCP — Open/Closed Principle

> **Nguyên tắc:** Class nên **mở cho extension** (thêm tính năng mới bằng cách thêm code) nhưng **đóng cho modification** (không sửa code đã có).

### Áp dụng tốt: Enemy hierarchy

Dự án có Pig và Cannon. Nếu cần thêm `FlyingPig` (kẻ thù bay), cần làm gì?

```mermaid
graph TD
    A["Trước khi thêm FlyingPig"]
    B["Enemy (abstract)"]
    C["Pig"]
    D["Cannon"]

    A --> B
    B --> C
    B --> D

    E["Sau khi thêm FlyingPig"]
    F["Enemy (abstract)"]
    G["Pig"]
    H["Cannon"]
    I["FlyingPig\n(class mới — không sửa gì cũ)"]

    E --> F
    F --> G
    F --> H
    F --> I
```

**Những file phải sửa khi thêm `FlyingPig`:**
- ✅ Tạo `FlyingPig.java` (extend Enemy) — **thêm mới**
- ✅ Thêm `enemies.add(new FlyingPig(...))` trong `Playing.loadEnemiesForCurrentLevel()` — **extend một dòng**
- ❌ KHÔNG sửa `Enemy.java`
- ❌ KHÔNG sửa `Playing.update()` — vòng lặp `for (Enemy e : enemies)` tự xử lý
- ❌ KHÔNG sửa `HelpMethods.java`

**Bằng chứng trong code:**
```java
// Playing.java — vòng lặp này KHÔNG cần sửa khi thêm enemy mới
for (Enemy e : enemies) {
    e.update(collisionLayer, player); // polymorphism xử lý
}
enemies.removeIf(Enemy::shouldRemove);

for (Enemy e : enemies) {
    e.draw(g, xLvlOffset); // polymorphism xử lý
}

// checkAttackHit — cũng không cần sửa
for (Enemy e : enemies) {
    if (e.isAlive() && attackRect.intersects(e.getHitbox())) {
        e.hurt(1); // FlyingPig sẽ nhận hurt() tự động
    }
}
```

### Áp dụng tốt: State hierarchy

Thêm màn hình `Settings` mới:
- Tạo `Settings.java` extend `State`
- Thêm `SETTINGS` vào `Gamestate` enum
- Thêm `case SETTINGS: settings.update()` trong `Game.java`
- Các State khác không cần thay đổi

---

## 3. LSP — Liskov Substitution Principle

> **Nguyên tắc:** Object của class con phải có thể **thay thế** object của class cha ở mọi nơi mà không làm vỡ logic chương trình.

### Kiểm tra LSP trong `Enemy` hierarchy

`Playing.java` dùng `List<Enemy>` — tức là nó giả định mọi Enemy đều thoả mãn contract của `Enemy`:

| Contract của `Enemy` | `Pig` có thoả mãn? | `Cannon` có thoả mãn? |
|---------------------|-------------------|-----------------------|
| `update(lvlData, player)` hoạt động không crash | ✅ | ✅ |
| `draw(g, xLvlOffset)` vẽ entity | ✅ | ✅ |
| `isAlive()` trả về `true` khi còn sống | ✅ | ✅ (luôn true) |
| `shouldRemove()` trả về `true` khi cần xóa | ✅ | ✅ (luôn false — Cannon không bị xóa) |
| `getHitbox()` trả về Rectangle2D.Float hợp lệ | ✅ | ✅ |

**Trường hợp tinh tế — `hurt()` của Cannon:**

```java
// Cannon.java
@Override
public void hurt(int damage) {
    hitFlashTick = HIT_FLASH_DURATION; // visual feedback
    shakeTick = SHAKE_DURATION;
    // Không gọi super.hurt() → currentHealth không giảm
}
```

LSP nói: "Thay Cannon vào chỗ Enemy không được làm vỡ chương trình." Chương trình có vi phạm không? KHÔNG — vì:
- `Playing.java` không giả định rằng `hurt()` phải giảm máu
- `Playing.java` chỉ kiểm tra `e.isAlive()` và `e.shouldRemove()` — cả hai vẫn hoạt động đúng với Cannon
- Cannon không chết là **thiết kế có chủ đích**, không phải bug

**Ví dụ vi phạm LSP (không có trong code):**
```java
// Nếu Cannon override isAlive() luôn trả về false → VI PHẠM LSP
@Override
public boolean isAlive() { return false; } // KHÔNG đúng — Cannon vẫn đang hoạt động

// Playing.java sẽ skip Cannon trong attack check:
if (e.isAlive() && attackRect.intersects(e.getHitbox())) {
    e.hurt(1); // Cannon không bao giờ bị check → hành vi bị phá vỡ
}
```

### Kiểm tra LSP trong `State` hierarchy

`Game.java` dùng `state.update()` và `state.draw(g)` cho mọi State:

| Contract của `State` | `Playing` | `Menu` | `Paused` | `GameOver` |
|---------------------|-----------|--------|----------|------------|
| `update()` cập nhật logic | ✅ | ✅ | ✅ | ✅ |
| `draw(g)` vẽ màn hình | ✅ | ✅ | ✅ | ✅ |
| `keyPressed(e)` xử lý input | ✅ | ✅ | ✅ | ✅ |
| Không crash khi gọi | ✅ | ✅ | ✅ | ✅ |

Mọi State đều có thể thay thế cho nhau ở vị trí `Game` dispatch → LSP được thoả mãn.

---

## 4. ISP — Interface Segregation Principle

> **Nguyên tắc:** Client không nên bị bắt buộc phụ thuộc vào các interface mà nó không dùng. Tách interface lớn thành nhiều interface nhỏ, chuyên biệt.

### Phân tích thực tế — Điểm chưa hoàn hảo

`abstract class State` định nghĩa 8 abstract methods — mọi subclass bắt buộc implement tất cả:

```java
// State.java
public abstract void update();
public abstract void draw(Graphics g);
public abstract void keyPressed(KeyEvent e);
public abstract void keyReleased(KeyEvent e);
public abstract void mouseClicked(MouseEvent e);
public abstract void mousePressed(MouseEvent e);
public abstract void mouseReleased(MouseEvent e);
public abstract void mouseMoved(MouseEvent e);
```

**Vấn đề:**

```mermaid
graph LR
    Menu["Menu.java\ncần: update, draw, keyPressed\nKHÔNG cần: mouseMoved, mouseReleased"]
    Paused["Paused.java\ncần: update, draw, mouseClicked\nKHÔNG cần: mouseMoved, keyReleased"]
    State["State (abstract)\nBắt buộc implement\nTẤT CẢ 8 methods"]

    State -->|"bắt buộc"| Menu
    State -->|"bắt buộc"| Paused
```

```java
// Menu.java — phải implement method không dùng
@Override
public void mouseMoved(MouseEvent e) { } // empty — vi phạm ISP

@Override
public void mouseReleased(MouseEvent e) { } // empty — vi phạm ISP
```

### Giải thích Trade-off

**Tại sao chấp nhận vi phạm ISP nhẹ này?**

1. **Quy mô dự án nhỏ:** Chỉ có 4 State, số lượng method nhỏ. Chi phí viết empty method thấp hơn chi phí tách thành nhiều interface.

2. **Java không có default implementation trong abstract class:** Nếu dùng interface thật sự, mỗi class phải implement tất cả. Abstract class có thể cung cấp default empty implementation.

3. **`KeyboardInputs` và `MouseInputs` forward tất cả events cho State** — nếu tách interface, `KeyboardInputs` phải check `instanceof` trước khi gọi → phức tạp hơn.

### Cách cải thiện (Refactor proposal)

```mermaid
classDiagram
    class Updatable {
        <<interface>>
        +update() void
    }
    class Drawable {
        <<interface>>
        +draw(Graphics g) void
    }
    class KeyHandler {
        <<interface>>
        +keyPressed(KeyEvent e) void
        +keyReleased(KeyEvent e) void
    }
    class MouseHandler {
        <<interface>>
        +mouseClicked(MouseEvent e) void
        +mousePressed(MouseEvent e) void
        +mouseReleased(MouseEvent e) void
        +mouseMoved(MouseEvent e) void
    }

    class Menu {
        implement Updatable
        implement Drawable
        implement KeyHandler
        "Không implement MouseHandler"
    }

    class Playing {
        implement Updatable
        implement Drawable
        implement KeyHandler
        implement MouseHandler
    }

    Updatable <|.. Menu
    Drawable <|.. Menu
    KeyHandler <|.. Menu
    Updatable <|.. Playing
    Drawable <|.. Playing
    KeyHandler <|.. Playing
    MouseHandler <|.. Playing
```

```java
// Cách cải thiện — ISP đầy đủ
interface Updatable { void update(); }
interface Drawable  { void draw(Graphics g); }
interface KeyHandler {
    void keyPressed(KeyEvent e);
    void keyReleased(KeyEvent e);
}
interface MouseHandler {
    void mouseClicked(MouseEvent e);
    void mouseMoved(MouseEvent e);
    // ...
}

class Menu implements Updatable, Drawable, KeyHandler {
    // Không cần implement MouseHandler
}

class Playing implements Updatable, Drawable, KeyHandler, MouseHandler {
    // Implement tất cả — Playing cần chuột cho attack
}
```

**Kết luận về ISP:** Dự án có vi phạm ISP nhẹ do dùng abstract class State với nhiều abstract method. Đây là trade-off thực tế khi làm project nhỏ trong thời gian giới hạn — chi phí tách interface cao hơn lợi ích đạt được. Nhận thức được điều này và biết cách cải thiện là điều quan trọng.

---

## 5. DIP — Dependency Inversion Principle

> **Nguyên tắc:** Module cấp cao không nên phụ thuộc vào module cấp thấp — cả hai nên phụ thuộc vào **abstraction**. Abstraction không nên phụ thuộc vào details.

### Áp dụng tốt: `Playing` phụ thuộc vào `Enemy` (abstract)

```mermaid
flowchart TD
    Playing["Playing.java\n(High-level module)"]
    Enemy["Enemy.java\n(Abstraction — abstract class)"]
    Pig["Pig.java\n(Low-level / Detail)"]
    Cannon["Cannon.java\n(Low-level / Detail)"]

    Playing -->|phụ thuộc vào| Enemy
    Pig -->|extends| Enemy
    Cannon -->|extends| Enemy
    Playing -.->|không biết đến| Pig
    Playing -.->|không biết đến| Cannon

    style Playing fill:#0d1f3a,color:#90c8ff,stroke:#3366aa
    style Enemy   fill:#3a2800,color:#ffd700,stroke:#cc8800
    style Pig     fill:#1a3a1a,color:#aaffaa,stroke:#336633
    style Cannon  fill:#1a3a1a,color:#aaffaa,stroke:#336633
```

```java
// Playing.java — phụ thuộc vào abstraction Enemy, không phải Pig/Cannon
private CopyOnWriteArrayList<Enemy> enemies; // List<Enemy>, không phải List<Pig>

// Playing.java không có:
// import entities.Pig;     ← Không import
// import entities.Cannon;  ← Không import... nhưng xem phần bên dưới
```

**Khi `Playing` gọi `e.update()`, nó không biết đang gọi `Pig.update()` hay `Cannon.update()`** — đây là DIP + Polymorphism kết hợp.

### Áp dụng tốt: `Game` phụ thuộc vào `State` (abstract)

```mermaid
flowchart TD
    Game["Game.java\n(High-level)"]
    State["State.java\n(Abstraction — abstract class)"]
    Menu["Menu.java"]
    Playing["Playing.java"]
    Paused["Paused.java"]
    GameOver["GameOver.java"]

    Game -->|depends on| State
    Menu -->|extends| State
    Playing -->|extends| State
    Paused -->|extends| State
    GameOver -->|extends| State

    style Game  fill:#0d1f3a,color:#90c8ff,stroke:#3366aa
    style State fill:#3a2800,color:#ffd700,stroke:#cc8800
```

`Game` dispatch qua `Gamestate.state` enum — nó biết đang ở "playing" nhưng không gọi trực tiếp `playing.update()` trong mọi trường hợp. Thay vào đó, tất cả states đều được dispatch qua cùng một cơ chế switch.

### Phân tích thực tế — DIP bị phá vỡ ở một điểm

```java
// Playing.java — import cụ thể Pig và Cannon
import entities.Cannon;  // <- concrete class
import entities.Pig;     // <- concrete class

// Trong loadEnemiesForCurrentLevel():
enemies.add(new Pig(ctrX(6), standY(10, PIG_HITBOX_H)));    // concrete Pig
enemies.add(new Cannon(21 * TILE_SIZE, ..., projectiles));   // concrete Cannon
```

`Playing` vi phạm DIP tại điểm **khởi tạo** (creation) — nó biết đến `Pig` và `Cannon` cụ thể khi tạo enemies.

**Tại sao chấp nhận vi phạm này?**

Đây là **Factory Problem** nổi tiếng trong DIP. Ai đó phải biết concrete class để tạo object. Giải pháp chuẩn là dùng **Factory Pattern** hoặc **Dependency Injection**, nhưng:

1. Độ phức tạp tăng đáng kể cho project nhỏ
2. Level design (vị trí enemies) gắn liền với logic của từng level — không dễ abstract hóa

**Cách cải thiện (nếu muốn DIP hoàn toàn):**
```java
// EnemyFactory.java — Factory tạo enemies theo level
public class EnemyFactory {
    public static List<Enemy> createEnemiesForLevel(int level, List<Projectile> projectiles) {
        List<Enemy> result = new ArrayList<>();
        if (level == 0) {
            result.add(new Pig(...));
            result.add(new Cannon(..., projectiles));
        }
        return result;
    }
}

// Playing.java — không còn biết đến Pig/Cannon cụ thể
enemies = new CopyOnWriteArrayList<>(EnemyFactory.createEnemiesForLevel(level, projectiles));
```

Với cách này, `Playing` chỉ biết `Enemy` — `EnemyFactory` là nơi duy nhất biết `Pig` và `Cannon`.

---

## Tổng kết SOLID

| Nguyên tắc | Đánh giá | Điểm mạnh | Điểm yếu |
|-----------|---------|-----------|---------|
| **SRP** | ✅ Tốt | Entity, HelpMethods, AudioManager, LoadSave tách biệt rõ ràng | Playing.java hơi có nhiều responsibility |
| **OCP** | ✅ Tốt | Thêm Enemy mới không sửa Playing; thêm State mới không sửa Game | loadEnemiesForCurrentLevel() phải sửa khi thêm level |
| **LSP** | ✅ Tốt | Pig và Cannon đều thay thế được Enemy trong List; mọi State thay thế được nhau | Cannon.hurt() không giảm HP — tinh tế nhưng không phá vỡ contract |
| **ISP** | ⚠️ Chấp nhận được | — | State abstract bắt mọi subclass implement 8 methods, Menu/Paused có empty implementations |
| **DIP** | ✅ Phần lớn tốt | Playing phụ thuộc Enemy (abstract); Game phụ thuộc State (abstract) | Playing trực tiếp `new Pig()`, `new Cannon()` — vi phạm ở creation point |

**Nhận xét chung:** Với một dự án game lab trong môi trường học thuật, mức độ áp dụng SOLID này là tốt. Các vi phạm đều là trade-off có ý thức và có thể giải thích được, không phải do thiếu hiểu biết về nguyên tắc.
