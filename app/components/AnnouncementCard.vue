<script setup lang="ts">
import type { Announcement } from '~/types/announcements'

defineProps<{
  announcement: Announcement
  index?: string | number
}>()
</script>

<template>
  <article class="swiss-card rounded-lg p-5 sm:p-7 space-y-4">
    <div class="flex flex-wrap items-center justify-between gap-2 font-mono text-[10px]">
      <span class="text-accent uppercase tracking-wider font-semibold">
        <template v-if="index">{{ index }} · </template>COMUNICADO OFICIAL
      </span>
      <span class="inline-flex items-center gap-1.5 text-muted">
        <UIcon name="i-lucide-clock" class="size-3" />
        {{ formatDateTime(announcement.createdAt) }}
      </span>
    </div>

    <h3 class="font-display text-xl sm:text-2xl font-bold text-highlighted tracking-tight leading-snug">
      {{ announcement.title }}
    </h3>

    <p class="text-sm sm:text-[15px] text-secondary whitespace-pre-wrap leading-relaxed max-w-3xl">
      {{ announcement.content }}
    </p>
  </article>
</template>
