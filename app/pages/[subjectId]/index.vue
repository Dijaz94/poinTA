<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Announcement } from '~/types/announcements'
import type { SlidingPillItem } from '~/components/SlidingPillNav.vue'
import { isPollExpired } from '~/utils/poll'

const route = useRoute()
const subjectId = computed(() => route.params.subjectId as string)

const { data: announcements, status, error, refresh } = await useFetch<Announcement[]>(
  () => `/api/announcements?subjectId=${subjectId.value}`,
  {
    key: () => `announcements-${subjectId.value}`,
  }
)

const activeFilter = ref<'ALL' | 'COMMUNICATION' | 'POLL'>('ALL')

const filteredAnnouncements = computed(() => {
  if (!announcements.value) return []
  if (activeFilter.value === 'ALL') return announcements.value
  return announcements.value.filter(a => a.type === activeFilter.value)
})

const counts = computed(() => {
  const list = announcements.value ?? []
  return {
    all: list.length,
    communication: list.filter(a => a.type === 'COMMUNICATION').length,
    poll: list.filter(a => a.type === 'POLL').length,
  }
})

const filterPillItems = computed<SlidingPillItem[]>(() => [
  { id: 'ALL', label: 'TODOS', count: counts.value.all },
  { id: 'COMMUNICATION', label: 'AVISOS', count: counts.value.communication },
  { id: 'POLL', label: 'VOTACIONES', count: counts.value.poll, dot: counts.value.poll > 0 },
])

function formatIndex(idx: number): string {
  return String(idx + 1).padStart(2, '0')
}

function isOpenPoll(item: Announcement): boolean {
  return item.type === 'POLL' && !isPollExpired(item.deadline)
}
</script>

<template>
  <div class="space-y-6">
    <!-- Cabecera Protagonista de Sección + Pills Deslizantes -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 pb-4 border-b border-strong">
      <div class="space-y-1">
        <div class="font-mono text-[11px] text-accent uppercase tracking-widest">
          01 // BITÁCORA Y CONSULTAS
        </div>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-highlighted tracking-tight">
          Anuncios y <span class="text-accent">votaciones</span>.
        </h2>
        <p class="text-sm text-secondary">
          Comunicados oficiales y encuestas del equipo docente.
        </p>
      </div>

      <div v-if="announcements && announcements.length > 0" class="flex flex-wrap items-center gap-2 shrink-0">
        <SlidingPillNav
          :items="filterPillItems"
          :active-id="activeFilter"
          size="sm"
          variant="surface"
          aria-label="Filtrar publicaciones"
          @select="(id) => activeFilter = id as 'ALL' | 'COMMUNICATION' | 'POLL'"
        />
      </div>
    </div>

    <!-- Estado de Error -->
    <UAlert
      v-if="error"
      color="error"
      variant="soft"
      icon="i-lucide-triangle-alert"
      title="No se pudieron cargar los anuncios."
    >
      <template #description>
        <div class="flex items-center justify-between gap-4">
          <span>Ocurrió un error al consultar la bitácora de la asignatura.</span>
          <UButton color="neutral" variant="soft" size="sm" @click="() => refresh()">Reintentar</UButton>
        </div>
      </template>
    </UAlert>

    <!-- Estado de Carga -->
    <div v-else-if="status === 'pending'" class="space-y-4">
      <div v-for="i in 2" :key="i" class="swiss-card p-6 space-y-3">
        <USkeleton class="h-5 w-1/3" />
        <USkeleton class="h-4 w-full" />
        <USkeleton class="h-4 w-5/6" />
      </div>
    </div>

    <!-- Estado Vacío -->
    <div
      v-else-if="announcements?.length === 0"
      class="text-center py-14 px-4 rounded-lg border border-dashed border-strong bg-surface/50"
    >
      <UIcon name="i-lucide-megaphone" class="size-8 text-muted mb-3 mx-auto" />
      <h3 class="font-display text-xl font-bold text-highlighted mb-1">Bitácora sin publicaciones</h3>
      <p class="text-sm text-secondary max-w-sm mx-auto">
        Aún no se han registrado comunicados ni votaciones para esta asignatura.
      </p>
    </div>

    <div
      v-else-if="filteredAnnouncements.length === 0"
      class="text-center py-12 px-4 rounded-lg border border-dashed border-strong bg-surface/50"
    >
      <p class="font-mono text-xs text-muted uppercase">No hay publicaciones en esta categoría.</p>
    </div>

    <!-- Feed con Índice Numérico Lateral (01, 02, 03) -->
    <div v-else class="space-y-5">
      <div
        v-for="(item, idx) in filteredAnnouncements"
        :id="item.type === 'POLL' ? `poll-${item.id}` : undefined"
        :key="item.id"
        class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-start scroll-mt-24"
      >
        <div class="sm:col-span-1 flex sm:flex-col items-center gap-2 pt-1">
          <span
            class="font-mono text-xs px-2 py-1 rounded border font-semibold"
            :class="isOpenPoll(item)
              ? 'border-accent text-accent bg-accent-soft'
              : item.type === 'POLL'
                ? 'border-strong text-secondary bg-elevated'
                : 'border-strong text-highlighted bg-surface'"
          >
            {{ formatIndex(idx) }}
          </span>
        </div>

        <div class="sm:col-span-11">
          <AnnouncementCard
            v-if="item.type === 'COMMUNICATION'"
            :announcement="item"
            :index="formatIndex(idx)"
          />
          <PollCard
            v-else-if="item.type === 'POLL'"
            :announcement="item"
            :index="formatIndex(idx)"
            @voted="refresh"
          />
        </div>
      </div>
    </div>
  </div>
</template>
