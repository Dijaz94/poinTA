<script setup lang="ts">
import { computed } from 'vue'
import type { Material } from '~/types/materials'

const props = defineProps<{
  material: Material
  index?: number | string
  isAdmin?: boolean
  deleting?: boolean
}>()

const emit = defineEmits<{
  delete: [material: Material]
}>()

const resourceMeta = computed(() => {
  const url = (props.material.fileUrl || '').toLowerCase()
  if (url.includes('.pdf')) {
    return { label: 'DOC // PDF', icon: 'i-lucide-file-text', tag: 'PDF' }
  }
  if (url.match(/\.(py|ipynb|js|ts|c|cpp|java|rs|go|sql|sh)($|\?)/) || url.includes('github.com') || url.includes('colab.research')) {
    return { label: 'SRC // CÓDIGO', icon: 'i-lucide-file-code', tag: 'CÓDIGO' }
  }
  if (url.match(/\.(ppt|pptx|key)($|\?)/)) {
    return { label: 'SLD // PRESENTACIÓN', icon: 'i-lucide-presentation', tag: 'SLIDES' }
  }
  if (url.match(/\.(zip|rar|7z|tar|gz)($|\?)/)) {
    return { label: 'PKG // COMPRIMIDO', icon: 'i-lucide-file-archive', tag: 'ZIP' }
  }
  if (url.includes('youtube.com') || url.includes('youtu.be') || url.includes('vimeo.com') || url.match(/\.(mp4|mkv|webm)($|\?)/)) {
    return { label: 'VID // CÁPSULA', icon: 'i-lucide-film', tag: 'VIDEO' }
  }
  return { label: 'REF // RECURSO', icon: 'i-lucide-link-2', tag: 'ENLACE' }
})
</script>

<template>
  <article class="swiss-card swiss-card-interactive rounded-lg p-5 flex flex-col justify-between gap-6">
    <div class="space-y-3">
      <div class="flex items-center justify-between gap-2 font-mono text-[10px]">
        <span class="text-muted truncate">
          <strong v-if="index" class="text-highlighted">{{ index }}</strong>
          <template v-if="index"> · </template>{{ resourceMeta.label }}
        </span>
        <span class="px-2 py-0.5 rounded bg-elevated border border-subtle text-accent font-semibold shrink-0">
          {{ resourceMeta.tag }}
        </span>
      </div>

      <h4 class="font-display text-lg font-bold text-highlighted leading-snug line-clamp-2">
        {{ material.title }}
      </h4>

      <p
        v-if="material.description"
        class="text-xs text-secondary leading-relaxed line-clamp-3"
      >
        {{ material.description }}
      </p>
    </div>

    <div class="pt-3 border-t border-subtle flex items-center justify-between gap-2">
      <a
        :href="material.fileUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="inline-flex items-center gap-1 font-mono text-[11px] font-semibold text-accent hover:underline"
      >
        <span>ABRIR RECURSO</span>
        <span aria-hidden="true">↗</span>
      </a>

      <UButton
        v-if="isAdmin"
        color="error"
        variant="ghost"
        icon="i-lucide-trash"
        :loading="deleting"
        aria-label="Eliminar material"
        size="sm"
        @click="emit('delete', material)"
      />
    </div>
  </article>
</template>
