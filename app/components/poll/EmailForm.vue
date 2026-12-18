<script setup lang="ts">
import type { PollOptionData } from '~/types/announcements'

defineProps<{
  options: PollOptionData[]
  checking: boolean
  errorMessage: string
}>()

const email = defineModel<string>('email', { required: true })

const emit = defineEmits<{
  submit: []
}>()
</script>

<template>
  <div class="space-y-4 pt-3 border-t border-subtle">
    <div class="space-y-2">
      <label class="block font-mono text-[10px] text-muted uppercase tracking-wider">Alternativas en consulta:</label>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
        <div
          v-for="(opt, idx) in options"
          :key="opt.id"
          class="p-3 rounded-md bg-main border border-subtle text-xs sm:text-sm text-highlighted flex items-center gap-2"
        >
          <span class="font-mono text-accent font-semibold shrink-0">
            {{ String.fromCharCode(65 + idx) }}.
          </span>
          <span class="font-medium">{{ opt.label }}</span>
        </div>
      </div>
    </div>

    <div class="p-4 rounded-lg bg-main border border-subtle space-y-3">
      <div>
        <label class="block text-sm font-display font-bold text-highlighted mb-0.5">
          Verificación de correo institucional
        </label>
        <p class="text-xs text-secondary">
          Ingresa tu correo universitario para comprobar tu habilitación en el padrón del curso.
        </p>
      </div>

      <form class="flex flex-col sm:flex-row gap-2" @submit.prevent="emit('submit')">
        <UInput
          v-model="email"
          placeholder="ej: nombre.apellido@universidad.cl"
          class="flex-1 font-mono"
          size="lg"
          type="email"
          icon="i-lucide-mail"
        />
        <UButton
          type="submit"
          color="primary"
          variant="solid"
          label="Verificar padrón"
          icon="i-lucide-arrow-right"
          class="min-h-[42px] justify-center font-display font-semibold"
          :loading="checking"
        />
      </form>

      <p v-if="errorMessage" class="text-xs text-accent font-medium">
        {{ errorMessage }}
      </p>
    </div>
  </div>
</template>
