<script setup lang="ts">
import { computed } from 'vue'
import type { Subject } from '~/types/subjects'
import type { SlidingPillItem } from '~/components/SlidingPillNav.vue'

const supabase = useSupabaseClient()
const user = useSupabaseUser()
const route = useRoute()
const colorMode = useColorMode()
const { data: me } = await useMe()

const isAdmin = computed(() => me.value?.role === 'ADMIN')

const subjectId = computed(() => {
  const param = route.params.subjectId
  return typeof param === 'string' && param.length > 0 ? param : null
})

const activeSubject = computed<Subject | null>(() => {
  if (!subjectId.value) return null
  const { data } = useNuxtData<Subject>(`subject-${subjectId.value}`)
  return data.value ?? null
})

const adminSubjectTabs = computed<SlidingPillItem[]>(() => {
  if (!subjectId.value) return []
  return [
    {
      id: 'announcements',
      prefix: '01',
      label: 'Anuncios',
      to: `/admin/${subjectId.value}/announcements`,
    },
    {
      id: 'materials',
      prefix: '02',
      label: 'Materiales',
      to: `/admin/${subjectId.value}/materials`,
    },
    {
      id: 'schedule',
      prefix: '03',
      label: 'Horario',
      to: `/admin/${subjectId.value}/schedule`,
    },
  ]
})

const activeAdminTabId = computed(() => {
  if (!subjectId.value) return ''
  if (route.path.startsWith(`/admin/${subjectId.value}/materials`)) return 'materials'
  if (route.path.startsWith(`/admin/${subjectId.value}/schedule`)) return 'schedule'
  return 'announcements'
})

const isDark = computed(() => colorMode.value === 'dark')
const toggleColorMode = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}

const handleLogout = async () => {
  await supabase.auth.signOut()
  await navigateTo('/login')
}
</script>

<template>
  <div class="min-h-screen flex flex-col bg-main text-highlighted">
    <!-- Cabecera Unificada Admin -->
    <header class="sticky top-0 z-40 w-full border-b border-subtle bg-header backdrop-blur-md">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <div class="flex items-center gap-2.5 min-w-0">
          <NuxtLink
            v-if="subjectId"
            to="/admin"
            class="inline-flex items-center justify-center p-2 rounded-md bg-surface hover:bg-elevated border border-subtle text-secondary hover:text-highlighted transition-colors shrink-0"
            aria-label="Volver al panel de asignaturas"
            title="Volver al panel"
          >
            <UIcon name="i-lucide-arrow-left" class="size-4" />
          </NuxtLink>

          <NuxtLink to="/admin" class="inline-flex items-center shrink-0 focus:outline-none">
            <AppLogo :subtitle="subjectId ? '' : 'Portal de Ayudantes'" />
          </NuxtLink>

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
              class="text-xs font-medium text-secondary truncate max-w-[140px] lg:max-w-[200px]"
            >
              {{ activeSubject.name }}
            </span>
          </div>
        </div>

        <!-- Pestañas de Asignatura en Admin (Desktop) -->
        <nav
          v-if="subjectId"
          aria-label="Gestión de asignatura"
          class="hidden md:flex items-center shrink-0"
        >
          <SlidingPillNav
            :items="adminSubjectTabs"
            :active-id="activeAdminTabId"
            aria-label="Gestión de asignatura"
          />
        </nav>

        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
          <UButton
            v-if="subjectId"
            :to="`/${subjectId}`"
            color="secondary"
            variant="soft"
            size="sm"
            icon="i-lucide-eye"
            label="Vista pública"
            class="hidden lg:inline-flex"
          />

          <ClientOnly>
            <button
              type="button"
              class="inline-flex items-center justify-center p-2 rounded-md bg-surface hover:bg-elevated border border-subtle text-accent transition-all active:scale-95 cursor-pointer"
              :aria-label="isDark ? 'Cambiar a Cerámica Clara' : 'Cambiar a Cerámica Oscura'"
              @click="toggleColorMode"
            >
              <UIcon :name="isDark ? 'i-lucide-sun' : 'i-lucide-moon'" class="size-4" />
            </button>
            <template #fallback>
              <div class="size-9" />
            </template>
          </ClientOnly>

          <UButton
            v-if="isAdmin"
            to="/admin/users"
            color="neutral"
            variant="ghost"
            icon="i-lucide-users"
            label="Usuarios"
            size="sm"
          />

          <span v-if="user?.email" class="font-mono text-[11px] text-muted hidden xl:inline px-1">
            {{ user.email }}
          </span>

          <UButton
            color="neutral"
            variant="ghost"
            icon="i-lucide-log-out"
            label="Salir"
            size="sm"
            @click="handleLogout"
          />
        </div>
      </div>

      <!-- Fila Móvil Admin (< md) -->
      <div
        v-if="subjectId"
        class="md:hidden border-t border-subtle px-4 py-2 bg-surface"
      >
        <SlidingPillNav
          :items="adminSubjectTabs"
          :active-id="activeAdminTabId"
          full-width
          aria-label="Gestión de asignatura (móvil)"
        />
      </div>
    </header>

    <main class="flex-1 flex flex-col">
      <slot />
    </main>
  </div>
</template>
