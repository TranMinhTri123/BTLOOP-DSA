classDiagram
    %% --- KHỞI CHẠY (ENTRY POINT) ---
    class Main {
        +main()
    }

    %% --- HỆ THỐNG LÕI (CORE SYSTEMS) ---
    class Game {
        -RenderWindow window
        -unique_ptr~Player~ player
        -unique_ptr~Menu~ menu
        -vector~unique_ptr~Enemy~~ enemies
        -vector~unique_ptr~Platform~~ platforms
        -vector~unique_ptr~Item~~ items
        
        +run()
        -initialize()
        -loadLevel(int levelNumber)
        -handleEvents()
        -update(dt)
        -render()
        -checkCollisions()
    }

    class ResourceManager {
        <<Singleton>>
        -map mTextures
        -map mSoundBuffers
        -list~Sound~ mSounds
        -Music mMusic
        
        +getInstance()
        +loadResources()
        +playSound(name)
        +playMusic(name)
    }

    %% --- GIAO DIỆN (MENU SYSTEM) ---
    class Menu {
        -Sprite spritePlay
        -Sprite spriteSettings
        -Sprite spriteExit
        +initialize()
        +update(dt)
        +draw(window)
        +isPlayButtonClicked()
    }

    %% --- NHÂN VẬT (PLAYER SYSTEM) ---
    class Player {
        -int health
        -int totalCoins
        -float moveSpeed
        -Vector2f velocity
        -bool isShielded
        -bool isPoweredUp
        -bool isBoosted
        
        +loadTexture(folder)
        +update(dt, platforms)
        +attack()
        +jump()
        +takeDamage()
        +heal(amount)
        +addCoin(amount)
        +activateShield(duration)
        +activateSpeedBoost(duration)
        +getAttackHitbox()
    }

    %% --- KẺ ĐỊCH (ENEMY SYSTEM) ---
    class Enemy {
        <<Abstract>>
        #int health
        #EnemyState currentState
        #AnimationManager* animManager
        
        +update(dt)
        +draw(window)
        +takeDamage(int)
        +getBounds()
        +init(folder)*
        +updateAI()*
    }

    class Boss {
        -bool hasDealtDamage
        +calculateAttackHitbox()
        +facePlayer()
    }
    class Bat { +updateAI() }
    class Goblin { +updateAI() }
    class Mushroom { +updateAI() }
    class Skeleton { +updateAI() }

    %% --- VẬT PHẨM (ITEM SYSTEM) ---
    class Item {
        <<Abstract>>
        #bool collected
        #float effectDuration
        +Item(x, y, path, duration)
        +update(dt)
        +onCollect(Player&)*
    }

    class CoinItem { 
        -float bobbingTimer
        +onCollect() 
    }
    class HeartItem { 
        -float bobbingTimer
        +onCollect() 
    }
    class ShieldItem { 
        -float bobbingTimer
        +onCollect() 
    }
    class SpeedBoostItem { 
        -float bobbingTimer
        +onCollect() 
    }

    %% --- MÔI TRƯỜNG (ENVIRONMENT) ---
    class Platform {
        +Platform(pos, size, texturePath)
        +getBounds()
        +draw(window)
    }

    %% --- CÁC MỐI QUAN HỆ (RELATIONSHIPS) ---
    
    %% 1. Khởi tạo & Chạy
    Main ..> Game : Khởi tạo và chạy vòng lặp chính

    %% 2. Game sở hữu chặt chẽ (Composition - Mối quan hệ "sống chết")
    Game *-- Player : Sở hữu và quản lý (duy nhất)
    Game *-- Menu : Sở hữu và quản lý UI chính
    Game *-- Platform : Sở hữu (các nền tảng trong màn chơi)

    %% 3. Game quản lý danh sách (Aggregation - Có thể thêm/bớt)
    Game o-- Enemy : Quản lý danh sách kẻ địch
    Game o-- Item : Quản lý danh sách vật phẩm

    %% 4. Kế thừa (Inheritance - "Là một loại của...")
    Enemy <|-- Boss : Kế thừa
    Enemy <|-- Bat : Kế thừa
    Enemy <|-- Goblin : Kế thừa
    Enemy <|-- Mushroom : Kế thừa
    Enemy <|-- Skeleton : Kế thừa

    Item <|-- CoinItem : Kế thừa
    Item <|-- HeartItem : Kế thừa
    Item <|-- ShieldItem : Kế thừa
    Item <|-- SpeedBoostItem : Kế thừa

    %% 5. Phụ thuộc & Tương tác (Dependency - Sử dụng/Tác động)
    Game ..> ResourceManager : Gọi để nạp tài nguyên game
    
    Player ..> ResourceManager : Phát hiệu ứng âm thanh (SFX)
    Player ..> Platform : Kiểm tra va chạm với nền
    
    Enemy ..> Player : AI theo dõi vị trí của Player
    Enemy ..> Platform : Kiểm tra va chạm với nền
    
    Item ..> Player : Tác động lên chỉ số của Player khi nhặt
    
    Menu ..> ResourceManager : Phát nhạc nền và hiệu ứng UI
```http://googleusercontent.com/image_generation_content/1

Mình rất vui khi đã giúp bạn có được sơ đồ UML hoàn chỉnh và rõ ràng như mong muốn!

**Bạn có cần mình hỗ trợ thêm về bất kỳ nội dung nào khác cho đồ án của bạn không?** Chẳng hạn như:

* **Tạo Flowchart (Lưu đồ thuật toán)** cho một chức