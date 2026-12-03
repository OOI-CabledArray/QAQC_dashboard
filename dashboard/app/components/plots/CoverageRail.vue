<script lang="ts" setup>
import { computed } from 'vue'

/**
 * Data-availability bar aligned to a date slider — the buffered-ranges pattern
 * from video scrubbers, applied to "which days have an image".
 *
 * Three states, because a missing image means different work depending on
 * whether the source recording still exists:
 *   present     — image published
 *   recoverable — no image, but raw data is on the archive (re-run the pipeline)
 *   absent      — no image and no raw data (nothing was recorded)
 */
const {
  images,
  raw,
  days,
  rawLoaded = false,
  label = (day: number) => String(day),
} = defineProps<{
  /** Day-of-year numbers that have a published image. */
  images: number[]
  /** Day-of-year numbers the raw archive still holds. */
  raw: number[]
  /** Length of the year, so the rail matches the slider's domain exactly. */
  days: number
  /**
   * Whether the raw archive could answer for this instrument. False while the
   * lookup is pending, and for instruments it does not cover (low-frequency
   * hydrophones come from IRIS) — gaps then read "unknown", not "not recorded".
   */
  rawLoaded?: boolean
  /** Formats a day-of-year for the tooltip. */
  label?: (day: number) => string
}>()

type State = 'present' | 'recoverable' | 'absent' | 'unknown'
type Span = { state: State; start: number; end: number }

const STATE_CLASS: Record<State, string> = {
  present: 'bg-primary-500',
  // Hatched rather than a second flat colour: distinguishable without relying
  // on hue, and reads as "something is owed here".
  recoverable: '-hatched',
  absent: 'bg-gray-200',
  unknown: 'bg-gray-300',
}

const STATE_TEXT: Record<State, string> = {
  present: 'Published',
  recoverable: 'No image — raw data available to re-run',
  absent: 'No image, no raw data',
  unknown: 'No image — raw archive not checked for this instrument',
}

/** Run-length encode the year, so a dozen spans render instead of 365 slots. */
const spans = computed<Span[]>(() => {
  const hasImage = new Set(images)
  const hasRaw = new Set(raw)

  const stateFor = (day: number): State => {
    if (hasImage.has(day)) return 'present'
    if (!rawLoaded) return 'unknown'
    return hasRaw.has(day) ? 'recoverable' : 'absent'
  }

  const result: Span[] = []
  for (let day = 1; day <= days; day++) {
    const state = stateFor(day)
    const last = result.at(-1)
    if (last && last.state === state) last.end = day
    else result.push({ state, start: day, end: day })
  }
  return result
})

/**
 * Gaps are drawn as marks positioned over a linear bar rather than as flex
 * children sized to fit. A one-day gap is ~1.4px and would otherwise vanish,
 * but widening it in the flow pushes every later span sideways — which made the
 * rail disagree with the slider thumb by up to 12px near short gaps. Here each
 * mark is centred on its true midpoint and only `min-width` makes it visible,
 * so position stays exact and only the mark's own width is approximate.
 */
const marks = computed(() =>
  spans.value
    .filter((span) => span.state !== 'present')
    .map((span) => {
      const length = span.end - span.start + 1
      // Midpoint of the span, as a fraction of the year.
      const centre = ((span.start - 1 + length / 2) / days) * 100
      return { span, centre, percent: (length / days) * 100 }
    }),
)

function tooltip(span: Span): string {
  const range =
    span.start === span.end
      ? label(span.start)
      : `${label(span.start)} – ${label(span.end)} (${span.end - span.start + 1} days)`
  return `${range}\n${STATE_TEXT[span.state]}`
}

const summary = computed(() => {
  const published = images.filter((day) => day <= days).length
  const missing = days - published
  const base = `${published} of ${days} days published.`
  if (missing === 0) return `All ${days} days published.`
  if (!rawLoaded) return `${base} ${missing} missing — raw archive not checked.`
  const recoverable = spans.value
    .filter((span) => span.state === 'recoverable')
    .reduce((sum, span) => sum + (span.end - span.start + 1), 0)
  const notRecorded = missing - recoverable
  return `${base} ${missing} missing — ${recoverable} re-runnable, ${notRecorded} not recorded.`
})
</script>

<template>
  <div class="mt-1">
    <!-- Linear base; gaps are marks laid over it, so x always maps straight to
         day-of-year and the rail cannot drift against the slider thumb. -->
    <div
      :aria-label="summary"
      class="bg-primary-500 h-1.5 overflow-hidden relative rounded-sm w-full"
      role="img"
      :title="summary"
    >
      <div
        v-for="(mark, i) in marks"
        :key="i"
        class="-mark absolute inset-y-0"
        :class="STATE_CLASS[mark.span.state]"
        :style="{ left: `${mark.centre}%`, width: `${mark.percent}%` }"
        :title="tooltip(mark.span)"
      />
    </div>
    <p class="mt-0.5 text-[10px] text-gray-400">{{ summary }}</p>
  </div>
</template>

<style scoped>
/* Centred on the span's true midpoint, so widening a short mark spreads the
   error symmetrically instead of shifting everything after it. */
.-mark {
  min-width: 3px;
  transform: translateX(-50%);
}

/* Diagonal hatch keeps "re-runnable" distinct without depending on hue. */
.-hatched {
  background-color: #fde68a;
  background-image: repeating-linear-gradient(45deg, transparent 0 2px, rgb(0 0 0 / 0.28) 2px 4px);
}
</style>
