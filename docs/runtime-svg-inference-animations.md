# Runtime SVG Inference Animations

This portfolio renders its inference intro as inline SVG inside Vue components. The browser creates the SVG nodes at runtime, while CSS handles drawing, pulses, scans, fades, and phase transitions. No GIF, video, canvas, WebGL, or external SVG asset is required.

## Why use inline SVG

- SVG stays sharp at every viewport size.
- CSS variables can adapt it to light and dark themes.
- Vue can generate repeated structures such as GPU compute units.
- Semantic labels and reduced-motion behavior remain available.
- The animation requires no media download or image-generation service.

## Recommended structure

1. Give each animation phase its own Vue component or keyed `<section>`.
2. Use one SVG `viewBox` so the illustration scales responsively.
3. Generate repeated geometry from small data arrays rather than duplicating markup.
4. Animate presentation properties with CSS and keep Vue responsible for phase timing.
5. Render only one phase at a time with `<Transition mode="out-in">`.
6. Stop timers when the component unmounts.
7. bypass decorative motion when `prefers-reduced-motion: reduce` is active.

The production implementation is in `src/components/HomeInferencePrelude.vue`.

## Complete example: GPU execution phase

The following single-file component can be copied into a Vue 3/Vite project as `GpuExecutionAnimation.vue`.

```vue
<script setup lang="ts">
const computeTiles = Array.from({ length: 96 }, (_, index) => ({
  // Two compute banks, both constrained inside the inner GPU die.
  x: index < 48
    ? 218 + (index % 6) * 25
    : 592 + (index % 6) * 25,
  y: 98 + Math.floor(index % 48 / 6) * 34,
  delay: ((index * 17) % 260) + 35,
}))
</script>

<template>
  <section class="gpu-animation" aria-label="Request executing on a GPU">
    <svg viewBox="0 0 960 470" role="img" aria-labelledby="gpu-title">
      <title id="gpu-title">GPU execution architecture</title>

      <defs>
        <filter id="gpu-glow">
          <feGaussianBlur stdDeviation="5" result="blur" />
          <feMerge>
            <feMergeNode in="blur" />
            <feMergeNode in="SourceGraphic" />
          </feMerge>
        </filter>
      </defs>

      <path class="request" d="M12 235H180" />
      <text x="12" y="218">REQUEST</text>

      <rect class="die-edge" x="180" y="30" width="600" height="408" />
      <rect class="die-inner" x="195" y="45" width="570" height="378" />

      <rect
        v-for="index in 22"
        :key="`memory-top-${index}`"
        class="memory-band"
        :x="208 + (index - 1) * 25"
        y="56"
        width="17"
        height="22"
        :style="{ animationDelay: `${index * 7}ms` }"
      />

      <rect
        v-for="index in 22"
        :key="`memory-bottom-${index}`"
        class="memory-band"
        :x="208 + (index - 1) * 25"
        y="390"
        width="17"
        height="22"
        :style="{ animationDelay: `${index * 7 + 45}ms` }"
      />

      <rect
        v-for="(tile, index) in computeTiles"
        :key="index"
        class="compute-unit"
        :x="tile.x"
        :y="tile.y"
        width="22"
        height="25"
        :style="{
          animationDelay: `${tile.delay}ms`,
          transformOrigin: `${tile.x + 11}px ${tile.y + 12}px`,
        }"
      />

      <g class="crossbar">
        <path d="M400 92V376M560 92V376M350 170H610M350 234H610M350 298H610" />
        <circle cx="400" cy="170" r="4" />
        <circle cx="560" cy="170" r="4" />
        <circle cx="400" cy="298" r="4" />
        <circle cx="560" cy="298" r="4" />
      </g>

      <g class="gpu-core">
        <circle cx="480" cy="234" r="58" />
        <circle cx="480" cy="234" r="38" />
        <text x="480" y="230">GPU</text>
        <text x="480" y="246">EXECUTION</text>
      </g>

      <path class="egress" d="M780 235H948" />
      <text x="948" y="218" text-anchor="end">ACTIVATIONS</text>
      <rect class="scan" x="195" y="45" width="2" height="378" />
      <text class="caption" x="480" y="458">
        WEIGHTS → HBM → SM CLUSTERS → TENSOR CORES
      </text>
    </svg>
  </section>
</template>

<style scoped>
.gpu-animation {
  --bg: #030703;
  --text: #d8e1d5;
  --accent: #63f58a;
  --line: color-mix(in srgb, var(--text) 18%, transparent);
  width: min(72rem, 96vw);
  color: var(--text);
}

svg {
  display: block;
  width: 100%;
  height: auto;
}

text {
  fill: color-mix(in srgb, var(--text) 58%, transparent);
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 10px;
}

.request,
.egress {
  fill: none;
  stroke: var(--accent);
  stroke-width: 2;
  stroke-dasharray: 8 6;
  animation: signal-flow 0.55s linear infinite;
}

.die-edge {
  fill: color-mix(in srgb, var(--accent) 3%, var(--bg));
  stroke: var(--accent);
}

.die-inner {
  fill: none;
  stroke: var(--line);
}

.memory-band {
  fill: color-mix(in srgb, var(--accent) 5%, var(--bg));
  stroke: var(--line);
  opacity: 0.5;
  animation: memory-hit 0.2s ease both;
}

.compute-unit {
  fill: color-mix(in srgb, var(--accent) 3%, var(--bg));
  stroke: var(--line);
  opacity: 0.35;
  animation: compute-hit 0.22s ease both;
}

.crossbar path {
  fill: none;
  stroke: var(--accent);
  stroke-width: 0.7;
  stroke-dasharray: 3 5;
  animation: signal-flow 0.7s linear infinite;
}

.crossbar circle {
  fill: var(--accent);
  filter: url(#gpu-glow);
}

.gpu-core circle {
  fill: none;
  stroke: var(--accent);
  transform-origin: 480px 234px;
  animation: core-pulse 0.35s ease-in-out infinite alternate;
}

.gpu-core text {
  fill: var(--accent);
  text-anchor: middle;
}

.scan {
  fill: var(--accent);
  filter: url(#gpu-glow);
  animation: gpu-scan 0.5s ease-in-out infinite;
}

.caption {
  fill: var(--accent);
  text-anchor: middle;
}

@keyframes signal-flow {
  to { stroke-dashoffset: -28; }
}

@keyframes memory-hit {
  45% { fill: var(--accent); opacity: 1; filter: url(#gpu-glow); }
  100% { opacity: 0.7; }
}

@keyframes compute-hit {
  48% {
    fill: var(--accent);
    opacity: 1;
    transform: scale(1.08);
    filter: url(#gpu-glow);
  }
  100% { opacity: 0.58; transform: none; }
}

@keyframes core-pulse {
  to { transform: scale(1.08); opacity: 0.55; }
}

@keyframes gpu-scan {
  0% { x: 195px; opacity: 0; }
  8%, 92% { opacity: 0.8; }
  100% { x: 765px; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .gpu-animation * {
    animation: none !important;
  }

  .memory-band,
  .compute-unit {
    opacity: 0.58;
  }
}
</style>
```

