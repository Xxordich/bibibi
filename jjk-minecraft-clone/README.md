# JJK Minecraft Clone 👁️

A browser-based Minecraft clone with Jujutsu Kaisen elements built using Three.js.

## Features

### Minecraft Elements:
- 🧱 Build and destroy blocks
- 🌍 Procedural terrain generation
- 🎮 First-person controls (WASD + mouse)
- 📦 Multiple block types (Dirt, Grass, Cursed Water, Cursed Energy)

### Jujutsu Kaisen Elements:
- ⚡ **Cursed Energy System** - Regenerates over time
- 💥 **Cursed Technique** (Press E) - Destroy blocks in an area using cursed energy
- 🔮 **Domain Expansion** (Shift + E) - Ultimate ability with special visual effects
- 🎨 Purple-themed UI representing cursed energy

## Controls

| Action | Key |
|--------|-----|
| Move | W, A, S, D |
| Jump | Space |
| Place Block | Left Click |
| Remove Block | Right Click |
| Select Block Type | 1, 2, 3, 4 |
| Cursed Technique | E |
| Domain Expansion | Shift + E |

## How to Run

Simply open `index.html` in a modern web browser (Chrome, Firefox, Edge, etc.). No installation required!

The game uses Three.js loaded via CDN, so you need an internet connection for the first load.

## Block Types

1. **Dirt** (Brown) - Basic building block
2. **Cursed Water** (Blue) - Special water-like block
3. **Cursed Energy** (Purple) - Glowing cursed energy block
4. **Grass** (Green) - Natural terrain block

## Cursed Energy Abilities

### Cursed Technique (E)
- Cost: 30 Cursed Energy
- Effect: Destroys blocks in a medium radius in front of you
- Visual: Purple particle explosion

### Domain Expansion (Shift + E)
- Cost: 80 Cursed Energy
- Effect: Destroys blocks in a large radius
- Visual: Screen turns dark purple, massive particle explosion
- Cooldown: Requires high cursed energy charge

## Technical Details

- Built with **Three.js** for 3D rendering
- Uses **PointerLockControls** for FPS-style camera
- Raycasting for block selection and placement
- Particle system for cursed energy effects
- Responsive design that adapts to window size

## Future Enhancements

Possible features to add:
- Different cursed techniques from various JJK characters
- Cursed spirits as enemies
- More block types
- Inventory system
- Saving/loading worlds
- Multiplayer support

Enjoy building your JJK-inspired world! 👁️✨
