# Interactive Canvas Globe

The portfolio's talks visualization uses Canvas 2D rather than SVG. A globe may contain thousands of map points and is redrawn continuously while rotating or being dragged; canvas handles that workload more efficiently than maintaining thousands of SVG DOM nodes.

The implementation still follows the same principles as the inference animations:

- Keep geometry and animation state in code.
- Use theme variables for color.
- Scale for device pixel ratio.
- Separate animation state from presentation.
- stop animation frames and event listeners when the component unmounts.
- Respect reduced-motion preferences.

## Rendering pipeline

For every frame:

1. Clear the canvas and move the origin to the globe center.
2. Rotate each latitude/longitude coordinate by the current yaw.
3. Project the visible hemisphere into screen coordinates.
4. Draw faint latitude and longitude guides.
5. Draw world points, then highlighted talk locations.
6. Advance the automatic rotation only when the user is not dragging.

The production portfolio contains a more detailed version in `src/components/Globe.vue`, including presentation cards and talk-specific interactions.

## Complete example: animated talks globe

Save this component as `TalksGlobe.vue` in a Vue 3/Vite application.

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

interface Location {
  city: string
  latitude: number
  longitude: number
}

const props = defineProps<{ locations: Location[] }>()
const canvas = ref<HTMLCanvasElement>()

let frame = 0
let observer: ResizeObserver | undefined
let dragging = false
let previousX = 0
let yaw = -0.35
let reducedMotion = false

// A compact point cloud keeps this example dependency-free. A production
// project can generate a denser array from Natural Earth or GeoJSON data.
const worldPoints: Array<[number, number]> = [
  [51.5, -0.1], [48.9, 2.3], [52.4, 4.9], [41.9, 12.5],
  [40.4, -3.7], [59.3, 18.1], [37.8, -122.4], [40.7, -74],
  [19.1, 72.9], [28.6, 77.2], [13.1, 80.3], [1.3, 103.8],
  [35.7, 139.7], [-33.9, 151.2], [-23.6, -46.6], [-34.6, -58.4],
  [30, 31.2], [-1.3, 36.8], [-33.9, 18.4], [25.2, 55.3],
]

function toRadians(value: number) {
  return value * Math.PI / 180
}

function project(latitude: number, longitude: number, radius: number) {
  const lat = toRadians(latitude)
  const lon = toRadians(longitude) + yaw
  const depth = Math.cos(lat) * Math.cos(lon)

  return {
    x: radius * Math.cos(lat) * Math.sin(lon),
    y: -radius * Math.sin(lat),
    depth,
    visible: depth > 0,
  }
}

function drawGlobe(
  context: CanvasRenderingContext2D,
  width: number,
  height: number,
) {
  const accent = getComputedStyle(document.documentElement)
    .getPropertyValue('--c-accent').trim() || '#63f58a'
  const radius = Math.min(width, height) * 0.36

  context.clearRect(0, 0, width, height)
  context.save()
  context.translate(width / 2, height / 2)

  const glow = context.createRadialGradient(0, 0, radius * 0.35, 0, 0, radius)
  glow.addColorStop(0, accent)
  glow.addColorStop(1, 'rgba(0, 0, 0, 0)')
  context.beginPath()
  context.arc(0, 0, radius, 0, Math.PI * 2)
  context.fillStyle = glow
  context.globalAlpha = 0.08
  context.fill()
  context.globalAlpha = 0.22
  context.strokeStyle = accent
  context.lineWidth = 1
  context.stroke()
  context.globalAlpha = 1

  drawGraticule(context, radius, accent)

  for (const [latitude, longitude] of worldPoints) {
    const point = project(latitude, longitude, radius)
    if (!point.visible) continue

    context.beginPath()
    context.arc(point.x, point.y, 1 + point.depth, 0, Math.PI * 2)
    context.fillStyle = accent
    context.globalAlpha = 0.2 + point.depth * 0.47
    context.fill()
  }
  context.globalAlpha = 1

  props.locations.forEach((location, index) => {
    const point = project(location.latitude, location.longitude, radius)
    if (!point.visible) return

    const pulse = reducedMotion
      ? 0
      : Math.sin(performance.now() / 320 + index) * 2

    context.beginPath()
    context.arc(point.x, point.y, 8 + pulse, 0, Math.PI * 2)
    context.fillStyle = accent
    context.globalAlpha = 0.1
    context.fill()

    context.beginPath()
    context.arc(point.x, point.y, 3.5, 0, Math.PI * 2)
    context.globalAlpha = 1
    context.fillStyle = accent
    context.shadowColor = accent
    context.shadowBlur = 12
    context.fill()
    context.shadowBlur = 0
  })

  context.restore()
}