## Adding the phase to a sequence

Keep phase timing in the parent instead of embedding timers in every SVG component:

```vue
<script setup lang="ts">
type Phase = 'prompt' | 'gpu' | 'transformer' | 'decode' | 'complete'

const phase = ref<Phase>('prompt')
const timers: ReturnType<typeof setTimeout>[] = []

function schedule(next: Phase, delay: number) {
  timers.push(setTimeout(() => { phase.value = next }, delay))
}

onMounted(() => {
  if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
    phase.value = 'complete'
    return
  }

  schedule('gpu', 1200)
  schedule('transformer', 1900)
  schedule('decode', 2550)
  schedule('complete', 3200)
})

onBeforeUnmount(() => timers.forEach(clearTimeout))
</script>

<template>
  <Transition name="phase" mode="out-in">
    <GpuExecutionAnimation v-if="phase === 'gpu'" key="gpu" />
    <!-- Render the other keyed phases here. -->
  </Transition>
</template>

<style scoped>
.phase-enter-active,
.phase-leave-active {
  transition: opacity 90ms ease-out, filter 90ms ease-out, transform 90ms ease-out;
}

.phase-enter-from {
  opacity: 0;
  filter: blur(7px);
  transform: scale(1.1);
}

.phase-leave-to {
  opacity: 0;
  filter: blur(6px);
  transform: scale(0.82);
}
</style>
```

## Performance checklist

- Animate `opacity`, `transform`, and SVG stroke properties where possible.
- Keep glow filters limited to small elements; large blurred regions are expensive.
- Remove inactive phases from the DOM instead of hiding all of them.
- Use a stable `viewBox` and avoid measuring layout during every animation frame.
- Test on a narrow viewport and a lower-powered mobile device.
- Keep the complete landing-page sequence short enough that content remains the focus.
- Always test the reduced-motion path.

## Customizing the example

Use site-level variables instead of the hard-coded example palette when integrating it:

```css
.gpu-animation {
  --bg: var(--c-bg);
  --text: var(--c-text);
  --accent: var(--c-accent);
}
```

Change the data arrays to alter density, timing, or architecture without rewriting SVG markup. When changing tile coordinates, verify that every tile remains within the inner die bounds.
