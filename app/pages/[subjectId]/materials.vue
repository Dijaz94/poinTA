<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, watch, nextTick } from 'vue'
import type { Material, Unit } from '~/types/materials'
import MaterialCard from '~/components/MaterialCard.vue'

const route = useRoute()
const subjectId = computed(() => route.params.subjectId as string)

const [
  { data: materials, status, error, refresh: refreshMaterials },
  { data: units }
] = await Promise.all([
  useFetch<Material[]>(() => `/api/materials?subjectId=${subjectId.value}`, {
    key: () => `materials-${subjectId.value}`,
  }),
  useFetch<Unit[]>(() => `/api/units?subjectId=${subjectId.value}`, {
    key: () => `units-${subjectId.value}`,
  }),
])

const searchQuery = ref('')
const activeSectionId = ref<string>('')
const mobileTreeOpen = ref(false)

interface SectionGroup {
  id: string
  code: string
  title: string
  parentTitle?: string
  isSubUnit?: boolean
  materials: Material[]
}

const groupedSections = computed<SectionGroup[]>(() => {
  if (!materials.value) return []

  const q = searchQuery.value.trim().toLowerCase()
  const matchesFilter = (m: Material) => {
    if (!q) return true
    return (
      m.title.toLowerCase().includes(q)
      || (m.description && m.description.toLowerCase().includes(q))
    )
  }

  const sections: SectionGroup[] = []
  let rootCounter = 0

  const generalMaterials = materials.value.filter(m => (!m.unitId || !m.unit) && matchesFilter(m))
  if (generalMaterials.length > 0) {
    rootCounter++
    sections.push({
      id: 'general',
      code: String(rootCounter).padStart(2, '0'),
      title: 'Material General',
      materials: generalMaterials,
    })
  }

  if (units.value) {
    const roots = units.value.filter(u => !u.parentId)

    roots.forEach((root) => {
      const rootMaterials = (materials.value?.filter(m => m.unitId === root.id) || []).filter(matchesFilter)
      const subUnits = units.value?.filter(u => u.parentId === root.id) || []
      const hasSubMaterials = subUnits.some(
        sub => (materials.value?.filter(m => m.unitId === sub.id) || []).some(matchesFilter)
      )

      if (rootMaterials.length > 0 || hasSubMaterials) {
        rootCounter++
      }
      const currentRootCode = String(rootCounter).padStart(2, '0')

      if (rootMaterials.length > 0) {
        sections.push({
          id: root.id,
          code: currentRootCode,
          title: root.name,
          materials: rootMaterials,
        })
      }

      let subCounter = 0
      subUnits.forEach((sub) => {
        const subMaterials = (materials.value?.filter(m => m.unitId === sub.id) || []).filter(matchesFilter)
        if (subMaterials.length > 0) {
          subCounter++
          sections.push({
            id: sub.id,
            code: `${currentRootCode}.${subCounter}`,
            title: sub.name,
            parentTitle: root.name,
            isSubUnit: true,
            materials: subMaterials,
          })
        }
      })
    })
  }

  const existingSectionIds = new Set(sections.map(s => s.id))
  const orphanedMaterials = materials.value.filter(
    m => m.unitId && !existingSectionIds.has(m.unitId) && m.unit && matchesFilter(m)
  )
  if (orphanedMaterials.length > 0) {
    rootCounter++
    sections.push({
      id: 'other',
      code: String(rootCounter).padStart(2, '0'),
      title: 'Otros Materiales',
      materials: orphanedMaterials,
    })
  }

  return sections
})

const currentActiveSection = computed(() => {
  return (
    groupedSections.value.find(s => s.id === activeSectionId.value)
    ?? groupedSections.value[0]
    ?? null
  )
})

function scrollToSection(sectionId: string) {
  activeSectionId.value = sectionId
  mobileTreeOpen.value = false
  if (typeof document === 'undefined') return
  const el = document.getElementById(`unit-section-${sectionId}`)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

let observer: IntersectionObserver | null = null

function setupIntersectionObserver() {
  if (typeof window === 'undefined' || typeof IntersectionObserver === 'undefined') return
  observer?.disconnect()

  observer = new IntersectionObserver(
    (entries) => {
      const visible = entries
        .filter(e => e.isIntersecting)
        .sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)
      if (visible.length > 0) {
        const id = visible[0]!.target.getAttribute('data-section-id')
        if (id) activeSectionId.value = id
      }
    },
    {
      rootMargin: '-120px 0px -65% 0px',
      threshold: 0.05,
    }
  )

  groupedSections.value.forEach((sec) => {
    const el = document.getElementById(`unit-section-${sec.id}`)
    if (el) observer?.observe(el)
  })
}

