<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import type { Subject } from '~/types/subjects'
import type { SlidingPillItem } from '~/components/SlidingPillNav.vue'
import { usePinnedSubjects } from '~/composables/usePinnedSubjects'

const { data: subjects, status, error, refresh } = await useFetch<Subject[]>('/api/subjects', {
  key: 'subjects-index',
  getCachedData: (key, nuxtApp) => {
    return nuxtApp.payload.data[key] ?? nuxtApp.static.data[key]
  },
})

const searchQuery = ref('')
const selectedPrefix = ref<string>('ALL')
const searchInputRef = ref<HTMLInputElement | null>(null)

const { pinnedIds, isPinned, togglePin } = usePinnedSubjects()

function extractPrefix(code?: string | null): string | null {
  if (!code) return null
  const match = code.trim().match(/^([A-Za-zÁÉÍÓÚÑáéíóúñ]{2,6})/)
  return match?.[1] ? match[1].toUpperCase() : null
}

const codePrefixes = computed<string[]>(() => {
  if (!subjects.value) return []
  const set = new Set<string>()
  for (const s of subjects.value) {
    const prefix = extractPrefix(s.code)
    if (prefix) set.add(prefix)
  }
  return Array.from(set).sort()
})

const siglaPillItems = computed<SlidingPillItem[]>(() => [
  { id: 'ALL', label: 'TODOS' },
  ...codePrefixes.value.map(prefix => ({ id: prefix, label: prefix })),
])

const pinnedSubjects = computed<Subject[]>(() => {
  if (!subjects.value || pinnedIds.value.length === 0) return []
  return subjects.value.filter(s => pinnedIds.value.includes(s.id))
})

const filteredSubjects = computed<Subject[]>(() => {
  if (!subjects.value) return []
  const q = searchQuery.value.trim().toLowerCase()
  const prefix = selectedPrefix.value

  return subjects.value.filter((subject) => {
    if (prefix !== 'ALL' && extractPrefix(subject.code) !== prefix) {
      return false
    }
    if (!q) return true

    return (
      subject.name.toLowerCase().includes(q)
      || subject.code?.toLowerCase().includes(q)
      || subject.semester?.toLowerCase().includes(q)
      || subject.users?.some(u => u.name.toLowerCase().includes(q))
    )
  })
})

function resetFilters() {
  searchQuery.value = ''
  selectedPrefix.value = 'ALL'
}

function handleSearchEnter() {
  const firstMatch = filteredSubjects.value[0]
  if (firstMatch && (searchQuery.value.trim() !== '' || filteredSubjects.value.length === 1)) {
    navigateTo(`/${firstMatch.id}`)
  }
}

function focusSearch() {
  searchInputRef.value?.focus()
  searchInputRef.value?.select()
}

const handleGlobalKeydown = (e: KeyboardEvent) => {
  if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
    e.preventDefault()
    focusSearch()
  } else if (e.key === 'Escape' && document.activeElement === searchInputRef.value) {
    if (searchQuery.value) {
      searchQuery.value = ''
    } else {
      searchInputRef.value?.blur()
    }
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleGlobalKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleGlobalKeydown)
})

function formatIndex(idx: number): string {
  return String(idx + 1).padStart(2, '0')
}
</script>

