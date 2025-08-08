<script setup lang="ts">
import Hero from './components/Hero.vue'
</script>

<template>
  <div>
    <a href="">
      <img src="./assets/snakes.svg" class="logo" alt="FandifictAR" />
    </a>
  </div>
  <Hero title="fandifictAR" />
</template>

<style scoped>
.logo {
  height: 8em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #9FAD8Caa);
}
</style>
