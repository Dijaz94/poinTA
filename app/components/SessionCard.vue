<script setup lang="ts">
import { computed } from 'vue'
import type { Session } from '~/types/sessions'
import { downloadSessionIcs, buildGoogleCalendarUrl } from '~/utils/calendar'

const props = withDefaults(
  defineProps<{
    session: Session
    variant?: 'kanban' | 'extraordinary'
    deleting?: boolean
    isAdmin?: boolean
    subjectName?: string
    index?: string | number
  }>(),
  {
    variant: 'kanban',
    deleting: false,
    isAdmin: false,
    subjectName: undefined,
    index: undefined,
  }
)

const emit = defineEmits<{
  edit: [session: Session]
  delete: [session: Session]
}>()

const gcalUrl = computed(() => buildGoogleCalendarUrl(props.session, props.subjectName))

const handleDownloadIcs = () => {
  downloadSessionIcs(props.session, props.subjectName)
}
</script>

<template>
  <!-- Variante Extraordinaria -->
  <article
    v-if="variant === 'extraordinary'"
    :data-id="session.id"
    class="swiss-card swiss-card-interactive rounded-lg p-5 flex items-center justify-between gap-4"
  >
    <div class="space-y-1.5 min-w-0">
      <div class="flex flex-wrap items-center gap-2 font-mono text-[10px]">
        <span class="px-2 py-0.5 rounded bg-accent-soft text-accent font-semibold">
          <template v-if="index">{{ index }} · </template>EXTRAORDINARIA
        </span>
        <span v-if="session.date" class="text-muted">
          {{ formatFullDate(session.date) }} · {{ session.startTime }} - {{ session.endTime }}
        </span>
        <span v-else class="text-muted">
          {{ session.startTime }} - {{ session.endTime }}
        </span>
      </div>

      <h4 class="font-display text-base font-bold text-highlighted leading-snug">
        {{ session.title }}
      </h4>

      <div
        v-if="session.location"
        class="font-mono text-xs text-secondary truncate"
        :title="session.location"
      >
        {{ session.location }}
      </div>
    </div>

    <!-- Acciones Admin -->
    <div v-if="isAdmin" class="flex items-center gap-1 shrink-0">
      <UButton
        color="neutral"
        variant="ghost"
        icon="i-lucide-square-pen"
        size="sm"
        aria-label="Editar sesión"
        @click="emit('edit', session)"
      />
      <UButton
        color="error"
        variant="ghost"
        icon="i-lucide-trash"
        size="sm"
        :loading="deleting"
        aria-label="Eliminar sesión"
        @click="emit('delete', session)"
      />
    </div>

    <!-- Acciones Estudiante -->
    <div v-else class="flex flex-col gap-1.5 shrink-0">
      <button
        type="button"
        class="px-3 py-1.5 rounded bg-elevated hover:border-accent border border-subtle font-mono text-[10px] text-highlighted transition-colors cursor-pointer text-center"
        title="Descargar archivo .ics"
        @click="handleDownloadIcs"
      >
        .ICS ↓
      </button>
      <a
        :href="gcalUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="px-3 py-1.5 rounded bg-surface hover:border-accent border border-subtle font-mono text-[10px] text-secondary hover:text-highlighted transition-colors text-center"
        title="Añadir a Google Calendar"
      >
        GCAL ↗
      </a>
    </div>
  </article>

  <!-- Variante Bloque Semanal (Cinta Horaria) -->
  <article
    v-else
    :data-id="session.id"
    class="p-3 rounded-md bg-main border-l-2 border-accent border-y border-r border-subtle space-y-2.5 min-w-0"
    :class="isAdmin ? 'cursor-grab active:cursor-grabbing' : ''"
  >
    <div class="space-y-1.5 min-w-0">
      <div class="flex items-center justify-between gap-1 min-w-0">
        <span class="font-mono text-[11px] font-semibold text-accent truncate">
          {{ session.startTime }} - {{ session.endTime }}
        </span>

        <div v-if="isAdmin" class="flex items-center gap-0.5 shrink-0">
          <UButton
            color="neutral"
            variant="ghost"
            icon="i-lucide-square-pen"
            size="xs"
            aria-label="Editar"
            @click="emit('edit', session)"
          />
          <UButton
            color="error"
            variant="ghost"
            icon="i-lucide-trash"
            size="xs"
            :loading="deleting"
            aria-label="Eliminar"
            @click="emit('delete', session)"
          />
        </div>
      </div>

      <h4 class="font-display text-sm font-bold text-highlighted leading-snug break-words line-clamp-2">
        {{ session.title }}
      </h4>

      <div
        v-if="session.location"
        class="font-mono text-[10px] text-secondary truncate"
        :title="session.location"
      >
        {{ session.location }}
      </div>
    </div>

    <!-- Botones de Exportación a Calendario (Vista Estudiante) -->
    <div
      v-if="!isAdmin"
      class="grid grid-cols-2 gap-1.5 pt-1"
    >
      <button
        type="button"
        class="py-1 rounded bg-surface hover:bg-elevated hover:border-accent border border-subtle font-mono text-[10px] text-highlighted transition-colors cursor-pointer"
        title="Descargar evento .ics"
        @click="handleDownloadIcs"
      >
        .ICS
      </button>
      <a
        :href="gcalUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="py-1 rounded bg-surface hover:bg-elevated hover:border-accent border border-subtle font-mono text-[10px] text-highlighted transition-colors text-center"
        title="Abrir en Google Calendar"
      >
        GCAL
      </a>
    </div>
  </article>
</template>
