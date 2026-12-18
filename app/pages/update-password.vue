<script setup lang="ts">
definePageMeta({ layout: 'default', middleware: 'auth' })

const supabase = useSupabaseClient()
const toast = useToast()

const newPassword = ref('')
const confirmPassword = ref('')
const loading = ref(false)
const errorMsg = ref('')

const handleUpdatePassword = async () => {
  if (newPassword.value !== confirmPassword.value) {
    errorMsg.value = 'Las contraseñas no coinciden.'
    return
  }

  if (newPassword.value.length < 6) {
    errorMsg.value = 'La contraseña debe tener al menos 6 caracteres.'
    return
  }

  try {
    loading.value = true
    errorMsg.value = ''

    const { error } = await supabase.auth.updateUser({
      password: newPassword.value,
    })

    if (error) throw error

    toast.add({
      title: 'Contraseña actualizada',
      description: 'Tu contraseña se ha actualizado correctamente.',
      icon: 'i-lucide-check-circle',
      color: 'success',
    })

    return navigateTo('/admin')
  } catch (e: any) {
    errorMsg.value = e.message || 'Error al actualizar la contraseña.'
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
          <span class="text-highlighted font-medium tracking-wider">ACTUALIZAR CREDENCIAL</span>
        </div>
        <span class="text-muted">SEGURIDAD</span>
      </div>

      <div class="p-6 sm:p-8 space-y-6">
        <div class="text-center space-y-2">
          <div class="flex justify-center">
            <AppLogo size="lg" :show-text="false" />
          </div>
          <h1 class="font-display text-2xl sm:text-3xl font-bold text-highlighted tracking-tight">
            Actualizar <span class="text-accent">contraseña</span>
          </h1>
          <p class="text-xs sm:text-sm text-secondary">
            Ingresa tu nueva contraseña para acceder a tu cuenta.
          </p>
        </div>

        <form class="space-y-4 pt-3 border-t border-subtle" @submit.prevent="handleUpdatePassword">
          <div class="space-y-1.5">
            <label for="new-password" class="block text-xs font-medium text-highlighted">Nueva contraseña</label>
            <div class="flex items-center gap-2.5 px-3 py-2.5 rounded-md bg-main border border-strong focus-within:border-accent transition-colors">
              <UIcon name="i-lucide-lock" class="size-4 text-muted shrink-0" />
              <input
                id="new-password"
                v-model="newPassword"
                type="password"
                placeholder="••••••••"
                required
                autocomplete="new-password"
                class="w-full bg-transparent text-sm text-highlighted font-mono placeholder:text-muted focus:outline-none"
              >
            </div>
          </div>

          <div class="space-y-1.5">
            <label for="confirm-password" class="block text-xs font-medium text-highlighted">Confirmar contraseña</label>
            <div class="flex items-center gap-2.5 px-3 py-2.5 rounded-md bg-main border border-strong focus-within:border-accent transition-colors">
              <UIcon name="i-lucide-lock" class="size-4 text-muted shrink-0" />
              <input
                id="confirm-password"
                v-model="confirmPassword"
                type="password"
                placeholder="••••••••"
                required
                autocomplete="new-password"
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
            <span>{{ loading ? 'Actualizando...' : 'Actualizar contraseña' }}</span>
          </button>
        </form>
      </div>
    </div>
  </div>
</template>
