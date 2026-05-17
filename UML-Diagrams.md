# UML Class Diagram

## Legend — Arrow Types

| Ký hiệu | Loại | Ý nghĩa |
|---|---|---|
| `◁──` solid + hollow triangle | **Inheritance** | Subclass kế thừa parent class |
| `◆──` filled diamond | **Composition** | Owner tạo và quản lý lifecycle của owned object |
| `◇──` hollow diamond | **Aggregation** | Owner giữ collection, không quản lý lifecycle riêng lẻ |
| `──>` solid arrow | **Association** | Một class giữ reference và gọi method của class kia |
| `··>` dashed arrow | **Dependency** | Sử dụng tạm thời (tham số, static call) |

---

## Class Diagram

```mermaid
classDiagram
direction TB

    namespace Entities {
        class Entity {
            <<abstract>>
            #float x
            #float y
            #int maxHealth
            #int currentHealth
            #boolean alive
            #Rectangle2D hitbox
            +hurt(int damage) void
            +isAlive() boolean
            +getHitbox() Rectangle2D
        }
        class Player {
            -int coyoteTimer
            -int jumpBufferTimer
            -boolean invincible
            -int hitFlashTick
            +update(int[][] lvlData) void
            +render(Graphics g, int xOff) void
            +takeDamage() void
            +respawn(float x, float y) void
            +setLeft(boolean v) void
            +setRight(boolean v) void
            +setJump(boolean v) void
            +setAttacking(boolean v) void
        }
        class Enemy {
            <<abstract>>
            #int state
            #int walkDir
            #float spawnX
            #boolean shouldRemove
            #applyGravity(int[][] data) void
            +update(int[][] data, Player p) void*
            +draw(Graphics g, int xOff) void*
            +shouldRemove() boolean
        }
        class Pig {
            -int attackCooldown
            +update(int[][] data, Player p) void
            +draw(Graphics g, int xOff) void
            +hurt(int damage) void
        }
        class Cannon {
            -int shootTimer
            -int shootDir
            +update(int[][] data, Player p) void
            +draw(Graphics g, int xOff) void
            +hurt(int damage) void
        }
    }

    namespace GameStates {
        class State {
            <<abstract>>
            #Game game
            +update() void*
            +draw(Graphics g) void*
            +keyPressed(KeyEvent e) void*
            +keyReleased(KeyEvent e) void*
            +mouseClicked(MouseEvent e) void*
            +mousePressed(MouseEvent e) void*
            +mouseReleased(MouseEvent e) void*
            +mouseMoved(MouseEvent e) void*
        }
        class Menu {
            +update() void
            +draw(Graphics g) void
        }
        class Playing {
            -Player player
            -LevelManager levelManager
            -List~Enemy~ enemies
            -List~Projectile~ projectiles
            -int xLvlOffset
            +update() void
            +draw(Graphics g) void
            +resetAll() void
            +windowFocusLost() void
        }
        class Paused {
            +update() void
            +draw(Graphics g) void
        }
        class GameOver {
            -boolean isVictory
            +update() void
            +draw(Graphics g) void
            +setVictory(boolean v) void
        }
    }

    namespace Core {
        class Game {
            -int FPS_SET
            -int UPS_SET
            +update() void
            +render(Graphics g) void
            +windowFocusLost() void
        }
        class GamePanel {
            -Game game
            +paintComponent(Graphics g) void
            +getGame() Game
        }
        class GameWindow {
        }
        class Gamestate {
            <<enumeration>>
            PLAYING
            MENU
            PAUSED
            GAME_OVER
            QUIT
        }
    }

    namespace GameObjects {
        class LevelManager {
            -Level[] levels
            -int currentLevelIndex
            +draw(Graphics g, int xOff) void
            +hasNextLevel() boolean
            +loadNextLevel() void
            +resetToFirstLevel() void
        }
        class Level {
            -int[][] collisionLayer
            -int spawnCol
            -int spawnRow
            +getCollisionLayer() int[][]
            +hasTmxData() boolean
        }
        class GameOverlay {
            +draw(Graphics g, Player p) void
        }
        class Door {
            -float x
            -float y
            -boolean opening
            +update() void
            +startOpening() void
            +draw(Graphics g, int xOff) void
        }
        class Projectile {
            -float speed
            -boolean active
            +update(int[][] data) void
            +isActive() boolean
            +draw(Graphics g, int xOff) void
        }
    }

    namespace Inputs {
        class KeyboardInputs {
            <<KeyListener>>
            -GamePanel gamePanel
            +keyPressed(KeyEvent e) void
            +keyReleased(KeyEvent e) void
        }
        class MouseInputs {
            <<MouseListener>>
            -GamePanel gamePanel
            +mouseClicked(MouseEvent e) void
            +mouseMoved(MouseEvent e) void
        }
    }

    namespace Utilz {
        class Constants {
            <<utility>>
            +TILE_SIZE$ int
            +GRAVITY$ float
            +GAME_WIDTH$ int
            +GAME_HEIGHT$ int
        }
        class HelpMethods {
            <<utility>>
            +canMoveHere(float x, float y, float w, float h, int[][] d)$ boolean
            +isEntityOnFloor(Rectangle2D hb, int[][] d)$ boolean
        }
        class LoadSave {
            <<utility>>
            +GetSpriteAtlas(String path)$ BufferedImage
        }
        class AudioManager {
            <<utility>>
            +SFX_JUMP$ int
            +SFX_ATTACK$ int
            +init()$ void
            +play(int sfxId)$ void
        }
        class TmxLoader {
            <<utility>>
            +load(String path)$ TmxData
        }
    }

    %% ── INHERITANCE (solid line + hollow triangle) ───────────────
    Entity <|-- Player
    Entity <|-- Enemy
    Enemy  <|-- Pig
    Enemy  <|-- Cannon
    State  <|-- Menu
    State  <|-- Playing
    State  <|-- Paused
    State  <|-- GameOver

    %% ── COMPOSITION (filled diamond) ────────────────────────────
    Game     *-- GamePanel
    Game     *-- GameWindow
    Game     *-- Menu
    Game     *-- Playing
    Game     *-- Paused
    Game     *-- GameOver
    Playing  *-- Player
    Playing  *-- LevelManager
    Playing  *-- GameOverlay
    Playing  *-- Door
    GamePanel *-- MouseInputs
    LevelManager *-- Level

    %% ── AGGREGATION (hollow diamond) ────────────────────────────
    Playing o-- Enemy      : enemies[ ]
    Playing o-- Projectile : projectiles[ ]

    %% ── ASSOCIATION (solid arrow) ────────────────────────────────
    Game      --> Gamestate    : reads·writes state
    GamePanel ..> KeyboardInputs : registers listener
    Cannon    --> Projectile   : spawns into list

    %% ── DEPENDENCY → Utilz cluster ───────────────────────────────
    Playing ..> AudioManager : «uses utilz»
    Player  ..> HelpMethods  : «uses utilz»
```

