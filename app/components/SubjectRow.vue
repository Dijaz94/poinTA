<script setup lang="ts">
import type { Subject } from '~/types/subjects'

const props = defineProps<{
  subject: Subject
  index: string
  pinned?: boolean
}>()

const emit = defineEmits<{
  'toggle-pin': [subjectId: string]
}>()

const router = useRouter()

function openSubject() {
  router.push(`/${props.subject.id}`)
}
</script>

<template>
  <article
    class="course-row cursor-pointer py-6 sm:py-8 px-3 sm:px-5 flex flex-col md:flex-row md:items-center justify-between gap-4"
    @click="openSubject"
  >
    <div class="space-y-2 min-w-0">
      <!-- Metadatos superiores: Índice + Semestre + Código + Fijada -->
      <div class="flex flex-wrap items-center gap-2.5 font-mono text-[11px]">
        <span class="text-muted">{{ index }}</span>
        <span class="text-muted">SEM {{ subject.semester }}</span>
        <span
          v-if="subject.code"
          class="course-row-badge px-2 py-0.5 rounded bg-elevated border border-subtle text-accent font-semibold"
        >
          {{ subject.code }}
        </span>
        <span v-if="pinned" class="text-accent font-semibold">
          ★ FIJADA
        </span>
      </div>

      <!-- Título Monumental Display -->
      <h3 class="course-row-title font-display text-2xl sm:text-4xl font-bold text-highlighted tracking-tight leading-tight">
        <NuxtLink
          :to="`/${subject.id}`"
          class="focus:outline-none"
          @click.stop
        >
          {{ subject.name }}
        </NuxtLink>
      </h3>

      <!-- Ayudantes + Contadores técnicos -->
      <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-xs text-secondary">
        <span v-if="subject.users?.length" class="font-medium text-highlighted">
          {{ subject.users.map(u => u.name).join(' · ') }}
        </span>
        <span v-else class="italic text-muted">
          Equipo docente por asignar
        </span>

        <span v-if="subject._count" class="font-mono text-[11px] text-muted">
          {{ subject._count.announcements }} AVISOS · {{ subject._count.materials }} MAT · {{ subject._count.sessions }} HOR
        </span>
      </div>
    </div>

    <!-- Acciones Derecha: Fijar + Entrar -->
    <div class="flex items-center gap-2.5 shrink-0" @click.stop>
      <button
        type="button"
        class="inline-flex items-center justify-center p-2.5 rounded-md border transition-colors cursor-pointer"
        :class="pinned
          ? 'bg-accent-soft border-accent text-accent'
          : 'bg-surface border-subtle text-muted hover:text-highlighted hover:border-strong'"
        :aria-label="pinned ? `Desfijar ${subject.name}` : `Fijar ${subject.name}`"
        :title="pinned ? 'Asignatura fijada' : 'Fijar asignatura'"
        @click.stop.prevent="emit('toggle-pin', subject.id)"
      >
        <UIcon :name="pinned ? 'i-lucide-pin-off' : 'i-lucide-pin'" class="size-4" />
      </button>

      <NuxtLink
        :to="`/${subject.id}`"
        class="inline-flex items-center gap-2 px-4 py-2 rounded-md bg-surface border border-strong font-mono text-xs font-semibold text-highlighted hover:border-accent transition-all"
      >
        <span>ENTRAR</span>
        <span class="course-row-arrow" aria-hidden="true">→</span>
      </NuxtLink>
    </div>
  </article>
</template>
