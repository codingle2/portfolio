<template>
  <main id="app-root">
    <!-- 메인 전시관 뷰를 렌더링 -->
    <MuseumView />
  </main>
</template>

<script setup lang="ts">
import MuseumView from './views/MuseumView.vue'
</script>

<style>
#app-root {
  width: 100%;
  min-height: 100vh;
  background-color: #050505;
}
</style>
