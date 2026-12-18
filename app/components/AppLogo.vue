<script setup lang="ts">
withDefaults(
  defineProps<{
    size?: 'sm' | 'md' | 'lg'
    showText?: boolean
    subtitle?: string
  }>(),
  {
    size: 'md',
    showText: true,
    subtitle: '',
  }
)

const boxSizeClasses = {
  sm: 'w-7 h-7 p-1',
  md: 'w-8 h-8 p-1',
  lg: 'w-11 h-11 p-1.5',
}

const textSizeClasses = {
  sm: 'text-sm',
  md: 'text-base',
  lg: 'text-xl',
}
</script>

<template>
  <div class="inline-flex items-center gap-2.5 group select-none">
    <!-- Isotipo Oficial PoinTA (Cerámica & Bermellón — adaptable a claro/oscuro) -->
    <div
      class="shrink-0 rounded-md bg-surface border border-strong flex items-center justify-center group-hover:border-accent transition-all duration-200 group-hover:-translate-y-0.5"
      :class="boxSizeClasses[size]"
      aria-hidden="true"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 64 64"
        fill="none"
        class="w-full h-full"
      >
        <!-- Punta direccional exterior (Bermellón: #ff3b00 claro / #ff450a oscuro) -->
        <path
          d="M41.12 12.14 L56 25 L41.12 37.86 A17 17 0 0 0 41.12 12.14 Z"
          class="fill-[var(--accent-hex)] transition-colors duration-200"
        />

        <!-- Letra "P" geométrica con flecha en espacio negativo (#111111 claro / #f5f3ee oscuro) -->
        <path
          fill-rule="evenodd"
          clip-rule="evenodd"
          d="M10 8 H30 A17 17 0 0 1 30 42 H22 V56 H10 V8 Z M22 20 H32 L29.5 14 L47 25 L29.5 36 L32 30 H22 V20 Z"
          class="fill-[var(--text-primary)] transition-colors duration-200"
        />
      </svg>
    </div>

    <!-- Tipografía Display Space Grotesk + Subtítulo Azeret Mono -->
    <div v-if="showText" class="text-left leading-none">
      <div
        class="font-display font-bold tracking-tight text-highlighted"
        :class="textSizeClasses[size]"
      >
        Poin<span class="text-accent">TA</span>
      </div>
      <div
        v-if="subtitle"
        class="font-mono text-[9px] uppercase text-muted tracking-widest mt-0.5 hidden sm:block"
      >
        {{ subtitle }}
      </div>
    </div>
  </div>
</template>