watch(
  groupedSections,
  async (newSections) => {
    if (newSections.length > 0 && !activeSectionId.value) {
      activeSectionId.value = newSections[0]!.id
    }
    await nextTick()
    setupIntersectionObserver()
  },
  { immediate: true }
)

onMounted(() => {
  setupIntersectionObserver()
})

onBeforeUnmount(() => {
  observer?.disconnect()
})

function formatCardIndex(sectionCode: string, idx: number): string {
  return `${sectionCode}-${String(idx + 1).padStart(2, '0')}`
}
</script>

<template>
  <div class="space-y-6">
    <!-- Cabecera Protagonista de Sección + Buscador -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 pb-4 border-b border-strong">
      <div class="space-y-1">
        <div class="font-mono text-[11px] text-accent uppercase tracking-widest">
          02 // REPOSITORIO POR UNIDADES
        </div>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-highlighted tracking-tight">
          Material de <span class="text-accent">estudio</span>.
        </h2>
        <p class="text-sm text-secondary">
          Guías, código fuente y recursos organizados por unidad.
        </p>
      </div>

      <!-- Buscador Local de Materiales -->
      <div v-if="materials && materials.length > 0" class="w-full sm:w-64 shrink-0">
        <label for="material-filter-input" class="sr-only">Filtrar materiales por título o descripción</label>
        <div class="flex items-center gap-2 px-3 py-2 rounded-md bg-surface border border-strong focus-within:border-accent transition-colors">
          <UIcon name="i-lucide-search" class="size-4 text-muted shrink-0 pointer-events-none" />
          <input
            id="material-filter-input"
            v-model="searchQuery"
            type="text"
            role="searchbox"
            inputmode="search"
            autocomplete="off"
            spellcheck="false"
            placeholder="Filtrar guías o recursos..."
            class="w-full min-w-0 bg-transparent text-xs text-highlighted placeholder:text-muted focus:outline-none"
          >
          <button
            v-if="searchQuery"
            type="button"
            class="inline-flex items-center justify-center size-5 rounded text-muted hover:text-highlighted hover:bg-elevated cursor-pointer shrink-0"
            aria-label="Limpiar filtro"
            @mousedown.prevent
            @click="searchQuery = ''"
          >
            <UIcon name="i-lucide-x" class="size-3.5" />
          </button>
        </div>
      </div>
    </div>

    <!-- Error -->
    <UAlert
      v-if="error"
      color="error"
      variant="soft"
      icon="i-lucide-triangle-alert"
      title="No se pudieron cargar los materiales."
    >
      <template #description>
        <div class="flex items-center justify-between gap-4">
          <span>Ocurrió un error al consultar el archivo de la asignatura.</span>
          <UButton color="neutral" variant="soft" size="sm" @click="() => refreshMaterials()">Reintentar</UButton>
        </div>
      </template>
    </UAlert>

    <!-- Cargando -->
    <div v-else-if="status === 'pending'" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <USkeleton v-for="i in 3" :key="i" class="h-36 w-full rounded-lg" />
    </div>

    <!-- Vacío -->
    <div
      v-else-if="materials?.length === 0"
      class="text-center py-14 px-4 rounded-lg border border-dashed border-strong bg-surface/50"
    >
      <UIcon name="i-lucide-folder-open" class="size-8 text-muted mb-3 mx-auto" />
      <h3 class="font-display text-xl font-bold text-highlighted mb-1">Repositorio vacío</h3>
      <p class="text-sm text-secondary">Aún no se han cargado guías o materiales para esta asignatura.</p>
    </div>

    <div
      v-else-if="groupedSections.length === 0"
      class="text-center py-12 px-4 rounded-lg border border-dashed border-strong bg-surface/50"
    >
      <p class="font-mono text-xs text-muted">No se encontraron materiales que coincidan con «{{ searchQuery }}».</p>
    </div>

    <!-- Grid de 2 Columnas: Índice de Unidades (Izquierda) + Tarjetas de Recursos (Derecha) -->
    <div v-else class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Selector Superior Colapsable en Móvil (< lg) -->
      <div class="lg:hidden">
        <button
          type="button"
          class="w-full min-h-[46px] px-3.5 py-2.5 rounded-lg border border-strong bg-surface flex items-center justify-between gap-2 text-left cursor-pointer"
          :aria-expanded="mobileTreeOpen"
          aria-controls="mobile-unit-tree"
          @click="mobileTreeOpen = !mobileTreeOpen"
        >
          <div class="flex items-center gap-2 min-w-0">
            <span class="font-mono text-[11px] font-semibold px-2 py-0.5 rounded bg-accent shrink-0">
              {{ currentActiveSection?.code ?? '01' }}
            </span>
            <span class="text-[10px] font-mono text-muted uppercase shrink-0">UNIDAD:</span>
            <span class="text-sm font-display font-bold text-highlighted truncate">
              {{ currentActiveSection?.title ?? 'Seleccionar unidad' }}
            </span>
          </div>
          <UIcon
            :name="mobileTreeOpen ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'"
            class="size-4 text-muted shrink-0"
          />
        </button>

        <!-- Árbol Desplegable en Móvil -->
        <nav
          v-if="mobileTreeOpen"
          id="mobile-unit-tree"
          aria-label="Índice de unidades (móvil)"
          class="mt-2 p-2.5 swiss-card space-y-1"
        >
          <button
            v-for="sec in groupedSections"
            :key="`mob-nav-${sec.id}`"
            type="button"
            class="w-full flex items-center justify-between gap-2 px-3 py-2 rounded-md text-left transition-all cursor-pointer"
            :class="[
              sec.isSubUnit ? 'pl-6' : '',
              activeSectionId === sec.id
                ? 'bg-accent font-semibold'
                : 'hover:bg-elevated text-secondary hover:text-highlighted',
            ]"
            @click="scrollToSection(sec.id)"
          >
            <span class="flex items-center gap-2 min-w-0 text-xs truncate">
              <span class="font-mono text-[10px]" :class="activeSectionId === sec.id ? 'opacity-90' : 'text-muted'">{{ sec.code }}</span>
              <span class="truncate">{{ sec.title }}</span>
            </span>
            <span
              class="font-mono text-[10px] px-1.5 py-0.5 rounded shrink-0"
              :class="activeSectionId === sec.id ? 'bg-black/20' : 'bg-elevated text-muted'"
            >
              {{ sec.materials.length }}
            </span>
          </button>
        </nav>
      </div>

      <!-- Sidebar Desktop: Índice de Unidades -->
      <aside
        aria-label="Índice de unidades"
        class="hidden lg:block lg:col-span-3 swiss-card rounded-lg p-4 space-y-3 lg:sticky lg:top-24"
      >
        <div class="flex items-center justify-between pb-2 border-b border-subtle font-mono text-[10px]">
          <span class="text-muted uppercase tracking-wider">ÍNDICE DE UNIDADES</span>
          <span class="text-accent font-semibold">{{ groupedSections.length }} SEC</span>
        </div>

        <nav class="space-y-1">
          <button
            v-for="sec in groupedSections"
            :key="`desk-nav-${sec.id}`"
            type="button"
            class="w-full flex items-center justify-between gap-2 px-3 py-2 rounded-md text-left transition-all cursor-pointer"
            :class="[
              sec.isSubUnit ? 'pl-6' : '',
              activeSectionId === sec.id
                ? 'bg-accent font-semibold'
                : 'hover:bg-elevated text-secondary hover:text-highlighted',
            ]"
            @click="scrollToSection(sec.id)"
          >
            <span class="flex items-center gap-2 min-w-0 text-xs truncate">
              <span class="font-mono text-[10px] shrink-0" :class="activeSectionId === sec.id ? 'opacity-90' : 'text-muted'">{{ sec.code }}</span>
              <span class="truncate">{{ sec.title }}</span>
            </span>
            <span
              class="font-mono text-[10px] px-1.5 py-0.5 rounded shrink-0"
              :class="activeSectionId === sec.id ? 'bg-black/20' : 'bg-elevated text-muted'"
            >
              {{ sec.materials.length }}
            </span>
          </button>
        </nav>
      </aside>

      <!-- Contenido de las Unidades -->
      <div class="lg:col-span-9 space-y-10 min-w-0">
        <section
          v-for="section in groupedSections"
          :id="`unit-section-${section.id}`"
          :key="section.id"
          :data-section-id="section.id"
          class="scroll-mt-24 space-y-5"
        >
          <!-- Encabezado de Unidad -->
          <div class="flex items-center justify-between gap-3 pb-2 border-b border-strong">
            <div class="flex items-center gap-3 min-w-0">
              <span class="font-mono text-xs px-2 py-0.5 rounded bg-accent font-semibold shrink-0">
                {{ section.code }}
              </span>
              <div class="min-w-0">
                <div v-if="section.parentTitle" class="font-mono text-[10px] text-muted uppercase truncate">
                  {{ section.parentTitle }} // SUB-UNIDAD
                </div>
                <h3 class="font-display text-xl font-bold text-highlighted truncate">
                  {{ section.title }}
                </h3>
              </div>
            </div>

            <span class="font-mono text-[11px] text-muted shrink-0">
              {{ String(section.materials.length).padStart(2, '0') }} {{ section.materials.length === 1 ? 'ARCHIVO' : 'ARCHIVOS' }}
            </span>
          </div>

          <!-- Grilla de Tarjetas Suizas de Material -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <MaterialCard
              v-for="(material, mIdx) in section.materials"
              :key="material.id"
              :material="material"
              :index="formatCardIndex(section.code, mIdx)"
            />
          </div>
        </section>
      </div>
    </div>
  </div>
</template>
