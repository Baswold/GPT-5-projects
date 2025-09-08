# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This is a single-page web game called "Highstorm Run" - a Three.js-based 3D browser game inspired by the Stormlight Archive series. The entire game is contained in `highstorm_run_2.html`.

## Development & Testing

**Serve the file**: The game requires HTTP serving (not file:// protocol) due to Three.js CDN dependencies and WebGL requirements. Use a local server like:
- `python -m http.server 8000` (Python)
- `npx serve .` (Node.js)
- Live Server extension in VS Code

**Testing**: Open in a modern browser with WebGL support. The game includes built-in self-tests that run in the browser console on load.

## Game Architecture

**Core Systems**:
- **Scene Setup** (lines 65-75): Three.js scene, camera, renderer with fog and lighting
- **Terrain Generation** (lines 78-88): Procedural plateau and chasm system with collision detection
- **Storm System** (lines 97-114): Moving storm wall with shader effects, rain particles, and lightning
- **Player Movement** (lines 115-127): First-person controls with pointer lock, no external control library
- **Physics** (lines 128-164): Custom ground collision, rock collision, and "Lashing" (floating) mechanics
- **Game Loop** (lines 141-188): Movement, storm advancement, particle updates, HUD updates, win/lose conditions

**Key Technical Details**:
- Uses Three.js r128 (specifically chosen for CylinderGeometry compatibility)
- Custom shader material for animated storm wall effects
- Procedural terrain with collision detection using bounding boxes
- Particle system for rain that follows the player
- Custom physics without external physics engine
- Pointer lock API for mouse control

**Game Mechanics**:
- WASD/Arrow keys for movement, mouse for looking
- Space for "Lashing" (floating using stormlight energy)
- E to inhale stormlight, R for burst movement
- Stormlight depletes over time when floating or sprinting
- Win by reaching the shelter before the storm catches you

This is a complete, standalone game with no external dependencies beyond Three.js CDN.