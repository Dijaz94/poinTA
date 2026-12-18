<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(
  defineProps<{
    index?: number | string
    code?: string | null
    eyebrow?: string
    accent?: 'none' | 'cobalt' | 'lichen' | 'terracotta'
    interactive?: boolean
    padded?: boolean
  }>(),
  {
    index: undefined,
    code: undefined,
    eyebrow: undefined,
    accent: 'none',
    interactive: false,
    padded: true,
  }
)

const formattedIndex = computed(() => {
  if (props.index === undefined || props.index === null || props.index === '') return null
  if (typeof props.index === 'number') {
    return String(props.index).padStart(2, '0')
  }
  return props.index
})

const hasHeaderBar = computed(() => {
  return Boolean(formattedIndex.value || props.code || props.eyebrow)
})

const accentClasses = computed(() => {
  switch (props.accent) {
    case 'cobalt':
      return 'border-strong'
    case 'lichen':
      return 'border-[var(--status-open)]/40'
    case 'terracotta':
      return 'border-accent/45'
    default:
      return ''
  }
})
</script>

<template>
  <article
    class="swiss-card flex flex-col overflow-hidden"
    :class="[
      interactive ? 'swiss-card-interactive' : '',
      accentClasses,
    ]"
  >
    <!-- Cabecera de Tarjeta Suiza -->
    <header
      v-if="hasHeaderBar || $slots.meta"
      class="flex flex-wrap items-center justify-between gap-2 px-5 py-3 border-b border-subtle bg-elevated/60 font-mono text-[10px]"
    >
      <div class="flex items-center gap-2 min-w-0">
        <span
          v-if="formattedIndex"
          class="inline-flex items-center justify-center px-1.5 py-0.5 rounded font-semibold shrink-0"
          :class="accent === 'cobalt' || accent === 'terracotta'
            ? 'bg-accent text-[var(--accent-fg)]'
            : 'bg-surface border border-subtle text-highlighted'"
        >
          {{ formattedIndex }}
        </span>
        <span
          v-if="eyebrow"
          class="uppercase tracking-wider truncate"
          :class="accent === 'terracotta' ? 'text-accent font-semibold' : 'text-secondary font-medium'"
        >
          {{ eyebrow }}
        </span>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <slot name="meta">
          <span v-if="code" class="font-mono text-[10px] text-muted uppercase tracking-wider">
            {{ code }}
          </span>
        </slot>
      </div>
    </header>

    <!-- Cuerpo Principal -->
    <div class="flex-1 flex flex-col" :class="padded ? 'p-5 sm:p-6' : ''">
      <slot />
    </div>

    <!-- Pie de Tarjeta Opcional -->
    <footer
      v-if="$slots.footer"
      class="px-5 py-3.5 border-t border-subtle bg-elevated/50"
    >
      <slot name="footer" />
    </footer>
  </article>
</template>
