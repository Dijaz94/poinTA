<script setup lang="ts">
import type { PollOptionData } from '~/types/announcements'
import { pluralVotes, votePercentage } from '~/utils/poll'

defineProps<{
  options: PollOptionData[]
  totalVotes?: number | null
  votedOptionId?: string | null
  /** Padding del item: 'md' (público) o 'sm' (admin) */
  size?: 'sm' | 'md'
}>()
</script>

<template>
  <div class="space-y-2.5">
    <div
      v-for="(opt, idx) in options"
      :key="opt.id"
      class="rounded-md border transition-colors space-y-2"
      :class="[
        size === 'sm' ? 'p-2.5' : 'p-3.5',
        votedOptionId === opt.id
          ? 'bg-accent-soft border-accent'
          : 'bg-main border-subtle',
      ]"
    >
      <div class="flex items-center justify-between gap-2 text-xs sm:text-sm">
        <div class="flex items-center gap-1.5 min-w-0">
          <span class="font-mono text-accent font-semibold shrink-0">
            {{ String.fromCharCode(65 + idx) }}.
          </span>
          <span class="font-medium text-highlighted truncate">{{ opt.label }}</span>
          <span
            v-if="votedOptionId === opt.id"
            class="font-mono text-[9px] font-semibold uppercase px-1.5 py-0.5 rounded bg-accent shrink-0"
          >
            TU VOTO
          </span>
        </div>

        <span class="font-mono text-[11px] text-secondary shrink-0">
          {{ opt.voteCount }} {{ pluralVotes(opt.voteCount) }} · <strong class="text-highlighted">{{ votePercentage(opt.voteCount, totalVotes) }}%</strong>
        </span>
      </div>

      <!-- Barra de progreso Bermellón -->
      <div class="w-full h-1.5 rounded-full bg-elevated overflow-hidden">
        <div
          class="h-full bg-accent transition-all duration-500"
          :style="{ width: `${votePercentage(opt.voteCount, totalVotes)}%` }"
        />
      </div>
    </div>
  </div>
</template>
