<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Session } from '~/types/sessions'
import type { Subject } from '~/types/subjects'
import { DAYS } from '~/utils/days'
import { getCurrentDayEnum } from '~/utils/calendar'
import SessionCard from '~/components/SessionCard.vue'

const props = defineProps<{
  subject?: Subject | null
}>()

const route = useRoute()
const subjectId = computed(() => route.params.subjectId as string)

const { data: sessions, status, error, refresh } = await useFetch<Session[]>(
  () => `/api/schedule?subjectId=${subjectId.value}`,
  {
    key: () => `schedule-${subjectId.value}`,
  }
)

const todayEnum = getCurrentDayEnum()
const activeMobileDay = ref<string>(todayEnum)

const SHORT_LABELS: Record<string, string> = {
  MONDAY: 'LUN',
  TUESDAY: 'MAR',
  WEDNESDAY: 'MIÉ',
  THURSDAY: 'JUE',
  FRIDAY: 'VIE',
  SATURDAY: 'SÁB',
  SUNDAY: 'DOM',
}

const columns = computed<Record<string, Session[]>>(() => {
  const map: Record<string, Session[]> = {}
  for (const d of DAYS) map[d.value] = []
  for (const s of (sessions.value ?? [])) {
    if (s.isRecurring && s.dayOfWeek && map[s.dayOfWeek]) {
      map[s.dayOfWeek]!.push(s)
    }
  }
  for (const k of Object.keys(map)) {
    map[k]!.sort((a, b) => a.startTime.localeCompare(b.startTime))
  }
  return map
})

const extraordinarySessions = computed(() =>
  (sessions.value ?? []).filter(s => !s.isRecurring)
)

const weekendEmpty = computed(() => {
  return (
    (columns.value.SATURDAY?.length ?? 0) === 0
    && (columns.value.SUNDAY?.length ?? 0) === 0
  )
})

const isTodayWeekend = computed(() => {
  return todayEnum === 'SATURDAY' || todayEnum === 'SUNDAY'
})

const desktopColumns = computed(() => {
  const weekdays = DAYS.slice(0, 5).map(d => ({
    key: d.value,
    label: d.label.toUpperCase(),
    shortLabel: SHORT_LABELS[d.value] ?? d.label,
    isToday: d.value === todayEnum,
    isCollapsedWeekend: false,
    sessions: columns.value[d.value] ?? [],
  }))

  if (weekendEmpty.value && !isTodayWeekend.value) {
    return [
      ...weekdays,
      {
        key: 'WEEKEND_COLLAPSED',
        label: 'SÁB / DOM',
        shortLabel: 'FIN DE SEMANA',
        isToday: false,
        isCollapsedWeekend: true,
        sessions: [] as Session[],
      },
    ]
  }

  const weekend = DAYS.slice(5).map(d => ({
    key: d.value,
    label: d.label.toUpperCase(),
    shortLabel: SHORT_LABELS[d.value] ?? d.label,
    isToday: d.value === todayEnum,
    isCollapsedWeekend: false,
    sessions: columns.value[d.value] ?? [],
  }))

  return [...weekdays, ...weekend]
})

const desktopGridStyle = computed(() => {
  const template = desktopColumns.value
    .map((col) => {
      if (col.isToday) return 'minmax(200px, 1.55fr)'
      if (col.isCollapsedWeekend) return 'minmax(110px, 0.7fr)'
      return 'minmax(140px, 1fr)'
    })
    .join(' ')
  return {
    gridTemplateColumns: template,
  }
})

const activeMobileDayObj = computed(() => {
  return DAYS.find(d => d.value === activeMobileDay.value) ?? DAYS[0]
})

const activeMobileSessions = computed(() => {
  return columns.value[activeMobileDay.value] ?? []
})

function stepMobileDay(delta: number) {
  const idx = DAYS.findIndex(d => d.value === activeMobileDay.value)
  if (idx === -1) return
  const nextIdx = (idx + delta + DAYS.length) % DAYS.length
  activeMobileDay.value = DAYS[nextIdx]!.value
}

const touchStartX = ref(0)
const touchStartY = ref(0)

function onTouchStart(e: TouchEvent) {
  const t = e.changedTouches[0]
  if (!t) return
  touchStartX.value = t.clientX
  touchStartY.value = t.clientY
}

