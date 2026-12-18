<script setup lang="ts">
import type { Subject } from '~/types/subjects'

defineProps<{
  subjectId: string
  subject?: Subject | null
  status: 'pending' | 'success' | 'error' | 'idle'
  isAdmin?: boolean
}>()
</script>

<template>
  <!-- En vista pública renderiza la Franja de Telemetría Compacta -->
  <BentoContextHeader
    v-if="!isAdmin"
    :subject-id="subjectId"
    :subject="subject"
    :status="status"
  />

  <!-- En vista Admin renderiza una franja técnica compacta -->
  <div
    v-else
    class="border-b border-subtle bg-elevated/50"
  >
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-2.5 min-w-0">
        <span class="font-mono text-[10px] font-semibold px-2 py-0.5 rounded bg-accent-soft border border-accent/40 text-accent uppercase tracking-wider shrink-0">
          MODO EDICIÓN TA
        </span>
        <h1 v-if="subject" class="font-display text-lg sm:text-xl font-bold text-highlighted truncate">
          {{ subject.name }}
        </h1>
        <USkeleton v-else-if="status === 'pending'" class="h-6 w-48" />
      </div>

      <UButton
        v-if="subject"
        :to="`/${subject.id}`"
        color="secondary"
        variant="soft"
        size="xs"
        icon="i-lucide-external-link"
        label="Abrir ficha pública"
        class="lg:hidden"
      />
    </div>
  </div>
</template>
