<script setup lang="ts">
import type { Subject } from '~/types/subjects'

defineProps<{
  subject: Subject
}>()

const emit = defineEmits<{
  unpin: [subjectId: string]
}>()
</script>

<template>
  <div
    class="group inline-flex items-stretch rounded-md border border-subtle bg-surface hover:border-accent transition-colors duration-200 overflow-hidden"
  >
    <NuxtLink
      :to="`/${subject.id}`"
      class="inline-flex items-center gap-2.5 pl-3 pr-2.5 min-h-10 text-xs sm:text-sm font-medium text-highlighted hover:text-accent transition-colors"
    >
      <span
        v-if="subject.code"
        class="font-mono text-[11px] font-semibold uppercase px-1.5 py-0.5 rounded bg-elevated text-accent border border-subtle group-hover:bg-accent group-hover:text-[var(--accent-fg)] group-hover:border-accent transition-colors"
      >
        {{ subject.code }}
      </span>
      <span class="truncate max-w-45 sm:max-w-60 font-display font-semibold">
        {{ subject.name }}
      </span>
      <UIcon
        name="i-lucide-arrow-up-right"
        class="size-3.5 text-muted group-hover:text-accent shrink-0 transition-transform duration-200 group-hover:translate-x-0.5 group-hover:-translate-y-0.5"
      />
    </NuxtLink>

    <button
      type="button"
      class="inline-flex items-center justify-center min-w-10 min-h-10 border-l border-subtle text-muted hover:text-accent hover:bg-accent-soft transition-colors cursor-pointer"
      :aria-label="`Desfijar ${subject.name}`"
      :title="`Desfijar ${subject.name}`"
      @click.prevent="emit('unpin', subject.id)"
    >
      <UIcon name="i-lucide-pin-off" class="size-3.5" />
    </button>
  </div>
</template>
