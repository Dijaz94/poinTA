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
const password = ref('')
const loading = ref(false)
const errorMsg = ref('')

const handleLogin = async () => {
  try {
    loading.value = true
    errorMsg.value = ''

    const { error: authError } = await supabase.auth.signInWithPassword({
      email: email.value,
      password: password.value,
    })

    if (authError) throw authError
  } catch {
    errorMsg.value = 'Credenciales incorrectas. Revisa tu correo y contraseña.'
    loading.value = false
  }
}
</script>

<template>
  <div class="flex-1 flex items-center justify-center py-10 sm:py-14 px-4 sm:px-6">
    <div class="w-full max-w-md swiss-card rounded-lg overflow-hidden border-strong">
      <!-- Barra Superior de Tarjeta -->
      <div class="px-5 py-3 bg-elevated border-b border-subtle flex items-center justify-between font-mono text-[10px]">
        <div class="flex items-center gap-2">
          <span class="px-1.5 py-0.5 rounded bg-accent font-bold">TA</span>
          <span class="text-highlighted font-medium tracking-wider">AUTENTICACIÓN DOCENTE</span>
        </div>
        <span class="text-muted">ACCESO RESTRINGIDO</span>
      </div>

      <!-- Cuerpo del Login -->
      <div class="p-6 sm:p-8 space-y-6">
        <div class="text-center space-y-2">
          <div class="flex justify-center">
            <AppLogo size="lg" :show-text="false" />
          </div>
          <h1 class="font-display text-2xl sm:text-3xl font-bold text-highlighted tracking-tight">
            Portal de <span class="text-accent">ayudantes</span>
          </h1>
          <p class="text-xs sm:text-sm text-secondary">
            Ingresa tus credenciales para gestionar materiales, horarios y votaciones.
          </p>
        </div>

        <form class="space-y-4 pt-3 border-t border-subtle" @submit.prevent="handleLogin">
          <div class="space-y-1.5">
            <label for="login-email" class="block text-xs font-medium text-highlighted">Correo electrónico</label>
            <div class="flex items-center gap-2.5 px-3 py-2.5 rounded-md bg-main border border-strong focus-within:border-accent transition-colors">
              <UIcon name="i-lucide-mail" class="size-4 text-muted shrink-0" />
              <input
                id="login-email"
                v-model="email"
                type="email"
                placeholder="tu@correo.cl"
                required
                autocomplete="email"
                class="w-full bg-transparent text-sm text-highlighted font-mono placeholder:text-muted focus:outline-none"
              >
            </div>
          </div>

          <div class="space-y-1.5">
            <div class="flex items-center justify-between gap-2">
              <label for="login-password" class="block text-xs font-medium text-highlighted">Contraseña</label>
              <NuxtLink to="/forgot-password" class="font-mono text-[11px] text-accent hover:underline">
                ¿Olvidaste tu contraseña?
              </NuxtLink>
            </div>
            <div class="flex items-center gap-2.5 px-3 py-2.5 rounded-md bg-main border border-strong focus-within:border-accent transition-colors">
              <UIcon name="i-lucide-lock" class="size-4 text-muted shrink-0" />
              <input
                id="login-password"
                v-model="password"
                type="password"
                placeholder="••••••••"
                required
                autocomplete="current-password"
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
            <span>{{ loading ? 'Ingresando...' : 'Iniciar sesión' }}</span>
          </button>
        </form>
      </div>

      <!-- Pie de Tarjeta -->
      <div class="px-6 py-4 bg-elevated/60 border-t border-subtle text-center">
        <NuxtLink
          to="/"
          class="font-mono text-[11px] text-secondary hover:text-accent transition-colors"
        >
          ← VOLVER AL CATÁLOGO DE ESTUDIANTES
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