function onTouchEnd(e: TouchEvent) {
  const t = e.changedTouches[0]
  if (!t) return
  const dx = t.clientX - touchStartX.value
  const dy = t.clientY - touchStartY.value
  if (Math.abs(dx) > 45 && Math.abs(dx) > Math.abs(dy) * 1.2) {
    if (dx < 0) {
      stepMobileDay(1)
    } else {
      stepMobileDay(-1)
    }
  }
}

function formatIndex(idx: number): string {
  return String(idx + 1).padStart(2, '0')
}
</script>

<template>
  <div class="space-y-8">
    <!-- Cabecera Protagonista de Sección + Leyenda -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 pb-4 border-b border-strong">
      <div class="space-y-1">
        <div class="font-mono text-[11px] text-accent uppercase tracking-widest">
          03 // CRONOGRAMA DE SESIONES
        </div>
        <h2 class="font-display text-3xl sm:text-4xl font-bold text-highlighted tracking-tight">
          Cinta <span class="text-accent">horaria</span> semanal.
        </h2>
        <p class="text-sm text-secondary">
          Bloques regulares de ayudantía y exportación directa a tu calendario.
        </p>
      </div>

      <div class="font-mono text-[10px] text-muted flex items-center gap-2 shrink-0">
        <span class="w-2 h-2 rounded-full bg-accent shrink-0" aria-hidden="true" />
        <span>DÍA ACTUAL EXPANDIDO · EXPORTACIÓN .ICS / GCAL</span>
      </div>
    </div>

    <!-- Error -->
    <UAlert
      v-if="error"
      color="error"
      variant="soft"
      icon="i-lucide-triangle-alert"
      title="No se pudo cargar el horario."
    >
      <template #description>
        <div class="flex items-center justify-between gap-4">
          <span>Ocurrió un error al consultar los bloques horarios.</span>
          <UButton color="neutral" variant="soft" size="sm" @click="() => refresh()">Reintentar</UButton>
        </div>
      </template>
    </UAlert>

    <!-- Skeleton -->
    <div v-else-if="status === 'pending'" class="grid grid-cols-1 lg:grid-cols-6 gap-3">
      <USkeleton v-for="d in 6" :key="d" class="h-48 w-full rounded-lg" />
    </div>

    <template v-else>
      <!-- VISTA MÓVIL (< lg): Un Solo Día con Swipe Horizontal -->
      <div class="lg:hidden space-y-3">
        <div
          role="tablist"
          aria-label="Seleccionar día de la semana"
          class="grid grid-cols-7 gap-1 p-1 rounded-lg border border-strong bg-surface"
        >
          <button
            v-for="d in DAYS"
            :key="`mob-tab-${d.value}`"
            type="button"
            role="tab"
            :aria-selected="activeMobileDay === d.value"
            class="relative flex flex-col items-center justify-center min-h-[48px] rounded-md font-mono text-[11px] transition-colors cursor-pointer"
            :class="activeMobileDay === d.value
              ? 'bg-accent font-semibold'
              : (d.value === todayEnum
                ? 'bg-accent-soft text-accent font-semibold'
                : 'text-secondary hover:text-highlighted')"
            @click="activeMobileDay = d.value"
          >
            <span>{{ SHORT_LABELS[d.value] }}</span>
            <span
              v-if="(columns[d.value]?.length ?? 0) > 0"
              class="mt-1 size-1.5 rounded-full"
              :class="activeMobileDay === d.value ? 'bg-[var(--accent-fg)]' : 'bg-accent'"
              aria-hidden="true"
            />
          </button>
        </div>

        <div
          class="rounded-lg border border-strong bg-surface overflow-hidden"
          @touchstart.passive="onTouchStart"
          @touchend.passive="onTouchEnd"
        >
          <div class="px-4 py-3 border-b border-subtle bg-elevated/60 flex items-center justify-between gap-2">
            <button
              type="button"
              class="inline-flex items-center justify-center min-w-[40px] min-h-[40px] -ml-1 rounded-md text-secondary hover:text-highlighted hover:bg-surface transition-colors cursor-pointer"
              aria-label="Día anterior"
              @click="stepMobileDay(-1)"
            >
              <UIcon name="i-lucide-chevron-left" class="size-4" />
            </button>

            <div class="text-center">
              <div class="flex items-center justify-center gap-2">
                <h3 class="font-display text-lg font-bold text-highlighted">
                  {{ activeMobileDayObj.label }}
                </h3>
                <span
                  v-if="activeMobileDayObj.value === todayEnum"
                  class="font-mono text-[10px] font-bold px-1.5 py-0.5 rounded bg-accent"
                >
                  HOY
                </span>
              </div>
              <p class="font-mono text-[10px] text-muted uppercase">
                DESLIZA PARA CAMBIAR DE DÍA
              </p>
            </div>

            <button
              type="button"
              class="inline-flex items-center justify-center min-w-[40px] min-h-[40px] -mr-1 rounded-md text-secondary hover:text-highlighted hover:bg-surface transition-colors cursor-pointer"
              aria-label="Día siguiente"
              @click="stepMobileDay(1)"
            >
              <UIcon name="i-lucide-chevron-right" class="size-4" />
            </button>
          </div>

          <div class="p-4 space-y-3 min-h-[180px] flex flex-col justify-center">
            <template v-if="activeMobileSessions.length > 0">
              <SessionCard
                v-for="session in activeMobileSessions"
                :key="session.id"
                :session="session"
                :subject-name="props.subject?.name"
                variant="kanban"
              />
            </template>

            <div v-else class="text-center py-8">
              <p class="font-mono text-xs text-muted uppercase">
                SIN BLOQUES REGISTRADOS PARA {{ activeMobileDayObj.label.toUpperCase() }}
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- VISTA DESKTOP (>= lg): Cinta Horaria Semanal -->
      <div
        class="hidden lg:grid items-stretch border border-strong bg-surface divide-x divide-[var(--border-strong)] rounded-lg overflow-hidden"
        :style="desktopGridStyle"
      >
        <div
          v-for="col in desktopColumns"
          :key="col.key"
          class="p-4 flex flex-col min-h-[210px] min-w-0"
          :class="col.isToday ? 'bg-accent-soft' : ''"
        >
          <div class="flex items-center justify-between pb-3 mb-3 border-b border-subtle font-mono text-[10px] gap-1.5">
            <span class="font-semibold truncate" :class="col.isToday ? 'text-accent' : 'text-highlighted'">
              {{ col.label }}
            </span>
            <span v-if="col.isToday" class="px-1.5 py-0.5 rounded bg-accent font-bold shrink-0">
              HOY
            </span>
            <span v-else-if="col.sessions.length > 0" class="text-muted shrink-0">
              {{ String(col.sessions.length).padStart(2, '0') }}
            </span>
          </div>

          <div class="flex-1 flex flex-col gap-2.5 min-w-0">
            <template v-if="col.isCollapsedWeekend">
              <div class="flex-1 flex items-center justify-center font-mono text-[10px] text-muted text-center tracking-wider">
                FIN DE SEMANA<br>LIBRE
              </div>
            </template>

            <template v-else-if="col.sessions.length > 0">
              <SessionCard
                v-for="session in col.sessions"
                :key="session.id"
                :session="session"
                :subject-name="props.subject?.name"
                variant="kanban"
              />
            </template>

            <div v-else class="flex-1 flex items-center justify-center font-mono text-xs text-muted select-none">
              —
            </div>
          </div>
        </div>
      </div>

      <!-- Sesiones Extraordinarias -->
      <section class="space-y-4">
        <div class="flex items-center justify-between pb-2 border-b border-strong">
          <div class="flex items-center gap-2.5">
            <span class="w-2 h-2 rounded-full bg-accent shrink-0" aria-hidden="true" />
            <h3 class="font-display text-xl font-bold text-highlighted">
              Sesiones <span class="text-accent">extraordinarias</span>
            </h3>
          </div>
          <span class="font-mono text-[11px] text-muted">
            {{ String(extraordinarySessions.length).padStart(2, '0') }} PROGRAMADAS
          </span>
        </div>

        <div
          v-if="extraordinarySessions.length === 0"
          class="text-center py-10 px-4 rounded-lg border border-dashed border-strong bg-surface/40"
        >
          <p class="font-mono text-xs text-muted uppercase">
            NO HAY SESIONES EXTRAORDINARIAS REGISTRADAS EN ESTE MOMENTO
          </p>
        </div>

        <div v-else class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <SessionCard
            v-for="(session, idx) in extraordinarySessions"
            :key="session.id"
            :session="session"
            :subject-name="props.subject?.name"
            :index="formatIndex(idx)"
            variant="extraordinary"
          />
        </div>
      </section>
    </template>
  </div>
</template>
