<script setup lang="ts">
import type { Subject } from '~/types/subjects'

const route = useRoute()
const subjectId = computed(() => route.params.subjectId as string)

const { data: subject, status, error } = await useFetch<Subject>(
  () => `/api/subjects/${subjectId.value}`,
  {
    key: () => `subject-${subjectId.value}`,
  }
)
</script>

<template>
  <div class="flex-1 flex flex-col">
    <SubjectHeader :subject-id="subjectId" :subject="subject" :status="status" />

    <!-- Contenido Protagonista de la Pestaña Activa -->
    <div class="flex-1 w-full max-w-6xl mx-auto px-4 sm:px-6 py-6 sm:py-8">
      <UAlert
        v-if="error"
        color="error"
        variant="soft"
        icon="i-lucide-triangle-alert"
        title="No se pudo cargar esta asignatura."
        :description="error.statusMessage ?? 'Intenta nuevamente en unos instantes.'"
      />
      <div v-else :key="route.path" class="subview-pane">
        <NuxtPage :subject="subject" />
      </div>
    </div>
  </div>
</template>
