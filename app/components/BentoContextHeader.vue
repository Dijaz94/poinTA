<script setup lang="ts">
import { computed } from 'vue'
import type { Subject } from '~/types/subjects'
import type { Session } from '~/types/sessions'
import type { Announcement } from '~/types/announcements'
import { findNextSession, formatTimeRemaining } from '~/utils/calendar'
import { isPollExpired } from '~/utils/poll'
import { usePinnedSubjects } from '~/composables/usePinnedSubjects'

const props = defineProps<{
  subjectId: string
  subject?: Subject | null
  status?: 'pending' | 'success' | 'error' | 'idle'
}>()

const { isPinned, togglePin } = usePinnedSubjects()
const pinned = computed(() => isPinned(props.subjectId))

// Reutiliza la caché de anuncios y horario de la asignatura con la misma key
const { data: sessions } = useFetch<Session[]>(
  () => `/api/schedule?subjectId=${props.subjectId}`,
  {
    key: () => `schedule-${props.subjectId}`,
    getCachedData: (key, nuxtApp) => nuxtApp.payload.data[key] ?? nuxtApp.static.data[key],
  }
)

const { data: announcements } = useFetch<Announcement[]>(
  () => `/api/announcements?subjectId=${props.subjectId}`,
  {
    key: () => `announcements-${props.subjectId}`,
    getCachedData: (key, nuxtApp) => nuxtApp.payload.data[key] ?? nuxtApp.static.data[key],
  }
)

const nextSession = computed(() => findNextSession(sessions.value))

const activePoll = computed(() => {
  if (!announcements.value) return null
  return announcements.value.find(
    a => a.type === 'POLL' && !isPollExpired(a.deadline)
  ) ?? null
})
</script>

<template>
  <section
    aria-label="Franja de telemetría de la asignatura"
    class="max-w-6xl w-full mx-auto px-4 sm:px-6 pt-6 sm:pt-8"
  >
    <!-- Estado de carga -->
    <div v-if="status === 'pending'">
      <USkeleton class="h-14 w-full rounded-lg" />
    </div>

    <!-- Franja de Telemetría Compacta Cerámica & Bermellón -->
    <div
      v-else-if="subject"
      class="px-4 py-3 rounded-lg bg-surface border border-subtle flex flex-col lg:flex-row lg:items-center justify-between gap-3"
    >
      <!-- Izquierda: Identidad compacta + Pin -->
      <div class="flex flex-wrap items-center gap-2.5 min-w-0">
        <span class="font-mono text-[11px] px-2 py-0.5 rounded bg-elevated border border-subtle text-accent font-semibold shrink-0">
          {{ subject.code || 'SIN-COD' }}
        </span>
        <h1 class="font-display text-base sm:text-lg font-bold text-highlighted tracking-tight truncate">
          {{ subject.name }}
        </h1>
        <span class="font-mono text-[10px] text-muted hidden sm:inline shrink-0">
          // SEM {{ subject.semester }}
        </span>

        <button
          type="button"
          class="p-1.5 rounded border transition-colors cursor-pointer ml-0.5 shrink-0"
          :class="pinned
            ? 'border-accent text-accent bg-accent-soft'
            : 'border-subtle text-secondary hover:border-accent hover:text-accent'"
          :aria-label="pinned ? 'Quitar de asignaturas fijadas' : 'Fijar esta asignatura en el inicio'"
          :title="pinned ? 'Asignatura fijada' : 'Fijar asignatura'"
          @click="togglePin(subject.id)"
        >
          <UIcon :name="pinned ? 'i-lucide-pin-off' : 'i-lucide-pin'" class="size-3.5" />
        </button>

        <!-- Badge interactivo si hay votación activa -->
        <NuxtLink
          v-if="activePoll"
          :to="`/${subjectId}#poll-${activePoll.id}`"
          class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded bg-accent-soft border border-accent/40 font-mono text-[10px] font-semibold text-accent hover:bg-accent hover:text-[var(--accent-fg)] transition-colors shrink-0"
          :title="activePoll.title"
        >
          <span class="size-1.5 rounded-full bg-current" aria-hidden="true" />
          <span>VOTACIÓN ACTIVA</span>
          <span v-if="activePoll.deadline" class="opacity-85">· {{ formatTimeRemaining(activePoll.deadline) }}</span>
        </NuxtLink>
      </div>

      <!-- Derecha: Metadatos en línea (Ayudantes · Próxima sesión · Contadores) -->
      <div class="flex flex-wrap items-center gap-x-3.5 gap-y-2 text-[11px] font-mono text-secondary pt-2 lg:pt-0 border-t lg:border-t-0 border-subtle">
        <div class="flex items-center gap-1.5 min-w-0">
          <span class="text-muted shrink-0">TA:</span>
          <span v-if="subject.users?.length" class="text-highlighted font-medium font-sans text-xs truncate max-w-[180px] sm:max-w-[240px]">
            {{ subject.users.map(u => u.name).join(' · ') }}
          </span>
          <span v-else class="text-muted font-sans text-xs">Por asignar</span>
        </div>

        <span class="hidden sm:inline text-muted" aria-hidden="true">·</span>

        <NuxtLink
          :to="`/${subjectId}/schedule`"
          class="flex items-center gap-1.5 hover:text-accent transition-colors group min-w-0"
          title="Ver cinta horaria"
        >
          <span class="w-1.5 h-1.5 rounded-full bg-accent shrink-0" aria-hidden="true" />
          <template v-if="nextSession">
            <span class="text-highlighted group-hover:text-accent transition-colors truncate">
              {{ nextSession.dayText }} · {{ nextSession.timeRange }}
            </span>
            <span v-if="nextSession.session.location" class="text-muted truncate max-w-[120px] hidden sm:inline">
              {{ nextSession.session.location }}
            </span>
          </template>
          <span v-else class="text-muted group-hover:text-accent transition-colors">
            Sin bloques próximos
          </span>
          <span class="text-accent transition-transform group-hover:translate-x-0.5 shrink-0">→</span>
        </NuxtLink>

        <span class="hidden xl:inline text-muted" aria-hidden="true">·</span>

        <div class="hidden xl:flex items-center gap-1.5 text-[10px] text-muted shrink-0">
          <span>
            <strong class="text-highlighted">{{ String(subject._count?.announcements ?? announcements?.length ?? 0).padStart(2, '0') }}</strong> AVI
          </span>
          <span>/</span>
          <span>
            <strong class="text-highlighted">{{ String(subject._count?.materials ?? 0).padStart(2, '0') }}</strong> MAT
          </span>
          <span>/</span>
          <span>
            <strong class="text-highlighted">{{ String(subject._count?.sessions ?? sessions?.length ?? 0).padStart(2, '0') }}</strong> HOR
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
