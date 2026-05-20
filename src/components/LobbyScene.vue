<template>
  <section class="scene intro-scene">
    <div class="intro-overlay"></div>
    <div class="profile-bg-wrapper" ref="profileWrapperRef">
      <img src="/imgs/profile.webp" alt="Lee Won Hyung" class="profile-img" />
    </div>
    <div class="intro-title-box">
      <h1 class="giant-name">WON HYUNG</h1>
      <p class="sub-title">Frontend DEVELOPER & Product Manager</p>
    </div>
    <button class="magnetic-btn enter-btn" @click="$emit('enter')">
      <span class="btn-text">ENTER PORTFOLIO</span>
      <div class="btn-line"></div>
    </button>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const props = defineProps<{ isActive: boolean }>()
defineEmits(['enter'])

const profileWrapperRef = ref<HTMLDivElement | null>(null)

const handleParallax = (e: MouseEvent) => {
  if (props.isActive && profileWrapperRef.value) {
    const moveX = (e.clientX - window.innerWidth / 2) * 0.03
    const moveY = (e.clientY - window.innerHeight / 2) * 0.03
    gsap.to(profileWrapperRef.value, {
      x: moveX,
      y: moveY,
      rotationY: moveX * 0.5,
      rotationX: -moveY * 0.5,
      duration: 0.8,
      ease: 'power2.out',
    })
  }
}

onMounted(() => window.addEventListener('mousemove', handleParallax))
onUnmounted(() => window.removeEventListener('mousemove', handleParallax))
</script>

<style scoped>
.intro-scene {
  background: #000;
  z-index: 50;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
}
.profile-bg-wrapper {
  position: absolute;
  width: 45vh;
  height: 60vh;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.profile-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.6;
}
.intro-title-box {
  position: absolute;
  text-align: center;
  pointer-events: none;
}
.giant-name {
  font-family: 'Cinzel', serif;
  font-size: 8rem;
  font-weight: 700;
  letter-spacing: 1.5rem;
  margin: 0;
}
.sub-title {
  font-size: 0.9rem;
  letter-spacing: 0.6rem;
  color: #888;
}
.enter-btn {
  position: absolute;
  bottom: 10%;
  z-index: 60;
}
</style>
