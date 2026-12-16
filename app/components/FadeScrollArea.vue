<script setup lang="ts">
import type { HTMLAttributes } from 'vue'
import { onMounted, onUnmounted, ref } from 'vue'
import { cn } from '@/lib/utils'
import { ScrollArea } from './ui/scroll-area'

const props = defineProps<{ class?: HTMLAttributes['class'] }>()

const rootRef = ref<HTMLElement | null>(null)
const viewport = ref<Element | null>(null)
const showTopFade = ref(false)
const showBottomFade = ref(false)

let resizeObserver: ResizeObserver | null = null

function updateFades() {
  const vp = viewport.value
  if (!vp) return
  showTopFade.value = vp.scrollTop > 1
  showBottomFade.value = vp.scrollTop + vp.clientHeight < vp.scrollHeight - 1
}

// The generated tsconfig mixes two DOM lib copies (dom + webworker), so our
// Element types are structurally incompatible with ResizeObserver.observe's
// parameter type (and even with each other). Accept unknown here and cast
// straight to the exact expected parameter type.
function observeResize(el: unknown) {
  resizeObserver?.observe(el as Parameters<ResizeObserver['observe']>[0])
}

onMounted(() => {
  viewport.value = rootRef.value?.querySelector('[data-slot="scroll-area-viewport"]') ?? null
  if (!viewport.value) return

  viewport.value.addEventListener('scroll', updateFades, { passive: true })
  updateFades()

  if (typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver(updateFades)
    observeResize(viewport.value)
    // Content height changes (e.g. collapsibles toggling) must re-evaluate
    // the bottom fade even without a scroll event.
    const content = viewport.value.firstElementChild
    if (content) observeResize(content)
  } else {
    window.addEventListener('resize', updateFades)
  }
})

onUnmounted(() => {
  viewport.value?.removeEventListener('scroll', updateFades)
  resizeObserver?.disconnect()
  window.removeEventListener('resize', updateFades)
})
</script>

<template>
  <div ref="rootRef" :class="cn('relative', props.class)">
    <ScrollArea class="h-full">
      <slot />
    </ScrollArea>
    <div
      aria-hidden="true"
      :class="cn(
        'pointer-events-none absolute inset-x-0 top-0 z-10 h-8 bg-gradient-to-b from-background via-background/60 to-transparent transition-opacity duration-200',
        showTopFade ? 'opacity-100' : 'opacity-0',
      )"
    />
    <div
      aria-hidden="true"
      :class="cn(
        'pointer-events-none absolute inset-x-0 bottom-0 z-10 h-8 bg-gradient-to-t from-background via-background/60 to-transparent transition-opacity duration-200',
        showBottomFade ? 'opacity-100' : 'opacity-0',
      )"
    />
  </div>
</template>
