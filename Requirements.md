# Feature requirements
- [ ] [R1] - Must be playable on (PC or WebGL) and Android
- [ ] [R2] - Must contain reasonable sound effects and music
- [ ] [R3] - Must be stable and playable at reasonable FPS on at least Full HD
- [ ] [R4] - UI that adapts for different reasonable screen sizes
- [ ] [R5] - Non-trivial use of at least 1 plugin
- [ ] [R6] - Non-trivial use of Editor Extensions, so your game can be easily extensible for a game designer
- [ ] [R7] - Game controls using new input system

- [ ] [C1] - 2D game in general (Sprites, Tile maps, Sprite sheet animations, extensive use of tweening, …)

- [ ] [A1] - Implement Save/Load for your game
- [ ] [A4] - Use PCG (procedural content generation
- [ ] [A10] - Smart non-trivial AI
- [ ] [A16] - Game settings UI (audio groups, graphical settings, custom control binding, gameplay settings, etc.) 

# Specific implementation
- Scenes
    - [ ] Main menu scene
    - [ ] Map scene
    - [ ] Camp scene
- Components
    - [ ] Fight minigame
    - [ ] Lockpick minigame
- Level design
    - [ ] Dungeon procedural generator
    - [ ] Rooms - Treasure, Enemy and Merchant
- Gameplay mechanics
    - [ ] Limited energy per run
    - [ ] Flow: Defeat enemy -> get key -> unlock treasure -> get tokens -> get back to exit until energy is depleated 
    - [ ] Buyable upgrades (energy, enemies ...)
    - [ ] Attack with different weapon levels plus spell damage and potion healing during battle
- Builds
    - [ ] Build for Android
    - [ ] Build for WebGL
- Game
    - [ ] Save / Load game
    - [ ] Balanced config via Generic Algorithm