<template>
  <div class="flex-1 w-full max-w-6xl mx-auto px-4 sm:px-6 py-8 sm:py-12 space-y-10 sm:space-y-12">
    <!-- Franja de Telemetría Superior -->
    <div class="flex flex-wrap items-center justify-between gap-2 py-2.5 border-y border-strong font-mono text-[11px] text-secondary uppercase tracking-wider">
      <div class="flex items-center gap-2.5">
        <span class="w-2 h-2 rounded-full bg-accent shrink-0" aria-hidden="true" />
        <span class="text-highlighted font-semibold">00 // DIRECTORIO ACADÉMICO</span>
      </div>
      <div v-if="subjects" class="text-highlighted font-medium">
        {{ String(subjects.length).padStart(2, '0') }} ASIGNATURAS ACTIVAS
      </div>
    </div>

    <!-- Hero Editorial Brutalista Tech -->
    <section class="space-y-5">
      <h1 class="editorial-title font-display font-bold text-highlighted uppercase">
        Archivo y coordinación<br>
        de <span class="text-accent">ayudantías</span> informáticas.
      </h1>
      <p class="text-base sm:text-lg text-secondary max-w-2xl leading-relaxed">
        Consulta guías de estudio, horarios de ayudantías, salas y votaciones activas de tus asignaturas.
      </p>
    </section>

    <!-- Barra de Búsqueda + Filtro de Sigla con Pills Deslizantes -->
    <div class="flex flex-col md:flex-row items-stretch md:items-center gap-3 p-2 rounded-lg bg-surface border border-strong focus-within:border-accent transition-colors">
      <div
        class="flex-1 flex items-center gap-3 px-3 py-1.5 cursor-text min-w-0"
        @click="focusSearch"
      >
        <label for="subject-catalog-search" class="sr-only">
          Buscar por nombre, código o ayudante de asignatura
        </label>
        <UIcon name="i-lucide-search" class="size-4 text-muted shrink-0 pointer-events-none" />
        <input
          id="subject-catalog-search"
          ref="searchInputRef"
          v-model="searchQuery"
          type="text"
          role="searchbox"
          inputmode="search"
          autocomplete="off"
          spellcheck="false"
          placeholder="Filtrar por asignatura, sigla o ayudante..."
          class="w-full min-w-0 bg-transparent text-sm text-highlighted placeholder:text-muted focus:outline-none"
          @keydown.enter.prevent="handleSearchEnter"
        >
        <button
          v-if="searchQuery !== ''"
          type="button"
          class="inline-flex items-center justify-center size-7 rounded text-muted hover:text-highlighted hover:bg-elevated transition-colors cursor-pointer shrink-0"
          aria-label="Limpiar búsqueda"
          @mousedown.prevent
          @click.stop="searchQuery = ''; searchInputRef?.focus()"
        >
          <UIcon name="i-lucide-x" class="size-3.5" />
        </button>
        <kbd
          class="hidden sm:inline-block font-mono text-[10px] px-2 py-1 rounded bg-elevated border border-subtle text-muted shrink-0 select-none"
          title="Atajo de teclado: Ctrl+K o ⌘K"
        >
          ctrl + K
        </kbd>
      </div>

      <div
        v-if="codePrefixes.length > 0"
        class="flex items-center justify-between md:justify-end gap-2.5 px-3 py-1.5 border-t md:border-t-0 md:border-l border-subtle overflow-x-auto shrink-0"
      >
        <span class="font-mono text-[10px] text-muted uppercase tracking-wider shrink-0">
          SIGLA:
        </span>
        <SlidingPillNav
          :items="siglaPillItems"
          :active-id="selectedPrefix"
          size="sm"
          aria-label="Filtrar por sigla de asignatura"
          @select="(id) => selectedPrefix = id"
        />
      </div>
    </div>

    <!-- Banda de Asignaturas Fijadas (Píldoras de Acceso Rápido) -->
    <section
      v-if="pinnedSubjects.length > 0"
      class="swiss-card p-4 sm:p-5 space-y-3"
    >
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <UIcon name="i-lucide-pin" class="size-3.5 text-accent" />
          <h2 class="font-mono text-[11px] font-semibold uppercase tracking-wider text-highlighted">
            ASIGNATURAS FIJADAS ({{ String(pinnedSubjects.length).padStart(2, '0') }})
          </h2>
        </div>
        <span class="font-mono text-[10px] text-muted uppercase hidden sm:inline">
          ACCESO RÁPIDO
        </span>
      </div>

      <div class="flex flex-wrap items-center gap-2.5">
        <SubjectPill
          v-for="pinned in pinnedSubjects"
          :key="`pill-${pinned.id}`"
          :subject="pinned"
          @unpin="togglePin"
        />
      </div>
    </section>

    <!-- Índice General de Asignaturas -->
    <section class="space-y-4">
      <div class="flex flex-wrap items-end justify-between gap-2 pb-1">
        <div>
          <div class="font-mono text-[10px] text-accent uppercase tracking-widest">
            ÍNDICE GENERAL // ARCHIVO DE CURSOS
          </div>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-highlighted tracking-tight mt-0.5">
            {{ (searchQuery || selectedPrefix !== 'ALL') ? 'Resultados filtrados' : 'Asignaturas disponibles' }}
          </h2>
        </div>
        <div v-if="subjects" class="font-mono text-[11px] text-muted">
          MOSTRANDO {{ String(filteredSubjects.length).padStart(2, '0') }} DE {{ String(subjects.length).padStart(2, '0') }} REGISTROS
        </div>
      </div>

      <!-- Estado de Carga -->
      <div v-if="status === 'pending'" class="space-y-3 pt-2">
        <USkeleton v-for="i in 4" :key="i" class="h-28 w-full rounded-lg" />
      </div>

      <!-- Estado de Error -->
      <UAlert
        v-else-if="error"
        color="error"
        variant="soft"
        icon="i-lucide-triangle-alert"
        title="No se pudieron cargar las asignaturas."
        class="max-w-2xl mx-auto"
      >
        <template #description>
          <div class="flex items-center justify-between gap-4">
            <span>Ocurrió un error al consultar el catálogo.</span>
            <UButton color="neutral" variant="soft" size="sm" @click="() => refresh()">Reintentar</UButton>
          </div>
        </template>
      </UAlert>

      <!-- Catálogo Vacío -->
      <div
        v-else-if="subjects?.length === 0"
        class="py-14 px-4 text-center border-y border-strong"
      >
        <UIcon name="i-lucide-book-open" class="size-8 text-muted mb-3 mx-auto" />
        <p class="font-display text-xl font-bold text-highlighted mb-1">Sin asignaturas registradas</p>
        <p class="text-sm text-secondary">Aún no se han publicado asignaturas.</p>
      </div>

      <!-- Sin Coincidencias de Búsqueda -->
      <div
        v-else-if="filteredSubjects.length === 0"
        class="py-12 px-4 text-center border-y border-strong space-y-3"
      >
        <p class="font-mono text-xs text-muted">
          No se encontraron asignaturas para el filtro actual.
        </p>
        <button
          type="button"
          class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-md bg-surface border border-strong font-mono text-xs font-semibold text-highlighted hover:border-accent hover:text-accent transition-colors cursor-pointer"
          @click="resetFilters"
        >
          RESTABLECER CATÁLOGO
        </button>
      </div>

      <!-- Lista Editorial Cinética de Asignaturas -->
      <div v-else class="w-full">
        <SubjectRow
          v-for="(subject, idx) in filteredSubjects"
          :key="subject.id"
          :subject="subject"
          :index="formatIndex(idx)"
          :pinned="isPinned(subject.id)"
          @toggle-pin="togglePin"
        />
      </div>
    </section>
  </div>
</template>
