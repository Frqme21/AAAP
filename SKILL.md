Transform average, untextured, or low-res Three.js or Babylon.js browser games into AAA-grade, Epic Games / Valve / Respawn-level experiences. Use when the user asks to upgrade a 3D web game's visuals, game feel, lighting, shaders, audio, AI, or performance to AAA quality without relying on heavy external textures.

# AAAP AAA Protocol

Upgrade a basic Three.js or Babylon.js prototype into a 60+ FPS, studio-grade AAA browser experience. Combine brutal GPU/CPU optimization, strict PBR material discipline, Valve-grade spatial readability, and Respawn-level game feel.

## When to Use

- The user wants to make an existing Three.js or Babylon.js prototype look and feel like a AAA game.
- The game currently uses flat colors, basic Phong/Lambert materials, or low-res textures.
- The user asks for "0 to hero", "Epic/Valve/Respawn-level", "juice", "AAA polish", or "better graphics and feel" in a browser game.

## Steps

### 1. Lock the Performance & Precision Architecture

Establish strict engine limits before adding visual flair:

- **Draw-Call & Instancing Budget:** Keep draw calls under 150/frame. Use `InstancedMesh` or `BatchedMesh` (Three.js) or `ThinInstances` (Babylon.js) for repeated props, foliage, projectiles, and decals.
- **Modern Backend & Fill-Rate:** Use `WebGPURenderer` with WebGL 2 fallback (Three.js) or Babylon.js Frame Graph. Cap DPR at `Math.min(window.devicePixelRatio, 2)`.
- **Zero-Allocation Hot Loops:** Pre-allocate all scratch `Vector3`, `Matrix4`, and `Quaternion` objects at module scope. Pool all transient entities (bullets, particles, hit sparks, decals) to eliminate GC stutters.
- **Floating Origin & Reversed-Z:** For large worlds (>2 km), keep world coordinates camera-relative (`ObjectPos - CameraPos`) to prevent `float32` vertex jitter, and use logarithmic or Reversed-Z depth buffers where supported to eliminate distant Z-fighting.

### 2. Enforce AAA PBR & Material Discipline

Never leave flat `MeshBasicMaterial` or `MeshLambertMaterial` on world geometry. Upgrade to Physically Based Rendering using procedural data:

- **Strict Albedo Clamping:** Clamp Base Color between **30–50 sRGB** (darkest soot) and **240 sRGB** (brightest snow). Never use pure black `(0,0,0)` or pure white `(255,255,255)`. Zero baked directional shadows in albedo.
- **Dielectric vs. Metal F0:** Non-metals reflect 2–5% (`metallic: 0.0`); raw metals reflect 70–100% (`metallic: 1.0`). Painted or rusted metal is treated as dielectric (`0.0`).
- **Procedural Micro-Detail & Triplanar Shading:** Generate tileable Perlin/Simplex/Voronoi noise on an offscreen `<canvas>` or in-shader to drive `roughnessMap` and `normalMap`. Layer a high-frequency **Micro-Detail Normal Map** (tiling 10x–20x, faded by distance) so surfaces stay crisp inches from the camera.
- **Height-Lerp Blending & Edge Wear:** Use screen-space derivatives (`dFdx`/`dFdy`) or vertex colors with height-lerp masks so dirt, moss, and puddles settle into crevices first. Add subtle Fresnel rim lighting on characters and interactive props.

### 3. Build a 4-Pass Lighting & Post-Processing Stack

Light in strict functional passes (Valve/Epic style) rather than placing lights randomly:

1. **Global Pass:** Procedural PMREM environment map (sky gradient + sun disc + ground bounce) for realistic IBL reflections, plus a crisp shadow-casting key light (`PCFSoftShadowMap` / Cascaded Shadows).
2. **Wayfinding Pass:** Brightly light primary exits and critical paths; keep dead-ends dim so players navigate instinctively without UI clutter.
3. **Gameplay Pass:** Place rim lights or cool/warm contrast lights to separate enemy silhouettes from busy backgrounds.
4. **Mood & Post-Processing:** Exponential fog (`FogExp2`) tinted to the horizon, `ACESFilmicToneMapping`, high-threshold HDR bloom (`threshold > 0.85`, driven by emissive `intensity > 1.5`), and subtle vignette/chromatic aberration on impacts.

### 4. Engineer Respawn & Valve-Grade "Game Feel" (Juice)

AAA games secretly bend the rules in the player's favor and exaggerate feedback:

- **Input Forgiveness:** Implement **Coyote Time** (80–120ms jump grace window after leaving a ledge) and **Input Buffering** (queue jump/fire/dodge inputs 100ms before an action finishes).
- **Asymmetric Jump Gravity:** Apply 1.5x–2x stronger gravity when falling than when rising, and reduce gravity near the jump apex for crisp air control.
- **Hitbox Asymmetry & Attack Tokens:** Make player hurtboxes slightly smaller than their visual model and enemy hurtboxes/player weapon hitboxes slightly larger. Use an **Attack Token Pool** (e.g., max 2 simultaneous melee attackers) so crowds circle and telegraph instead of dogpiling unfairly.
- **Camera Choreography & Hit-Stop:** Add dynamic FOV kicks on sprints/dashes, spring-damped strafe tilt, directional impulse camera shake (not pure random noise), and **Hit-Stop** (freeze attacker/target for 2–4 frames / 30–60ms on heavy hits with emissive flash).
- **Delayed "Ghost" Health Bars:** Drop the primary health bar instantly on hit, while a secondary white/yellow ghost bar drains 300ms later so players clearly read burst damage.

### 5. Procedural 3D Spatial Audio & Dynamic Mixing

Use the Web Audio API (`PannerNode` + `ConvolverNode` + procedural synthesis) with zero external audio files:

- **Foley Layering:** Assemble gunshots/impacts from 3 randomized layers: **Transient** (sharp click), **Body** (low-end punch), and **Tail** (procedural reverb), with subtle pitch randomization per shot.
- **Sidechain Ducking:** Automatically duck ambient wind/music by 6–12 dB for 200ms when explosions, heavy hits, or critical cues fire.

### 6. Enforce Spatial Readability & Scale

- **Value Compression & 60-30-10 Rule:** Keep background walls/floors in a compressed mid-tone value range (25%–65% brightness) and low saturation. Reserve high contrast and saturated accent colors (10% budget) strictly for climbable ledges, explosives, pickups, and enemies.
- **Third-Person Scale Distortion:** Widen doorways and hallways by 1.5x–2x over real-world proportions so third-person cameras never clip or feel claustrophobic.

## Gotchas

- **Over-Blooming:** Keep bloom threshold at `0.85+` and drive glow with HDR emissives (`intensity > 1.5`) so the scene doesn't wash out.
- **Per-Frame Allocations:** Never call `new THREE.Vector3()` or `new BABYLON.Vector3()` inside `update()` or `render()`.
- **Mobile GPU Limits:** Disable SSAO and halve bloom resolution on mobile; keep ACES tone mapping and IBL active everywhere.
