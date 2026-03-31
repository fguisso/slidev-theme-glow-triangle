<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useNav } from '@slidev/client'

const { currentSlideRoute } = useNav()

/**
 * Glow Triangle Background
 *
 * Animated background with two layers:
 * 1. Large blurred gradient triangles that transition per-slide (glow effect)
 * 2. Small SVG wireframe triangles with continuous CSS animation
 *
 * Frontmatter options:
 * - triangleOpacity: number   — opacity of glow triangles (default: 0.45)
 * - triangleHue: number       — hue rotation in degrees (default: 0)
 * - triangleSeed: string      — custom seed for stable randomization (default: 'glow-triangle')
 * - triangles: false          — disable the background entirely
 */

// Mulberry32 PRNG — no external dependencies
function mulberry32(a: number) {
  return function () {
    a |= 0
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}

function strHash(s: string): number {
  let h = 0x811c9dc5
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i)
    h = Math.imul(h, 0x01000193)
  }
  return h >>> 0
}

type Vec2 = [number, number]

const fm = computed(() => (currentSlideRoute.value?.meta?.slide as any)?.frontmatter ?? {})
const opacity  = computed(() => +(fm.value.triangleOpacity ?? 0.6))
const hue      = computed(() => +(fm.value.triangleHue ?? 0))
const disabled = computed(() => fm.value.triangles === false)
const seed     = computed<string>(() =>
  fm.value.triangleSeed === false || fm.value.triangleSeed === 'false'
    ? String(Date.now())
    : fm.value.triangleSeed ?? 'glow-triangle',
)

// ── Large glow triangles (3 points each, change per slide) ──────────────
function randBetween(rand: () => number, a: number, b: number) {
  return rand() * (b - a) + a
}

function genTriPoly(
  rand: () => number,
  xMin: number, xMax: number,
  yMin: number, yMax: number,
): string {
  const pts: Vec2[] = Array.from({ length: 3 }, () => [
    randBetween(rand, xMin, xMax),
    randBetween(rand, yMin, yMax),
  ])
  return pts.map(([x, y]) => `${(x * 100).toFixed(2)}% ${(y * 100).toFixed(2)}%`).join(', ')
}

function useGlowTri(
  xMin: number, xMax: number,
  yMin: number, yMax: number,
  slot: number,
) {
  function compute() {
    const page = currentSlideRoute.value?.no ?? 0
    const s = strHash(`${seed.value}:${page}:${slot}`)
    const rand = mulberry32(s)
    return genTriPoly(rand, xMin, xMax, yMin, yMax)
  }
  const poly = ref(compute())
  watch(currentSlideRoute, () => { poly.value = compute() })
  return poly
}

const tri1 = useGlowTri(-0.2, 0.7, -0.2,  0.65, 1)  // top-left  → green
const tri2 = useGlowTri( 0.3, 1.2,  0.4,  1.2,  2)  // bot-right → purple
const tri3 = useGlowTri( 0.1, 1.0, -0.3,  0.55, 3)  // top-right → blue

// ── Small wireframe triangles (static, rotate only on slide change) ──────
// Coordinates in SVG viewBox units: 100 × 56.25 (16:9)
interface WireTri {
  cx: number; cy: number
  r: number; rot: number
  color: string; opacity: number
}

const WIRE_TRIS: WireTri[] = [
  { cx:  8,  cy:  9,  r: 3.2, rot:  10, color: '#00ff7f', opacity: 0.09 },
  { cx: 88,  cy:  8,  r: 2.6, rot: 130, color: '#9a1aff', opacity: 0.08 },
  { cx: 72,  cy: 44,  r: 4.0, rot: 220, color: '#6e6eff', opacity: 0.06 },
  { cx: 18,  cy: 46,  r: 2.2, rot:  60, color: '#00ff7f', opacity: 0.07 },
  { cx: 94,  cy: 29,  r: 1.9, rot: 170, color: '#9a1aff', opacity: 0.10 },
  { cx: 47,  cy:  4,  r: 1.6, rot:  45, color: '#6e6eff', opacity: 0.08 },
  { cx: 57,  cy: 51,  r: 3.0, rot: 280, color: '#00ff7f', opacity: 0.06 },
  { cx:  3,  cy: 32,  r: 2.0, rot:  90, color: '#6e6eff', opacity: 0.09 },
  { cx: 38,  cy: 50,  r: 1.5, rot: 200, color: '#9a1aff', opacity: 0.07 },
  { cx: 65,  cy: 20,  r: 2.8, rot:  15, color: '#00ff7f', opacity: 0.05 },
]

