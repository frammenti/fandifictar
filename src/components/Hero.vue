<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ title: string }>()

const count = ref(0)
</script>

<template>
  <h1>{{ title }}</h1>

  <p class="subtitle">An augmented reality tour of the stories of Ulysses depicted in the frescoes of <em>Accademia delle Scienze</em> in Bologna.</p>

  <div class="card">
    <button type="button" @click="count++">count is {{ count }}</button>
  </div>

</template>

<style scoped>
.subtitle {
  color: #888;
}
</style>
