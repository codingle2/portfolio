<template>
  <!-- 진행률 바 -->
  <div class="scroll-progress" :style="{ transform: `scaleX(${scrollProgress})` }"></div>

  <!-- 커스텀 커서 (글로벌) -->
  <CustomCursor />

  <div class="museum-container" ref="containerRef" :class="{ 'is-entered': hasEntered }">
    <!-- [STAGE 1] 로비 -->
    <LobbyScene v-show="!hasEntered" :is-active="!hasEntered" @enter="playCinematicIntro" />

    <!-- [STAGE 2] 시네마틱 -->
    <CinematicScene />

    <!-- [STAGE 3 & 4] 갤러리 및 엔딩 -->
    <div class="gallery-wrapper" ref="galleryRef">
      <GalleryScene />
      <EndingCredits @return="returnToLobby" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

// Components
import CustomCursor from '@/ui/CustomCursor.vue'
import LobbyScene from '@/components/LobbyScene.vue'
import CinematicScene from '@/components/CinematicScene.vue'
import GalleryScene from '@/components/GalleryScene.vue'
import EndingCredits from '@/components/EndingCredits.vue'

gsap.registerPlugin(ScrollTrigger)

const containerRef = ref<HTMLDivElement | null>(null)
const galleryRef = ref<HTMLDivElement | null>(null)

const hasEntered = ref(false)
const scrollProgress = ref(0)

// --- 진행률 바 업데이트 ---
const updateProgress = () => {
  if (hasEntered.value && galleryRef.value) {
    const scrollMax = galleryRef.value.scrollWidth - window.innerWidth
    const progress = window.scrollY / scrollMax
    scrollProgress.value = Math.min(Math.max(progress, 0), 1)
  }
}

// --- 마그네틱 버튼 공통 효과 ---
const attachMagneticEffect = () => {
  const magnets = document.querySelectorAll('.magnetic-btn')
  magnets.forEach((btn) => {
    // 💡 HTMLButtonElement나 HTMLElement로 타입을 단언(Assertion)해 줍니다.
    const element = btn as HTMLElement
    
    element.addEventListener('mousemove', (e: MouseEvent) => { // ✅ any 대신 MouseEvent 지정
      const rect = element.getBoundingClientRect()
      const x = e.clientX - rect.left - rect.width / 2
      const y = e.clientY - rect.top - rect.height / 2
      
      gsap.to(element, { x: x * 0.3, y: y * 0.3, duration: 0.4, ease: 'power2.out' })
      gsap.to('.custom-cursor-follower', {
        scale: 2,
        backgroundColor: 'rgba(255,255,255,0.1)',
        duration: 0.2,
      })
    })
    
    element.addEventListener('mouseleave', () => {
      gsap.to(element, { x: 0, y: 0, duration: 0.7, ease: 'elastic.out(1, 0.3)' })
      gsap.to('.custom-cursor-follower', {
        scale: 1,
        backgroundColor: 'transparent',
        duration: 0.2,
      })
    })
  })
}

onMounted(() => {
  window.addEventListener('scroll', updateProgress)
  // v-show로 인해 렌더링되지 않은 DOM 대기
  setTimeout(() => attachMagneticEffect(), 100)
})

onUnmounted(() => {
  window.removeEventListener('scroll', updateProgress)
  ScrollTrigger.getAll().forEach((trigger) => trigger.kill())
})

// --- [시퀀스 1] 시네마틱 재생 후 입장 ---
const playCinematicIntro = () => {
  const tl = gsap.timeline()

  tl.to(['.enter-btn', '.intro-title-box', '.profile-bg-wrapper'], {
    opacity: 0,
    y: -30,
    duration: 0.8,
    ease: 'power2.inOut',
  })
    .to('.cinematic-scene', { autoAlpha: 1, duration: 0.5 })
    .fromTo(
      '.pre-text-line',
      { opacity: 0, y: 20 },
      { opacity: 1, y: 0, duration: 1, stagger: 0.5, ease: 'power2.out' },
    )
    .to('.pre-text-line', {
      opacity: 0,
      y: -20,
      duration: 1,
      stagger: 0.2,
      ease: 'power2.in',
      delay: 1.5,
    })
    .add(async () => {
      hasEntered.value = true
      document.body.style.overflowY = 'auto'

      await nextTick()
      initHorizontalScroll()

      // ✅ [FIX 1] DOM 렌더링 완료 후 ScrollTrigger 강제 업데이트
      setTimeout(() => {
        ScrollTrigger.refresh()
      }, 200)
    })
    .to('.cinematic-scene', { autoAlpha: 0, duration: 1.5, ease: 'power2.inOut' })
}

