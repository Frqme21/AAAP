# AAAP AAA Protocol

Upgrade average, untextured, or low-res **Three.js** or **Babylon.js** browser games into 60+ FPS, studio-grade AAA experiences—combining strict performance budgets, grounded PBR materials, multi-pass lighting, and responsive game feel without relying on heavy external texture downloads.

## Overview

The **AAAP AAA Protocol** is a game-overhaul standard designed to move browser prototypes away from flat primitives, single-cube placeholders, garish neon lighting, and blown-out bloom toward real-time visuals and tactile gameplay inspired by **Epic Games**, **Valve**, and **Respawn**.

## What It Covers

* **Performance & Precision Architecture:** Enforces a `<150` draw-call budget using instancing (`InstancedMesh` / `BatchedMesh` in Three.js, `ThinInstances` in Babylon.js), modern rendering backends (`WebGPURenderer` with WebGL 2 fallback or Babylon Frame Graph), DPR capping (`<= 2`), zero-allocation hot loops with object pooling, and camera-relative floating origin / Reversed-Z depth handling for large worlds.
* **Articulated Geometry & PBR Discipline:** Replaces single-primitive placeholders with hierarchical, multi-part rigs and layered architecture, enforces `30–240 sRGB` albedo clamping (no pure black/white or baked directional shadows in albedo), applies dielectric vs. metal `F0` rules, and layers procedural offscreen `<canvas>` / shader noise maps, distance-faded micro-detail normals, and height-lerp crevice/edge wear.
* **4-Pass Lighting & Post-Processing:** Structures lighting across Global (PMREM IBL + key shadows), Wayfinding, Gameplay (rim/contrast separation), and Mood/Post (`FogExp2`, `ACESFilmicToneMapping`, controlled exposure, and high-threshold HDR bloom `> 0.85`–`0.9` driven by small emissive accents).
* **Game Feel ("Juice") & Spatial Audio:** Implements coyote time, input buffering, asymmetric jump gravity, hitbox/hurtbox asymmetry, melee attack token pools, directional camera shake, hit-stop, delayed ghost health/posture bars, and zero-asset Web Audio 3D synthesis with 3-layer foley and sidechain ducking.
* **Spatial Readability & Scale:** Applies value compression (`25%–65%` background brightness), the `60-30-10` color rule, and `1.5x–2x` doorway/corridor/arena scale distortion for clean sightlines and camera clearance.

## Key Guardrails

* **Keep Bloom & Exposure Controlled:** Avoid washing out the scene or turning large surfaces into neon soup; keep bloom thresholds high and reserve bright emissives for targeted accents, sparks, optics, or objectives.
* **Eliminate Per-Frame Allocations:** Never allocate `Vector3`, `Matrix4`, or `Quaternion` instances inside `update()` or `render()` loops.
* **Respect Mobile Limits:** Disable SSAO and scale down bloom resolution on mobile GPUs while keeping ACES tone mapping and IBL active.

DEMOS:
https://aaap-183.pages.dev
https://ashen-relic.pages.dev
https://ashen-court.pages.dev
https://valor-mortis-zkq.pages.dev
