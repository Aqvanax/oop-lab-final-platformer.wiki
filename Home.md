# OOP Platformer — Project Wiki

> **Môn học:** Lập trình Hướng đối tượng — HK2 2025-2026, HCMIU
>
> **Mục đích tài liệu này:** Giải thích toàn bộ thiết kế phần mềm của dự án — từ kiến trúc tổng thể, cách áp dụng các nguyên tắc OOP, Design Pattern, đến SOLID principles — dành cho người đã biết các khái niệm OOP cơ bản.

---

## Mục lục (Table of Contents)

| Trang | Nội dung |
|-------|----------|
| **[Architecture](Architecture)** | Sơ đồ package, class hierarchy, luồng hoạt động game loop và rendering pipeline |
| **[OOP Concepts](OOP-Concepts)** | Abstraction · Encapsulation · Inheritance · Polymorphism trong code thực tế |
| **[Design Patterns](Design-Patterns)** | State Pattern · Template Method · Game Loop Pattern · Singleton-like |
| **[SOLID Principles](SOLID-Principles)** | Phân tích đầy đủ 5 nguyên tắc SRP · OCP · LSP · ISP · DIP |

---

## Giới thiệu dự án (Project Overview)

**Kings and Pigs Platformer** là game 2D side-scrolling viết bằng Java thuần, không dùng game engine bên ngoài.

| Thuộc tính | Giá trị |
|-----------|---------|
| Ngôn ngữ | Java (JDK 11+) |
| Framework UI | AWT / Swing |
| Số màn chơi | 3 levels |
| Nhân vật chính | King Human |
| Kẻ thù | Pig (tuần tra) · Cannon (pháo tự động) |
| Điều khiển | WASD / Space: di chuyển · J / Click chuột trái: tấn công · E: tương tác cửa · Esc: tạm dừng |

### Gameplay Flow

```
[Menu] --"Play"--> [Playing] --"thắng cả 3 màn"--> [GameOver: Victory]
                      |
                   "hết mạng"
                      |
                  [GameOver: Lose]
                      |
                   "Retry"
                      |
                  [Playing] (reset)
```

---

## Kiến trúc package tổng quan

```mermaid
graph TD
    main["📦 main\nGame · GamePanel · GameWindow · MainClass"]
    gamestates["📦 gamestates\nState · Menu · Playing\nPaused · GameOver · Gamestate"]
    entities["📦 entities\nEntity · Player · Enemy\nPig · Cannon"]
    objects["📦 objects\nProjectile · Door"]
    levels["📦 levels\nLevel · LevelManager"]
    inputs["📦 inputs\nKeyboardInputs · MouseInputs"]
    ui["📦 ui\nGameOverlay"]
    utilz["📦 utilz\nConstants · HelpMethods\nLoadSave · AudioManager · TmxLoader"]

    main -->|"điều phối"| gamestates
    main -->|"nhận input"| inputs
    inputs -->|"gọi lệnh"| gamestates
    gamestates -->|"cập nhật"| entities
    gamestates -->|"cập nhật"| objects
    gamestates -->|"tải map"| levels
    gamestates -->|"vẽ HUD"| ui
    entities -->|"dùng"| utilz
    levels -->|"dùng"| utilz
    gamestates -->|"dùng"| utilz
```

---

## Các kỹ thuật nổi bật trong dự án

| Kỹ thuật | Class áp dụng | Vấn đề giải quyết |
|----------|--------------|-------------------|
| **State Pattern** | `Game` + `Gamestate` + `State` | Quản lý trạng thái game (menu/playing/paused) không dùng if-else phức tạp |
| **Template Method Pattern** | `Enemy` → `Pig`, `Cannon` | Tái sử dụng logic chung (gravity, collision) giữa các loại kẻ thù |
| **Fixed-timestep Game Loop** | `Game.run()` | Physics ổn định 120 UPS bất kể FPS — tránh micro-bouncing |
| **Binary Collision Layer** | `HelpMethods.isSolid()` | Tách layer visual tiles khỏi layer va chạm — dễ thêm tilesets mới |
| **Coyote Time** | `Player.coyoteTimer` | Nhảy được trong 6 ticks sau khi bước ra khỏi mép — game feel tốt hơn |
| **Jump Buffer** | `Player.jumpBufferTimer` | Queue lệnh nhảy 8 ticks trước khi chạm đất — responsive controls |
| **Invincibility Frames** | `Player.invincible` | Miễn dịch tạm thời sau khi bị đánh — tránh mất nhiều mạng liên tiếp |
| **Procedural Audio** | `AudioManager` | Tạo âm thanh 8-bit bằng code toán học, không cần file âm thanh |
| **Sprite Sheet Loading** | `LoadSave` + `Player/Pig/Cannon` | Đọc và cắt sprite từ PNG sheet — dùng chung cho mọi entity |
| **TMX Map Support** | `TmxLoader` | Đọc file map XML từ Tiled editor — Level 1 được thiết kế bằng GUI |

---

## Cấu trúc file source

```
src/
├── main/
│   ├── MainClass.java      ← Entry point: khởi tạo Game
│   ├── Game.java           ← Game loop + điều phối states
│   ├── GamePanel.java      ← JPanel: nơi vẽ frame
│   └── GameWindow.java     ← JFrame: cửa sổ game
├── gamestates/
│   ├── Gamestate.java      ← Enum: MENU, PLAYING, PAUSED, GAME_OVER, QUIT
│   ├── State.java          ← Abstract base class cho mọi game state
│   ├── Menu.java           ← Màn hình chính
│   ├── Playing.java        ← Logic game chính (camera, enemies, physics)
│   ├── Paused.java         ← Màn hình tạm dừng
│   └── GameOver.java       ← Màn hình thắng/thua
├── entities/
│   ├── Entity.java         ← Abstract: x, y, hitbox, health
│   ├── Player.java         ← King: physics, animation, attack, mechanics
│   ├── Enemy.java          ← Abstract: AI chung (gravity, patrol helpers)
│   ├── Pig.java            ← Kẻ thù tuần tra
│   └── Cannon.java         ← Pháo tự động, bất tử
├── objects/
│   ├── Projectile.java     ← Đạn pháo
│   └── Door.java           ← Cửa ra cấp độ
├── levels/
│   ├── Level.java          ← Dữ liệu 1 màn: tile data, spawn, collision layer
│   └── LevelManager.java   ← Quản lý 3 màn, load/next/reset
├── inputs/
│   ├── KeyboardInputs.java ← Lắng nghe bàn phím → gọi Playing/Game
│   └── MouseInputs.java    ← Lắng nghe chuột → gọi Playing/Game
├── ui/
│   └── GameOverlay.java    ← Vẽ HUD: lives, health bar
└── utilz/
    ├── Constants.java      ← Hằng số toàn cục: TILE_SIZE, GRAVITY, SCALE...
    ├── HelpMethods.java    ← Thuật toán va chạm AABB
    ├── LoadSave.java       ← Đọc ảnh sprite từ classpath
    ├── AudioManager.java   ← Sinh âm thanh procedurally
    └── TmxLoader.java      ← Parse XML map từ Tiled
```