// Per-slide seeded rotation for each wireframe triangle.
// Triangles are static within a slide; rotate to new angle on slide change.
const wireRotations = computed(() => {
  const page = currentSlideRoute.value?.no ?? 0
  return WIRE_TRIS.map((_, i) => {
    const s = strHash(`wire:${seed.value}:${page}:${i}`)
    const rand = mulberry32(s)
    return Math.round(rand() * 360)
  })
})

// Build SVG polygon points for a regular triangle centred at (0,0)
function triPoints(r: number, rotDeg: number): string {
  return Array.from({ length: 3 }, (_, i) => {
    const a = ((i * 120 + rotDeg) * Math.PI) / 180
    return `${(Math.cos(a) * r).toFixed(3)},${(Math.sin(a) * r).toFixed(3)}`
  }).join(' ')
}
</script>

<template>
  <div v-if="!disabled" class="tri-bg" aria-hidden="true">
    <!-- Base background color layer -->
    <div class="bg-base" />

    <!-- ── Large glow triangles ──────────────────────────────────────── -->
    <div
      class="glow-layer"
      :style="{ filter: `blur(78px) hue-rotate(${hue}deg)` }"
    >
      <div
        class="glow-tri"
        :style="{
          clipPath: `polygon(${tri1})`,
          opacity,
          background: 'linear-gradient(135deg, #00ff7f, #00cc55)',
        }"
      />
      <div
        class="glow-tri"
        :style="{
          clipPath: `polygon(${tri2})`,
          opacity: opacity * 0.75,
          background: 'linear-gradient(135deg, #9a1aff, #6600bb)',
        }"
      />
      <div
        class="glow-tri"
        :style="{
          clipPath: `polygon(${tri3})`,
          opacity: opacity * 0.55,
          background: 'linear-gradient(135deg, #6e6eff, #4444bb)',
        }"
      />
    </div>

    <!-- ── Wireframe triangles (SVG) ─────────────────────────────────── -->
    <svg
      class="wire-layer"
      viewBox="0 0 100 56.25"
      preserveAspectRatio="xMidYMid slice"
      xmlns="http://www.w3.org/2000/svg"
    >
      <!-- outer <g> uses SVG transform for positioning (not CSS) -->
      <!-- inner polygon uses CSS animation — no conflict -->
      <g
        v-for="(t, i) in WIRE_TRIS"
        :key="i"
        :transform="`translate(${t.cx}, ${t.cy})`"
      >
        <polygon
          class="wire-tri"
          :points="triPoints(t.r, t.rot)"
          fill="none"
          :stroke="t.color"
          stroke-width="0.12"
          :opacity="t.opacity"
          :style="{ '--rot': `${wireRotations[i]}deg` }"
        />
      </g>
    </svg>

  </div>
</template>

<style scoped>
.tri-bg {
  position: absolute;
  inset: 0;
  z-index: -10;
  overflow: hidden;
  pointer-events: none;
}

/* Glow layer & each triangle div transition on slide change */
.glow-layer,
.glow-tri {
  transition: clip-path 2.5s ease, opacity 1.5s ease;
}

.glow-layer {
  position: absolute;
  inset: 0;
  animation: glow-breathe 8s ease-in-out infinite alternate;
}

@keyframes glow-breathe {
  from { opacity: 0.85; }
  to   { opacity: 1; }
}

.bg-base {
  position: absolute;
  inset: 0;
  background: #020204;
}

.glow-tri {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

/* SVG wire layer */
.wire-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

/* Each wireframe triangle holds a seeded angle per-slide.
   On slide change, CSS transition animates to the new rotation.
   NOTE: class is on <polygon>, NOT on the positioning <g>.
   This avoids CSS transform overriding the SVG translate attribute. */
.wire-tri {
  transform-box: fill-box;
  transform-origin: center;
  transform: rotate(var(--rot, 0deg));
  transition: transform 0.9s cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
