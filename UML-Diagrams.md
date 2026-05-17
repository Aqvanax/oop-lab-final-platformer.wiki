# UML Class Diagram

## Arrow Legend

| Symbol | Type | Meaning |
|---|---|---|
| solid + hollow triangle | **Inheritance** | Subclass extends parent |
| filled diamond | **Composition** | Owner creates & controls lifecycle |
| hollow diamond | **Aggregation** | Owner holds a collection |
| solid arrow | **Association** | Holds reference, calls methods |
| dashed arrow | **Dependency** | Temporary use — parameter or static call |

---

## Diagram 1 — Class Inheritance

```mermaid
classDiagram
direction TB

    namespace EntityHierarchy {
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
            +update(int[][] lvlData) void
            +render(Graphics g, int xOff) void
            +takeDamage() void
            +respawn(float x, float y) void
        }
        class Enemy {
            <<abstract>>
            #int state
            #int walkDir
            #boolean shouldRemove
            #applyGravity(int[][] data) void
            +update(int[][] data, Player p) void*
            +draw(Graphics g, int xOff) void*
        }
        class Pig {
            -int attackCooldown
            +update(int[][] data, Player p) void
            +hurt(int damage) void
        }
        class Cannon {
            -int shootTimer
            -int shootDir
            +update(int[][] data, Player p) void
            +hurt(int damage) void
        }
    }

    namespace StateHierarchy {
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
            +setVictory(boolean v) void
        }
    }

    Entity <|-- Player
    Entity <|-- Enemy
    Enemy  <|-- Pig
    Enemy  <|-- Cannon

    State  <|-- Menu
    State  <|-- Playing
    State  <|-- Paused
    State  <|-- GameOver
```

---

## Diagram 2 — Runtime Relationships

Composition, aggregation, association and dependency between live objects.
Pig and Cannon extend Enemy (see Diagram 1); shown here in their runtime roles.

```mermaid
classDiagram
direction TB

    class Gamestate {
        <<enumeration>>
        PLAYING
        MENU
        PAUSED
        GAME_OVER
        QUIT
    }

    class Game {
        -int FPS_SET
        -int UPS_SET
        +update() void
        +render(Graphics g) void
        +windowFocusLost() void
    }

    class GamePanel {
        -Game game
        +getGame() Game
    }

    class GameWindow {
    }

    class Menu {
    }

    class Playing {
        -List~Enemy~ enemies
        -List~Projectile~ projectiles
        -int xLvlOffset
        +update() void
        +resetAll() void
    }

    class Paused {
    }

    class GameOver {
        -boolean isVictory
        +setVictory(boolean v) void
    }

    class Player {
        -boolean invincible
        +update(int[][] lvlData) void
        +takeDamage() void
    }

    class LevelManager {
        -Level[] levels
        -int currentLevelIndex
        +draw(Graphics g, int xOff) void
        +hasNextLevel() boolean
    }

    class Level {
        -int[][] collisionLayer
        +hasTmxData() boolean
    }

    class GameOverlay {
        +draw(Graphics g, Player p) void
    }

    class Door {
        -boolean opening
        +startOpening() void
    }

    class Enemy {
        <<abstract>>
        #boolean shouldRemove
        +update(int[][] d, Player p) void*
        +draw(Graphics g, int xOff) void*
    }

    class Pig {
        +hurt(int damage) void
    }

    class Cannon {
        -int shootDir
        +hurt(int damage) void
    }

    class Projectile {
        -boolean active
        +isActive() boolean
    }

    class KeyboardInputs {
        <<KeyListener>>
        +keyPressed(KeyEvent e) void
        +keyReleased(KeyEvent e) void
    }

    class MouseInputs {
        <<MouseListener>>
        +mouseClicked(MouseEvent e) void
        +mouseMoved(MouseEvent e) void
    }

    namespace Utilz {
        class Constants {
            <<utility>>
            TILE_SIZE = 32
            GRAVITY = 0.13f
            GAME_WIDTH = 640
            GAME_HEIGHT = 448
        }
        class HelpMethods {
            <<utility>>
            +canMoveHere()$ boolean
            +isEntityOnFloor()$ boolean
        }
        class LoadSave {
            <<utility>>
            +GetSpriteAtlas(String)$ BufferedImage
        }
        class AudioManager {
            <<utility>>
            +init()$ void
            +play(int sfxId)$ void
        }
        class TmxLoader {
            <<utility>>
            +load(String)$ TmxData
        }
    }

    %% ── Core orchestration ───────────────────────────
    Game --> Gamestate     : reads·writes
    Game *-- GamePanel
    Game *-- GameWindow
    Game *-- Menu
    Game *-- Playing
    Game *-- Paused
    Game *-- GameOver

    %% ── Input handling ───────────────────────────────
    GamePanel *-- MouseInputs
    GamePanel ..> KeyboardInputs : registers listener

    %% ── Playing owns objects ─────────────────────────
    Playing *-- Player
    Playing *-- LevelManager
    Playing *-- GameOverlay
    Playing *-- Door

    %% ── Playing holds collections ────────────────────
    Playing o-- Enemy      : enemies[ ]
    Playing o-- Projectile : projectiles[ ]

    %% ── Enemy subtypes (runtime roles) ───────────────
    Enemy <|-- Pig
    Enemy <|-- Cannon
    Cannon --> Projectile  : spawns

    %% ── Level data ───────────────────────────────────
    LevelManager *-- Level

    %% ── Utilz dependencies ───────────────────────────
    Playing      ..> AudioManager : uses utilz
    Player       ..> HelpMethods  : uses utilz
    LevelManager ..> TmxLoader    : uses utilz
```
