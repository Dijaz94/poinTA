<script setup lang="ts">
import type { PollOptionData } from '~/types/announcements'

const props = defineProps<{
  options: PollOptionData[]
  email: string
  voting: boolean
}>()

const selected = defineModel<string>('selected', { required: true })

const emit = defineEmits<{
  submit: []
  reset: []
}>()

const items = computed(() => props.options.map(o => ({ value: o.id, label: o.label })))
</script>

<template>
  <div class="space-y-4 pt-3 border-t border-subtle">
    <div class="flex items-center justify-between p-2.5 rounded-md bg-main border border-subtle text-xs">
      <span class="text-secondary">
        Votante verificado: <strong class="font-mono text-highlighted">{{ email }}</strong>
      </span>
      <button
        type="button"
        class="px-2 py-1 font-mono text-[11px] font-semibold text-accent hover:underline cursor-pointer"
        @click="emit('reset')"
      >
        CAMBIAR
      </button>
    </div>

    <div class="p-3 rounded-md bg-accent-soft border border-accent/35 text-accent text-xs flex items-start gap-2">
      <UIcon name="i-lucide-triangle-alert" class="size-4 shrink-0 mt-0.5" />
      <span><strong>Nota de registro:</strong> El voto es definitivo e irreversible una vez confirmado.</span>
    </div>

    <URadioGroup
      v-model="selected"
      :items="items"
      variant="card"
      legend="Selecciona una alternativa:"
      :ui="{ legend: 'block font-mono text-[10px] font-semibold text-muted uppercase tracking-wider mb-2' }"
    />

    <div class="pt-1 flex items-center justify-end gap-3">
      <UButton
        color="primary"
        icon="i-lucide-check"
        label="Confirmar y emitir voto"
        class="min-h-[42px] font-display font-semibold"
        :loading="voting"
        :disabled="!selected"
        @click="emit('submit')"
      />
    </div>
  </div>
</template>
