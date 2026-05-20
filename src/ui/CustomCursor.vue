<template>
  <div class="custom-cursor" ref="cursorRef"></div>
  <div class="custom-cursor-follower" ref="cursorFollowerRef"></div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const cursorRef = ref<HTMLDivElement | null>(null)
const cursorFollowerRef = ref<HTMLDivElement | null>(null)

const handleMouseMove = (e: MouseEvent) => {
  const { clientX, clientY } = e
  if (cursorRef.value && cursorFollowerRef.value) {
    gsap.to(cursorRef.value, { x: clientX, y: clientY, duration: 0 })
    gsap.to(cursorFollowerRef.value, { x: clientX, y: clientY, duration: 0.15 })
  }
}

onMounted(() => window.addEventListener('mousemove', handleMouseMove))
onUnmounted(() => window.removeEventListener('mousemove', handleMouseMove))
</script>

<style scoped>
.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  width: 8px;
  height: 8px;
  background: #fff;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  mix-blend-mode: difference;
}
.custom-cursor-follower {
  position: fixed;
  top: 0;
  left: 0;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  transition:
    background 0.2s,
    transform 0.2s;
  mix-blend-mode: difference;
}
</style>
