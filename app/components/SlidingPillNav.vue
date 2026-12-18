<script setup lang="ts">
import { ref, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'

export interface SlidingPillItem {
  id: string
  label: string
  prefix?: string
  count?: number
  dot?: boolean
  to?: string
}

const props = withDefaults(
  defineProps<{
    items: SlidingPillItem[]
    activeId: string
    ariaLabel?: string
    fullWidth?: boolean
    size?: 'sm' | 'md'
    variant?: 'elevated' | 'surface'
  }>(),
  {
    ariaLabel: undefined,
    fullWidth: false,
    size: 'md',
    variant: 'elevated',
  }
)

const emit = defineEmits<{
  select: [id: string]
}>()

const trackRef = ref<HTMLElement | null>(null)
const isReady = ref(false)
const indicatorStyle = ref<{ width: string; transform: string; opacity: string }>({
  width: '0px',
  transform: 'translateX(0px)',
  opacity: '0',
})

let resizeObserver: ResizeObserver | null = null

function updateIndicator() {
  const track = trackRef.value
  if (!track || !props.activeId) return

  const activeEl = Array.from(track.querySelectorAll<HTMLElement>('[data-pill-id]')).find(
    el => el.dataset.pillId === props.activeId
  )

  if (activeEl && activeEl.offsetWidth > 0) {
    indicatorStyle.value = {
      width: `${activeEl.offsetWidth}px`,
      transform: `translateX(${activeEl.offsetLeft}px)`,
      opacity: '1',
    }
    isReady.value = true
  }
}

watch(
  () => [props.activeId, props.items.length, props.items.map(i => `${i.id}:${i.count ?? ''}`).join('|')],
  async () => {
    await nextTick()
    requestAnimationFrame(updateIndicator)
  }
)

onMounted(async () => {
  await nextTick()
  requestAnimationFrame(updateIndicator)

  if (typeof document !== 'undefined' && 'fonts' in document) {
    document.fonts.ready.then(() => {
      requestAnimationFrame(updateIndicator)
    })
  }

  if (typeof ResizeObserver !== 'undefined' && trackRef.value) {
    resizeObserver = new ResizeObserver(() => {
      requestAnimationFrame(updateIndicator)
    })
    resizeObserver.observe(trackRef.value)
  }
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
})

const paddingClasses = computed(() => {
  if (props.fullWidth) return 'flex-1 justify-center py-1.5 px-2 text-[11px]'
  if (props.size === 'sm') return 'px-3 py-1.5 text-[11px]'
  return 'px-2.5 sm:px-3.5 py-1.5 text-[11px] sm:text-xs'
})
</script>

<template>
  <div
    ref="trackRef"
    :role="items.some(i => i.to) ? undefined : 'tablist'"
    :aria-label="ariaLabel"
    class="subnav-track inline-flex items-center"
    :class="[
      fullWidth ? 'w-full flex' : '',
      variant === 'surface' ? '!bg-surface !border-strong' : '',
    ]"
  >
    <span
      class="subnav-indicator"
      :style="indicatorStyle"
      aria-hidden="true"
    />

    <template v-for="item in items" :key="item.id">
      <NuxtLink
        v-if="item.to"
        :to="item.to"
        :data-pill-id="item.id"
        class="subnav-btn inline-flex items-center gap-1.5 rounded-[6px] font-mono whitespace-nowrap shrink-0 cursor-pointer"
        :class="[
          paddingClasses,
          item.id === activeId
            ? [
                'text-[var(--accent-fg)] font-semibold',
                !isReady ? 'bg-accent' : '',
              ]
            : 'text-secondary hover:text-highlighted',
        ]"
      >
        <span v-if="item.prefix" class="opacity-75">{{ item.prefix }}</span>
        <span>{{ item.label }}</span>
        <span v-if="item.count !== undefined" class="opacity-80">({{ item.count }})</span>
      </NuxtLink>

      <button
        v-else
        type="button"
        role="tab"
        :aria-selected="item.id === activeId"
        :data-pill-id="item.id"
        class="subnav-btn inline-flex items-center gap-1.5 rounded-[6px] font-mono whitespace-nowrap shrink-0 cursor-pointer"
        :class="[
          paddingClasses,
          item.id === activeId
            ? [
                'text-[var(--accent-fg)] font-semibold',
                !isReady ? 'bg-accent' : '',
              ]
            : 'text-secondary hover:text-highlighted',
        ]"
        @click="emit('select', item.id)"
      >
        <span
          v-if="item.dot && item.id !== activeId"
          class="size-1.5 rounded-full bg-accent shrink-0"
          aria-hidden="true"
        />
        <span v-if="item.prefix" class="opacity-75">{{ item.prefix }}</span>
        <span>{{ item.label }}</span>
        <span v-if="item.count !== undefined" class="opacity-80">({{ item.count }})</span>
      </button>
    </template>
  </div>
</template>
