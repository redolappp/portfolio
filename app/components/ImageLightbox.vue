<script setup lang="ts">
defineProps<{ src: string, alt: string }>()
const emit = defineEmits<{ close: [] }>()

const closeButton = ref<HTMLButtonElement | null>(null)

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') emit('close')
}

onMounted(() => {
  window.addEventListener('keydown', onKeydown)
  closeButton.value?.focus()
})

onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <Teleport to="body">
    <div
      class="fixed inset-0 z-50 flex items-center justify-center bg-ink/80 p-4"
      role="dialog"
      aria-modal="true"
      :aria-label="alt"
      @click.self="emit('close')"
    >
      <button
        ref="closeButton"
        type="button"
        class="absolute right-4 top-4 rounded-full bg-white px-5 py-2 font-semibold text-ink hover:bg-canvas"
        @click="emit('close')"
      >
        Close
      </button>
      <img :src="src" :alt="alt" class="max-h-full max-w-full rounded-xl object-contain shadow-2xl">
    </div>
  </Teleport>
</template>