---

## Cluster Descriptions

### `Entities` — Game actors
Cây kế thừa của mọi đối tượng có vị trí, hitbox, máu trong game.
- **`Entity`** — abstract base: x, y, hitbox, health, `hurt()`, `isAlive()`
- **`Player`** — nhân vật người chơi; physics nội bộ private (coyoteTimer, jumpBuffer, invincible)
- **`Enemy`** — abstract base cho kẻ thù; cung cấp `applyGravity()`, `onAnimationEnd()` hook
- **`Pig`** — tuần tra, tấn công khi player đứng gần; máu = 2; đánh ở frame animation thứ 2
- **`Cannon`** — bất tử (`Integer.MAX_VALUE` HP); bắn định kỳ 420 ticks (3.5 s); `hurt()` chỉ làm flash + shake

### `GameStates` — Màn hình game
Cây kế thừa từ `State` (abstract class). Mỗi state tự quản lý logic update, draw, và input.
- **`State`** — 8 abstract methods; subclass phải implement toàn bộ
- **`Menu`** — màn hình chính; King animation + 2 nút Play/Quit
- **`Playing`** — logic game chính: enemies, camera, door, level progression
- **`Paused`** — overlay trong suốt đè lên Playing; `update()` empty
- **`GameOver`** — màn thắng/thua; thay đổi nội dung theo `isVictory`

### `Core` — Khung hạ tầng
- **`Game`** — điều phối game loop (120 UPS / 60 FPS), khởi tạo tất cả states
- **`GamePanel`** — JPanel: nơi vẽ frame; đăng ký input listeners
- **`GameWindow`** — JFrame: cửa sổ
- **`Gamestate`** — enum điều hướng state: `PLAYING | MENU | PAUSED | GAME_OVER | QUIT`; field `state` là global mutable

### `GameObjects` — Đối tượng trong màn chơi
- **`LevelManager`** — load và quản lý Level từ TMX; chỉ có 1 level trong mảng hiện tại
- **`Level`** — dữ liệu map: collision layer (0/1), spawn point, door position, pig tiles
- **`GameOverlay`** — HUD vẽ lives (hearts); chỉ vẽ hearts, không vẽ level counter
- **`Door`** — cửa cuối màn; mở animation khi player nhấn E gần cửa
- **`Projectile`** — đạn pháo; di chuyển ngang, tắt khi trúng tường hoặc player

### `Inputs` — Xử lý sự kiện
- **`KeyboardInputs`** — implements `KeyListener`; forward event sang active state qua `gamePanel.getGame()`
- **`MouseInputs`** — implements `MouseListener + MouseMotionListener`; dùng `dispatch(Consumer<State>)` helper

### `Utilz` — Tầng tiện ích
Không import từ bất kỳ game package nào. Tất cả method là `static`.
- **`Constants`** — hằng số toàn cục: TILE_SIZE=32, GRAVITY=0.13f, GAME_WIDTH=640, GAME_HEIGHT=448
- **`HelpMethods`** — AABB collision: `canMoveHere()`, `isEntityOnFloor()`, snap-to-tile
- **`LoadSave`** — đọc sprite sheet từ file system
- **`AudioManager`** — sinh âm thanh procedurally (sine/square wave); 8 SFX IDs; không có private constructor
- **`TmxLoader`** — parse file `.tmx` (XML) từ Tiled editor