function drawGraticule(
  context: CanvasRenderingContext2D,
  radius: number,
  accent: string,
) {
  context.strokeStyle = accent
  context.globalAlpha = 0.09
  context.lineWidth = 0.7

  for (let latitude = -60; latitude <= 60; latitude += 30) {
    context.beginPath()
    let started = false

    for (let longitude = -180; longitude <= 180; longitude += 4) {
      const point = project(latitude, longitude, radius)
      if (!point.visible) {
        started = false
        continue
      }
      if (!started) context.moveTo(point.x, point.y)
      else context.lineTo(point.x, point.y)
      started = true
    }
    context.stroke()
  }

  for (let longitude = -150; longitude <= 180; longitude += 30) {
    context.beginPath()
    let started = false

    for (let latitude = -90; latitude <= 90; latitude += 3) {
      const point = project(latitude, longitude, radius)
      if (!point.visible) {
        started = false
        continue
      }
      if (!started) context.moveTo(point.x, point.y)
      else context.lineTo(point.x, point.y)
      started = true
    }
    context.stroke()
  }

  context.globalAlpha = 1
}

function resizeAndDraw() {
  const element = canvas.value
  if (!element) return

  const rect = element.getBoundingClientRect()
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  element.width = Math.round(rect.width * dpr)
  element.height = Math.round(rect.height * dpr)

  const context = element.getContext('2d')!
  context.setTransform(dpr, 0, 0, dpr, 0, 0)
  drawGlobe(context, rect.width, rect.height)
}

function animate() {
  const element = canvas.value
  if (!element) return

  const rect = element.getBoundingClientRect()
  const context = element.getContext('2d')!
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  context.setTransform(dpr, 0, 0, dpr, 0, 0)

  if (!dragging && !reducedMotion) yaw += 0.0018
  drawGlobe(context, rect.width, rect.height)
  frame = requestAnimationFrame(animate)
}

function pointerDown(event: PointerEvent) {
  dragging = true
  previousX = event.clientX
  canvas.value?.setPointerCapture(event.pointerId)
}

function pointerMove(event: PointerEvent) {
  if (!dragging) return
  yaw += (event.clientX - previousX) * 0.006
  previousX = event.clientX
}

function pointerUp() {
  dragging = false
}

onMounted(() => {
  const element = canvas.value!
  reducedMotion = matchMedia('(prefers-reduced-motion: reduce)').matches

  observer = new ResizeObserver(resizeAndDraw)
  observer.observe(element)

  element.addEventListener('pointerdown', pointerDown)
  element.addEventListener('pointermove', pointerMove)
  element.addEventListener('pointerup', pointerUp)
  element.addEventListener('pointercancel', pointerUp)

  resizeAndDraw()
  if (!reducedMotion) frame = requestAnimationFrame(animate)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(frame)
  observer?.disconnect()

  const element = canvas.value
  element?.removeEventListener('pointerdown', pointerDown)
  element?.removeEventListener('pointermove', pointerMove)
  element?.removeEventListener('pointerup', pointerUp)
  element?.removeEventListener('pointercancel', pointerUp)
})
</script>

<template>
  <figure class="talks-globe">
    <canvas
      ref="canvas"
      aria-label="Interactive globe showing talk locations"
    />
    <figcaption>Drag to explore talk locations</figcaption>
  </figure>
</template>

<style scoped>
.talks-globe {
  width: min(56rem, 100%);
  margin: 0 auto;
}

canvas {
  display: block;
  width: 100%;
  height: clamp(22rem, 65vw, 42rem);
  cursor: grab;
  touch-action: none;
}

canvas:active {
  cursor: grabbing;
}

figcaption {
  color: color-mix(in srgb, var(--c-text) 45%, transparent);
  font: 0.72rem ui-monospace, SFMono-Regular, Menlo, monospace;
  text-align: center;
}
```

Usage:

```vue
<TalksGlobe
  :locations="[
    { city: 'Amsterdam', latitude: 52.37, longitude: 4.90 },
    { city: 'Bengaluru', latitude: 12.97, longitude: 77.59 },
    { city: 'Paris', latitude: 48.86, longitude: 2.35 },
  ]"
/>
```

## Adding real world geometry

The example deliberately uses a tiny built-in point cloud. For a recognizable world map:

1. Download a low-resolution Natural Earth or GeoJSON land dataset during development.
2. Convert polygon coordinates into a compact array of latitude/longitude points in a build script.
3. Ship only the generated point array to the browser.
4. Keep the source dataset and its attribution in the repository.

Preprocessing prevents every visitor from downloading and parsing a large atlas.

## Interaction extensions

- Hit-test projected markers on pointer movement to show a tooltip.
- Pause automatic rotation while a tooltip or detail card is active.
- Animate a connector from the selected marker to its card.
- Group multiple talks in the same city and expose the count in the tooltip.
- Provide a non-canvas list or table containing the same information.

Canvas itself does not expose individual markers to assistive technology, so the accessible list is important rather than optional.

## Performance checklist

- Cap device pixel ratio at `2` to avoid oversized canvas buffers.
- Reuse coordinate arrays and avoid allocating large objects inside each frame.
- Render only the visible hemisphere.
- Pause the loop when the page is hidden or the globe is off-screen.
- Cancel `requestAnimationFrame` and disconnect observers on unmount.
- Test pointer and touch dragging separately.
- Disable continuous movement when reduced motion is requested.
