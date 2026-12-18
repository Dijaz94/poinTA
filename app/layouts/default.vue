<script setup lang="ts">
import { computed } from 'vue'
import type { Subject } from '~/types/subjects'
import type { SlidingPillItem } from '~/components/SlidingPillNav.vue'

const route = useRoute()
const colorMode = useColorMode()

const subjectId = computed(() => {
  const param = route.params.subjectId
  return typeof param === 'string' && param.length > 0 ? param : null
})

// Lee el payload en caché de la asignatura activa sin disparar peticiones duplicadas
const activeSubject = computed<Subject | null>(() => {
  if (!subjectId.value) return null
  const { data } = useNuxtData<Subject>(`subject-${subjectId.value}`)
  if (data.value) return data.value
  const { data: list } = useNuxtData<Subject[]>('subjects-index')
  return list.value?.find(s => s.id === subjectId.value) ?? null
})

const subjectTabs = computed<SlidingPillItem[]>(() => {
  if (!subjectId.value) return []
  return [
    {
      id: 'announcements',
      prefix: '01',
      label: 'Anuncios',
      to: `/${subjectId.value}`,
    },
    {
      id: 'materials',
      prefix: '02',
      label: 'Materiales',
      to: `/${subjectId.value}/materials`,
    },
    {
      id: 'schedule',
      prefix: '03',
      label: 'Horario',
      to: `/${subjectId.value}/schedule`,
    },
  ]
})

const activeTabId = computed(() => {
  if (!subjectId.value) return ''
  if (route.path.startsWith(`/${subjectId.value}/materials`)) return 'materials'
  if (route.path.startsWith(`/${subjectId.value}/schedule`)) return 'schedule'
  return 'announcements'
})

const isDark = computed(() => colorMode.value === 'dark')

const toggleColorMode = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}
</script>

<template>
  <div class="min-h-screen flex flex-col bg-main text-highlighted">
    <!-- Header Global + Contextual Cerámica & Bermellón -->
    <header class="sticky top-0 z-40 w-full border-b border-subtle bg-header backdrop-blur-md">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <!-- Izquierda: Volver + Marca PoinTA + Contexto de Asignatura -->
        <div class="flex items-center gap-2.5 min-w-0">
          <NuxtLink
            v-if="subjectId"
            to="/"
            class="inline-flex items-center justify-center p-2 rounded-md bg-surface hover:bg-elevated border border-subtle text-secondary hover:text-highlighted transition-colors shrink-0"
            aria-label="Volver al directorio de asignaturas"
            title="Volver al directorio"
          >
            <UIcon name="i-lucide-arrow-left" class="size-4" />
          </NuxtLink>

          <NuxtLink to="/" class="inline-flex items-center shrink-0 focus:outline-none">
            <AppLogo :subtitle="subjectId ? '' : 'Archivo de Ayudantías'" />
          </NuxtLink>

          <!-- Breadcrumb contextual solo visible en /[subjectId]/* -->
          <div
            v-if="subjectId && (activeSubject?.code || activeSubject?.name)"
            class="hidden md:flex items-center gap-2 pl-2 ml-1 border-l border-strong min-w-0"
          >
            <span
              v-if="activeSubject?.code"
              class="font-mono text-[11px] px-2 py-0.5 rounded bg-elevated border border-subtle text-accent font-semibold shrink-0"
            >
              {{ activeSubject.code }}
            </span>
            <span
              v-if="activeSubject?.name"
              class="text-xs font-medium text-secondary truncate max-w-[160px] lg:max-w-[220px]"
            >
              {{ activeSubject.name }}
            </span>
          </div>
        </div>

        <!-- Centro (Desktop): Sub-navegación cinética con indicador deslizante -->
        <nav
          v-if="subjectId"
          aria-label="Secciones de asignatura"
          class="hidden md:flex items-center shrink-0"
        >
          <SlidingPillNav
            :items="subjectTabs"
            :active-id="activeTabId"
            aria-label="Secciones de asignatura"
          />
        </nav>

        <!-- Derecha: Toggle Claro/Oscuro + Acceso TA -->
        <div class="flex items-center gap-2 shrink-0">
          <ClientOnly>
            <button
              type="button"
              class="inline-flex items-center justify-center p-2 rounded-md bg-surface hover:bg-elevated border border-subtle text-accent transition-all active:scale-95 cursor-pointer"
              :aria-label="isDark ? 'Cambiar a Cerámica Clara' : 'Cambiar a Cerámica Oscura'"
              :title="isDark ? 'Cambiar a Cerámica Clara' : 'Cambiar a Cerámica Oscura'"
              @click="toggleColorMode"
            >
              <UIcon :name="isDark ? 'i-lucide-sun' : 'i-lucide-moon'" class="size-4" />
            </button>
            <template #fallback>
              <div class="size-9" />
            </template>
          </ClientOnly>

          <NuxtLink
            to="/login"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-md bg-surface hover:bg-elevated border border-strong font-mono text-[11px] font-medium text-highlighted hover:border-accent transition-all active:scale-95"
          >
            <UIcon name="i-lucide-key-round" class="size-3.5 text-accent shrink-0" />
            <span class="hidden sm:inline">ACCESO TA</span>
          </NuxtLink>
        </div>
      </div>

      <!-- Barra móvil secundaria para /[subjectId] -->
      <div
        v-if="subjectId"
        class="md:hidden border-t border-subtle px-4 py-2 bg-surface"
      >
        <SlidingPillNav
          :items="subjectTabs"
          :active-id="activeTabId"
          full-width
          aria-label="Secciones de asignatura (móvil)"
        />
      </div>
    </header>

    <!-- Contenido Principal -->
    <main class="relative z-10 flex-1 flex flex-col">
      <slot />
    </main>

    <!-- Footer Global -->
    <footer class="relative z-10 border-t border-subtle mt-auto">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-5 flex flex-col sm:flex-row items-center justify-between gap-2 font-mono text-[11px] text-muted">
        <div class="flex items-center gap-2">
          <span class="w-1.5 h-1.5 rounded-full bg-accent shrink-0" aria-hidden="true" />
          <span>POINTA // PLATAFORMA DE AYUDANTÍAS UNIVERSITARIAS · EDICIÓN 2026</span>
        </div>
        <div>
          &copy; Desarrollado por <span class="text-highlighted font-medium">Diego Álvarez Aravena</span>
        </div>
      </div>
    </footer>
  </div>
</template>
