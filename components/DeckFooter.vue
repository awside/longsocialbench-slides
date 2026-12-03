<script setup>
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $nav } = useSlideContext()
const page = computed(() => String($nav.value.currentPage).padStart(2, '0'))
const total = computed(() => String($nav.value.total).padStart(2, '0'))
</script>

<template>
  <footer class="deck-footer" aria-label="Slide number">
    <span>{{ page }} / {{ total }}</span>
  </footer>
</template>
