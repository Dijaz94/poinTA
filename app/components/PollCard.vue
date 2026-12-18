<script setup lang="ts">
import { usePollVoting } from '~/composables/usePollVoting'
import { pluralVotes } from '~/utils/poll'
import { formatTimeRemaining } from '~/utils/calendar'
import type { Announcement } from '~/types/announcements'

const props = defineProps<{
  announcement: Announcement
  index?: string | number
}>()

const emit = defineEmits<{
  voted: []
}>()

const {
  email,
  checking,
  voting,
  selectedOptionId,
  votedOptionId,
  errorMessage,
  checkStatus,
  expired,
  verifyEmail,
  resetEmail,
  submitVote,
  init,
} = usePollVoting(toRef(props, 'announcement'), () => emit('voted'))

const isClosed = computed(() => expired.value || checkStatus.value === 'expired')

onMounted(init)
</script>

<template>
  <article
    class="swiss-card rounded-lg p-5 sm:p-6 space-y-5"
    :class="!isClosed ? 'border-accent/40' : ''"
  >
    <!-- Cabecera Técnica -->
    <div class="flex flex-wrap items-center justify-between gap-2 font-mono text-[10px]">
      <span
        class="uppercase tracking-wider font-semibold"
        :class="isClosed ? 'text-secondary' : 'text-accent'"
      >
        <template v-if="index">{{ index }} · </template>{{ isClosed ? 'CONSULTA CERRADA' : 'CONSULTA ACTIVA' }}
      </span>

      <div class="flex flex-wrap items-center gap-2">
        <span
          v-if="announcement.deadline"
          class="inline-flex items-center gap-1 px-2 py-0.5 rounded border font-semibold"
          :class="isClosed
            ? 'border-subtle text-muted bg-elevated'
            : 'border-accent text-accent bg-accent-soft'"
          :title="formatDateTime(announcement.deadline)"
        >
          <UIcon :name="isClosed ? 'i-lucide-lock' : 'i-lucide-timer'" class="size-3" />
          {{ isClosed ? 'CERRADA' : formatTimeRemaining(announcement.deadline) }}
        </span>

        <span class="text-muted hidden sm:inline">
          {{ formatDateTime(announcement.createdAt) }}
        </span>
      </div>
    </div>

    <!-- Título y descripción -->
    <div class="space-y-1.5">
      <h3 class="font-display text-xl sm:text-2xl font-bold text-highlighted tracking-tight leading-snug">
        {{ announcement.title }}
      </h3>
      <p v-if="announcement.content" class="text-sm sm:text-[15px] text-secondary whitespace-pre-wrap leading-relaxed max-w-3xl">
        {{ announcement.content }}
      </p>
    </div>

    <!-- Votación finalizada -->
    <div v-if="isClosed" class="space-y-3 pt-3 border-t border-subtle">
      <div class="flex flex-wrap items-center justify-between gap-2 font-mono text-[10px] text-muted">
        <span class="inline-flex items-center gap-1.5">
          <UIcon name="i-lucide-lock" class="size-3" />
          PLAZO FINALIZADO // RESULTADOS DEFINITIVOS
        </span>
        <span class="text-highlighted font-semibold">
          {{ announcement.totalVotes ?? 0 }} {{ pluralVotes(announcement.totalVotes ?? 0, true).toUpperCase() }} TOTALES
        </span>
      </div>
      <PollResults :options="announcement.options" :total-votes="announcement.totalVotes" />
    </div>

    <!-- Ya votó -->
    <div v-else-if="checkStatus === 'already_voted'" class="space-y-4 pt-3 border-t border-subtle">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 p-3 rounded-md bg-[var(--atelier-lichen-soft)] border border-[var(--atelier-lichen-border)] text-xs sm:text-sm">
        <div class="flex items-center gap-2 text-[var(--status-open)]">
          <UIcon name="i-lucide-circle-check" class="size-4 shrink-0" />
          <span>Voto registrado con el correo <strong class="font-mono">{{ email }}</strong></span>
        </div>
        <button
          type="button"
          class="self-end sm:self-auto px-2.5 py-1.5 rounded border border-subtle bg-surface font-mono text-[10px] text-secondary hover:text-highlighted hover:border-strong transition-colors cursor-pointer"
          @click="resetEmail"
        >
          CAMBIAR CORREO
        </button>
      </div>

      <div class="flex items-center justify-between font-mono text-[10px] text-muted pt-1">
        <span>CÓMPUTO PARCIAL EN CURSO</span>
        <span class="text-highlighted font-semibold">
          {{ announcement.totalVotes ?? 0 }} {{ pluralVotes(announcement.totalVotes ?? 0, true).toUpperCase() }} TOTALES
        </span>
      </div>
      <PollResults
        :options="announcement.options"
        :total-votes="announcement.totalVotes"
        :voted-option-id="votedOptionId"
      />
    </div>

    <!-- Correo no autorizado -->
    <div v-else-if="checkStatus === 'not_authorized'" class="space-y-3 pt-3 border-t border-subtle">
      <div class="p-3.5 rounded-md bg-accent-soft border border-accent/40 text-accent text-sm flex items-start gap-2.5">
        <UIcon name="i-lucide-circle-alert" class="size-5 shrink-0 mt-0.5" />
        <div class="space-y-1">
          <p class="font-display font-bold">Correo no habilitado en el padrón de esta votación</p>
          <p class="text-xs text-secondary">
            La dirección <strong class="font-mono text-highlighted">{{ email }}</strong> no figura en la nómina autorizada de la asignatura.
          </p>
        </div>
      </div>
      <div class="flex justify-end">
        <UButton size="sm" variant="soft" color="neutral" label="Intentar con otro correo" @click="resetEmail" />
      </div>
    </div>

    <!-- Autorizado: elegir opción -->
    <PollVoteForm
      v-else-if="checkStatus === 'authorized'"
      v-model:selected="selectedOptionId"
      :options="announcement.options"
      :email="email"
      :voting="voting"
      @submit="submitVote"
      @reset="resetEmail"
    />

    <!-- Idle: pedir correo -->
    <PollEmailForm
      v-else
      v-model:email="email"
      :options="announcement.options"
      :checking="checking"
      :error-message="errorMessage"
      @submit="verifyEmail"
    />
  </article>
</template>
