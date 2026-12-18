<script setup lang="ts">
definePageMeta({ layout: 'default' })

const supabase = useSupabaseClient()
const user = useSupabaseUser()

watch(user, (currentUser) => {
  if (currentUser) {
    return navigateTo('/admin')
  }
}, { immediate: true })

const email = ref('')
const loading = ref(false)
const errorMsg = ref('')
const successMsg = ref('')

const handleReset = async () => {
  try {
    loading.value = true
    errorMsg.value = ''
    successMsg.value = ''

    const { error } = await supabase.auth.resetPasswordForEmail(email.value, {
      redirectTo: `${window.location.origin}/update-password`,
    })

    if (error) throw error

    successMsg.value = 'Revisa tu bandeja de entrada. Te hemos enviado un enlace para recuperar tu contraseña.'
  } catch (e: any) {
    errorMsg.value = e.message || 'Ocurrió un error al solicitar el restablecimiento.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="flex-1 flex items-center justify-center py-10 sm:py-14 px-4 sm:px-6">
    <div class="w-full max-w-md swiss-card rounded-lg overflow-hidden border-strong">
      <div class="px-5 py-3 bg-elevated border-b border-subtle flex items-center justify-between font-mono text-[10px]">
        <div class="flex items-center gap-2">
          <span class="px-1.5 py-0.5 rounded bg-accent font-bold">TA</span>
          <span class="text-highlighted font-medium tracking-wider">RECUPERACIÓN DE ACCESO</span>
        </div>
        <span class="text-muted">SEGURIDAD</span>
      </div>

      <div class="p-6 sm:p-8 space-y-6">
        <div class="text-center space-y-2">
          <div class="flex justify-center">
            <AppLogo size="lg" :show-text="false" />
          </div>
          <h1 class="font-display text-2xl sm:text-3xl font-bold text-highlighted tracking-tight">
            Recuperar <span class="text-accent">contraseña</span>
          </h1>
          <p class="text-xs sm:text-sm text-secondary">
            Ingresa tu correo para recibir un enlace de recuperación.
          </p>
        </div>

        <form v-if="!successMsg" class="space-y-4 pt-3 border-t border-subtle" @submit.prevent="handleReset">
          <div class="space-y-1.5">
            <label for="forgot-email" class="block text-xs font-medium text-highlighted">Correo electrónico</label>
            <div class="flex items-center gap-2.5 px-3 py-2.5 rounded-md bg-main border border-strong focus-within:border-accent transition-colors">
              <UIcon name="i-lucide-mail" class="size-4 text-muted shrink-0" />
              <input
                id="forgot-email"
                v-model="email"
                type="email"
                placeholder="tu@correo.cl"
                required
                autocomplete="email"
                class="w-full bg-transparent text-sm text-highlighted font-mono placeholder:text-muted focus:outline-none"
              >
            </div>
          </div>

          <UAlert
            v-if="errorMsg"
            color="error"
            variant="soft"
            icon="i-lucide-circle-alert"
            :description="errorMsg"
          />

          <button
            type="submit"
            :disabled="loading"
            class="w-full py-3 rounded-md bg-accent font-display font-semibold text-sm hover:brightness-110 transition-all active:scale-[0.98] disabled:opacity-60 cursor-pointer flex items-center justify-center gap-2"
          >
            <UIcon v-if="loading" name="i-lucide-loader-2" class="size-4 animate-spin" />
            <span>{{ loading ? 'Enviando...' : 'Enviar enlace' }}</span>
          </button>
        </form>

        <div v-else class="space-y-4 pt-3 border-t border-subtle text-center">
          <UIcon name="i-lucide-mail-check" class="size-10 text-[var(--status-open)] mx-auto" />
          <UAlert
            color="success"
            variant="soft"
            :description="successMsg"
          />
        </div>
      </div>

      <div class="px-6 py-4 bg-elevated/60 border-t border-subtle text-center">
        <NuxtLink
          to="/login"
          class="font-mono text-[11px] text-secondary hover:text-accent transition-colors"
        >
          ← VOLVER AL INICIO DE SESIÓN
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