// --- [시퀀스 2] 가로 스크롤 및 갤러리 트리거 ---
const initHorizontalScroll = (): void => {
  if (!containerRef.value || !galleryRef.value) return

  // ✅ [FIX 2] 변수 대신 함수형으로 스크롤 최대치 계산 (유동적 크기 대응)
  const getScrollMax = () => {
    return galleryRef.value ? galleryRef.value.scrollWidth - window.innerWidth : 0
  }

  const galleryTween = gsap.to(galleryRef.value, {
    x: () => -getScrollMax(), // 함수 호출
    ease: 'none',
    scrollTrigger: {
      trigger: containerRef.value,
      pin: true,
      scrub: 1,
      end: () => `+=${getScrollMax()}`, // 함수 호출
      invalidateOnRefresh: true,
    },
  })

  // 프롤로그
  gsap.from('.prologue-text span, .prologue-sub span, .prologue-eyebrow', {
    y: 50,
    opacity: 0,
    stagger: 0.15,
    duration: 1,
    ease: 'power4.out',
    scrollTrigger: {
      trigger: '.prologue-scene',
      containerAnimation: galleryTween,
      start: 'left center',
    },
  })

  // 갤러리 씬
  const sections = gsap.utils.toArray<HTMLElement>('.artwork-scene')
  sections.forEach((section) => {
    gsap.fromTo(
      section.querySelector('.art-visual'),
      { opacity: 0, rotationY: 20, x: 100 },
      {
        opacity: 1,
        rotationY: 0,
        x: 0,
        ease: 'power2.out',
        scrollTrigger: {
          trigger: section,
          containerAnimation: galleryTween,
          start: 'left right-=100',
          end: 'center center',
          scrub: 1,
        },
      },
    )
    gsap.to(section.querySelector('.parallax-img'), {
      xPercent: 15,
      ease: 'none',
      scrollTrigger: {
        trigger: section,
        containerAnimation: galleryTween,
        start: 'left right',
        end: 'right left',
        scrub: true,
      },
    })
    gsap.from(section.querySelectorAll('.art-category, .art-title, .art-desc-box'), {
      y: 40,
      opacity: 0,
      stagger: 0.15,
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: {
        trigger: section,
        containerAnimation: galleryTween,
        start: 'left center+=200',
        toggleActions: 'play none none reverse',
      },
    })
  })

  // 엔딩 크레딧
  gsap.from('.credit-item', {
    y: 100,
    opacity: 0,
    stagger: 0.2,
    duration: 1.2,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: '.final-scene',
      containerAnimation: galleryTween,
      start: 'left center+=200',
      toggleActions: 'play none none reverse',
    },
  })
}

// --- [시퀀스 3] 로비로 복귀 ---
const returnToLobby = (): void => {
  window.scrollTo({ top: 0, behavior: 'smooth' })

  const checkScroll = setInterval(() => {
    if (window.scrollY === 0) {
      clearInterval(checkScroll)

      document.body.style.overflowY = 'hidden'
      hasEntered.value = false

      ScrollTrigger.getAll().forEach((t) => t.kill())
      gsap.set(galleryRef.value, { clearProps: 'all' })
      gsap.set(['.enter-btn', '.intro-title-box', '.profile-bg-wrapper'], { clearProps: 'all' })

      nextTick(() => {
        gsap.from('.intro-scene', { opacity: 0, duration: 1, ease: 'power2.inOut' })
      })
    }
  }, 100)
}
</script>

<style scoped>
.museum-container {
  width: 100%;
  height: 100vh;
  overflow: hidden;
  display: flex;
  position: relative;
}

.scroll-progress {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 3px;
  background: #fff;
  z-index: 9000;
  transform-origin: left;
  transform: scaleX(0);
  transition: transform 0.1s;
}

.gallery-wrapper {
  display: flex;
  height: 100vh;
  /* ✅ [FIX 3] 내부 컴포넌트들의 실제 합계 너비만큼 늘어나도록 강제 */
  width: max-content;
  perspective: 2000px;
  position: absolute;
  top: 0;
  left: 0;
  z-index: 10;
}
</style>
