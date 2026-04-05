# Touch Chaos Arena — Spec

Mobile-first roguelite survivor built as a single `index.html` (Canvas + vanilla JS).

## Implemented Core Mechanics
- Auto-fire toward nearest enemy with fire-rate scaling.
- Touch-and-drag virtual joystick movement (mouse fallback for desktop).
- Increasing enemy density and wave progression every 30 seconds.
- XP orb collection on kills; level-up overlay with 1-of-3 random upgrade choices.
- HP system with invincibility frames and hit feedback.
- Game over panel with score, wave reached, and restart.

## Upgrade Pool (10)
1. Fire rate +20%
2. Bullet damage +15%
3. Movement speed +15%
4. Max health +1
5. Magnet (XP attraction radius boost)
6. Piercing bullets
7. Double shot
8. Orbitals (auto-damage satellites)
9. Crit chance +10%
10. Explosion on kill (AoE)

## Enemy Types
- Fast/small
- Tanky/slow
- Shooter
- Swarm
- Boss every 5 waves

## Mobile HUD
- Health bar (top-left)
- Wave + score (top-center)
- Pause button (top-right)
- XP bar (bottom)
- Virtual joystick (left/bottom)

## Visual Style
- Dark space background, neon glow bullets/enemies/player.
- Particle hits/explosions and screen shake on impact.
- Color coding: red (damage), blue (speed), green (defense), purple (special).

## Technical Notes
- Single-file deployment (`index.html`)
- `requestAnimationFrame` loop with delta-time
- Touch events: `touchstart/touchmove/touchend`
- Lightweight pooling helper + array cleanup
- High score persisted via `localStorage`
