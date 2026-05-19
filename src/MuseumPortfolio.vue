<template>
  <!-- 진행률 바 -->
  <div class="scroll-progress" :style="{ transform: `scaleX(${scrollProgress})` }"></div>

  <!-- 커스텀 커서 -->
  <div class="custom-cursor" ref="cursorRef"></div>
  <div class="custom-cursor-follower" ref="cursorFollowerRef"></div>

  <div class="museum-container" ref="containerRef" :class="{ 'is-entered': hasEntered }">
    <!-- [STAGE 1] LOBBY: 처음에 보여지는 공간 -->
    <section class="scene intro-scene" ref="introRef">
      <div class="intro-overlay"></div>

      <!-- 배경 프로필 이미지 -->
      <div class="profile-bg-wrapper" ref="profileWrapperRef">
        <img
          src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=1200"
          alt="Lee Won Hyung"
          class="profile-img"
        />
      </div>

      <!-- 거대한 타이포그래피 이름 -->
      <div class="intro-title-box" ref="introTitleRef">
        <h1 class="giant-name">WON HYUNG</h1>
        <p class="sub-title">ARCHITECT & DEVELOPER EXHIBITION</p>
      </div>

      <!-- 입장 버튼 -->
      <button class="magnetic-btn enter-btn" ref="enterBtnRef" @click="playCinematicIntro">
        <span class="btn-text">ENTER EXHIBITION</span>
        <div class="btn-line"></div>
      </button>
    </section>

    <!-- [STAGE 2] CINEMATIC OVERLAY: 입장 버튼 클릭 후 나타나는 영화 서막 -->
    <div class="cinematic-scene" ref="cinematicRef">
      <div class="cinematic-text-box">
        <p class="pre-text-line">프론트엔드 엔지니어링,</p>
        <p class="pre-text-line">그것을 예술의 경지로 끌어올리다.</p>
        <p class="pre-text-line eng-line">THE PORTFOLIO BEGINS</p>
      </div>
    </div>

    <!-- [STAGE 3] GALLERY & OUTRO: 전시 공간 (서막이 끝난 뒤 등장) -->
    <div class="gallery-wrapper" ref="galleryRef">
      <!-- 프롤로그 (작가의 말) -->
      <section class="scene prologue-scene">
        <div class="prologue-content">
          <p class="prologue-eyebrow">CURATOR'S NOTE</p>
          <h2 class="prologue-text reveal-text"><span>"코드는 단순한 논리가 아닙니다.</span></h2>
          <h2 class="prologue-text reveal-text"><span>그것은 현대의 캔버스입니다."</span></h2>
          <p class="prologue-sub reveal-text">
            <span>단순한 기능 구현을 넘어, 사용자에게 미학적인 경험을 선사합니다.</span>
          </p>
        </div>
      </section>

      <!-- 프로젝트 1 (좌 이미지 / 우 설명) -->
      <section class="scene artwork-scene">
        <div class="artwork-layout">
          <div class="art-visual">
            <span class="artwork-num">No. 01</span>
            <div class="img-box">
              <img
                src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&q=80&w=1200"
                alt="Project 1"
                class="parallax-img"
              />
              <div class="img-overlay">VIEW PROJECT</div>
            </div>
          </div>
          <div class="art-story">
            <p class="art-category">FINANCIAL DASHBOARD</p>
            <h2 class="art-title">THE ACCOUNT BOOK</h2>
            <div class="art-desc-box">
              <p>
                안녕을 시각적으로 아름답게 표현한 프로젝트입니다. Vue 3와 Pinia를 결합하여 거대한
                데이터를 지연 없이 처리합니다.
              </p>
              <ul class="tech-tags">
                <li>Vue 3</li>
                <li>TypeScript</li>
                <li>Pinia</li>
                <li>Chart.js</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 프로젝트 2 -->
      <section class="scene artwork-scene">
        <div class="artwork-layout">
          <div class="art-visual">
            <span class="artwork-num">No. 02</span>
            <div class="img-box">
              <img
                src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1200"
                alt="Project 2"
                class="parallax-img"
              />
              <div class="img-overlay">VIEW PROJECT</div>
            </div>
          </div>
          <div class="art-story">
            <p class="art-category">SAFETY SYSTEM</p>
            <h2 class="art-title">SMART CROSSWALK</h2>
            <div class="art-desc-box">
              <p>
                스마트폰 보행 사고 예방을 위한 GPS 및 햅틱 기반의 안전 신호 시스템입니다. 직관성을
                극대화한 미니멀리즘 디자인을 채택했습니다.
              </p>
              <ul class="tech-tags">
                <li>Nuxt 3</li>
                <li>Geolocation API</li>
                <li>PWA</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- [STAGE 4] ENDING CREDITS (마지막 페이지) -->
      <section class="scene final-scene">
        <div class="credits-container">
          <div class="credit-item title-credit">
            <h2 class="kor-thank-you">감사합니다</h2>
            <p class="eng-thank-you">THANK YOU FOR WATCHING</p>
          </div>

          <div class="credit-item">
            <h3 class="credit-role">DIRECTOR & DEVELOPER</h3>
            <p class="credit-name">이원형 (Lee Won Hyung)</p>
          </div>

          <div class="credit-item">
            <h3 class="credit-role">AWARDS & HISTORY</h3>
            <ul class="credit-list">
              <li><span class="year">2024</span> Awwwards - Site of the Day (Honorable Mention)</li>
              <li><span class="year">2023</span> K-Design Award - Gold Winner in Digital Media</li>
              <li><span class="year">2022</span> Seoul Hackathon - Best Frontend Architecture</li>
            </ul>
          </div>

          <div class="credit-item">
            <h3 class="credit-role">CONTACT</h3>
            <p class="credit-desc">wonhyung.dev@example.com</p>
            <p class="credit-desc">+82 10-1234-5678</p>
            <p class="credit-desc">Seoul, Republic of Korea</p>
          </div>

          <div class="credit-item return-action">
            <button class="magnetic-btn return-btn" @click="returnToLobby">
              <span class="btn-text">RETURN TO LOBBY</span>
              <div class="btn-line"></div>
            </button>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

// --- Refs ---
const containerRef = ref<HTMLDivElement | null>(null)
const introRef = ref<HTMLDivElement | null>(null)
const cinematicRef = ref<HTMLDivElement | null>(null)
const profileWrapperRef = ref<HTMLDivElement | null>(null)
const introTitleRef = ref<HTMLDivElement | null>(null)
const enterBtnRef = ref<HTMLButtonElement | null>(null)
const galleryRef = ref<HTMLDivElement | null>(null)
const cursorRef = ref<HTMLDivElement | null>(null)
const cursorFollowerRef = ref<HTMLDivElement | null>(null)

const hasEntered = ref(false)
const scrollProgress = ref(0)

// --- 마우스 애니메이션 ---
const handleMouseMove = (e: MouseEvent): void => {
  const { clientX, clientY } = e
  if (cursorRef.value && cursorFollowerRef.value) {
    gsap.to(cursorRef.value, { x: clientX, y: clientY, duration: 0 })
    gsap.to(cursorFollowerRef.value, { x: clientX, y: clientY, duration: 0.15 })
  }
  // 입장 전 로비 화면에서만 패럴랙스 활성화
  if (!hasEntered.value && profileWrapperRef.value) {
    const moveX = (clientX - window.innerWidth / 2) * 0.03
    const moveY = (clientY - window.innerHeight / 2) * 0.03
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

// --- 마그네틱 효과 ---
const attachMagneticEffect = () => {
  const magnets = document.querySelectorAll('.magnetic-btn')
  magnets.forEach((btn) => {
    btn.addEventListener('mousemove', (e: any) => {
      const rect = btn.getBoundingClientRect()
      const x = e.clientX - rect.left - rect.width / 2
      const y = e.clientY - rect.top - rect.height / 2
      gsap.to(btn, { x: x * 0.3, y: y * 0.3, duration: 0.4, ease: 'power2.out' })
      gsap.to(cursorFollowerRef.value, {
        scale: 2,
        backgroundColor: 'rgba(255,255,255,0.1)',
        duration: 0.2,
      })
    })
    btn.addEventListener('mouseleave', () => {
      gsap.to(btn, { x: 0, y: 0, duration: 0.7, ease: 'elastic.out(1, 0.3)' })
      gsap.to(cursorFollowerRef.value, { scale: 1, backgroundColor: 'transparent', duration: 0.2 })
    })
  })
}

// --- 진행률 바 업데이트 ---
const updateProgress = () => {
  if (hasEntered.value && galleryRef.value) {
    const scrollMax = galleryRef.value.scrollWidth - window.innerWidth
    const progress = window.scrollY / scrollMax
    scrollProgress.value = Math.min(Math.max(progress, 0), 1)
  }
}

onMounted(() => {
  window.addEventListener('mousemove', handleMouseMove)
  window.addEventListener('scroll', updateProgress)
  attachMagneticEffect()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
  window.removeEventListener('scroll', updateProgress)
  ScrollTrigger.getAll().forEach((trigger) => trigger.kill())
})

// --- [버튼 클릭 시퀀스] 영화 서막(Cinematic Intro) -> 전시회 입장 ---
const playCinematicIntro = () => {
  const tl = gsap.timeline()

  // 1. 로비 UI 숨기기
  tl.to([enterBtnRef.value, introTitleRef.value, profileWrapperRef.value], {
    opacity: 0,
    y: -30,
    duration: 0.8,
    ease: 'power2.inOut',
  })

    // 2. 검은 장막(시네마틱 씬) 등장
    .to(cinematicRef.value, { autoAlpha: 1, duration: 0.5 })

    // 3. 서막 텍스트 등장 및 퇴장 연출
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

    // 4. 로직 변경: 로비를 완전히 숨기고, 스크롤 활성화 및 갤러리 애니메이션 세팅
    .add(() => {
      if (introRef.value) introRef.value.style.display = 'none' // 로비 제거
      document.body.style.overflowY = 'auto' // 스크롤 온
      hasEntered.value = true
      initHorizontalScroll() // 갤러리 가로 스크롤 트리거 활성화
    })

    // 5. 검은 장막 걷히면서 갤러리(프롤로그) 등장
    .to(cinematicRef.value, { autoAlpha: 0, duration: 1.5, ease: 'power2.inOut' })
}

// --- 갤러리 로직 (가로 스크롤 및 엔딩 크레딧 트리거) ---
const initHorizontalScroll = (): void => {
  if (!containerRef.value || !galleryRef.value) return

  // 전시관 전체 가로 길이에서 화면 1개 분량을 뺀 만큼이 스크롤 가능 구역
  const scrollMax = galleryRef.value.scrollWidth - window.innerWidth

  const galleryTween = gsap.to(galleryRef.value, {
    x: -scrollMax,
    ease: 'none',
    scrollTrigger: {
      trigger: containerRef.value,
      pin: true,
      scrub: 1,
      end: () => `+=${scrollMax}`,
      invalidateOnRefresh: true,
    },
  })

  // 1. 프롤로그 연출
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

  // 2. 각 작품 연출
  const sections = gsap.utils.toArray<HTMLElement>('.artwork-scene')
  sections.forEach((section) => {
    const visual = section.querySelector('.art-visual')
    const img = section.querySelector('.parallax-img')
    const storyElems = section.querySelectorAll('.art-category, .art-title, .art-desc-box')

    if (visual)
      gsap.fromTo(
        visual,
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
    if (img)
      gsap.to(img, {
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
    if (storyElems.length > 0)
      gsap.from(storyElems, {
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

  // 3. 엔딩 크레딧 연출 (마지막 페이지)
  const creditItems = gsap.utils.toArray<HTMLElement>('.credit-item')
  gsap.from(creditItems, {
    y: 100,
    opacity: 0,
    stagger: 0.2, // 하나씩 순차적으로 아래에서 위로 등장
    duration: 1.2,
    ease: 'power3.out',
    scrollTrigger: {
      trigger: '.final-scene',
      containerAnimation: galleryTween,
      start: 'left center+=200', // 화면의 절반쯤 진입했을 때 발동
      toggleActions: 'play none none reverse',
    },
  })
}

// --- 다시 처음(로비)으로 돌아가기 ---
const returnToLobby = (): void => {
  // 1. 스크롤 맨 위로 부드럽게 이동
  window.scrollTo({ top: 0, behavior: 'smooth' })

  // 2. 스크롤이 맨 위에 도달했는지 체크
  const checkScroll = setInterval(() => {
    if (window.scrollY === 0) {
      clearInterval(checkScroll)

      // 상태 초기화
      document.body.style.overflowY = 'hidden'
      hasEntered.value = false

      // GSAP 스크롤 트리거 강제 종료 및 인라인 스타일 초기화
      ScrollTrigger.getAll().forEach((t) => t.kill())
      gsap.set(galleryRef.value, { clearProps: 'all' })

      // 로비 화면 다시 노출시키기
      if (introRef.value) introRef.value.style.display = 'flex'
      gsap.set([enterBtnRef.value, introTitleRef.value, profileWrapperRef.value], {
        clearProps: 'all',
      })

      // 로비 페이드 인
      gsap.from(introRef.value, { opacity: 0, duration: 1, ease: 'power2.inOut' })
    }
  }, 100)
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Inter:wght@300;400;500;700&family=Noto+Sans+KR:wght@300;400;700&display=swap');

/* 공통 초기화 및 커서 설정 */
* {
  cursor: none !important;
}
.custom-cursor {
  position: fixed;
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

.museum-container {
  font-family: 'Inter', 'Noto Sans KR', sans-serif;
  background-color: #050505;
  color: #fff;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  display: flex;
  position: relative;
}
.scene {
  width: 100vw;
  height: 100vh;
  flex-shrink: 0;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  perspective: 1500px;
}

/* --- [STAGE 1] INTRO LOBBY --- */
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
  filter: grayscale(100%);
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
.magnetic-btn {
  background: none;
  border: none;
  color: #fff;
  font-size: 0.9rem;
  letter-spacing: 0.3rem;
  padding: 20px;
}
.enter-btn {
  position: absolute;
  bottom: 10%;
  z-index: 60;
}
.btn-line {
  width: 100%;
  height: 1px;
  background: #fff;
  margin-top: 8px;
  transform: scaleX(0.3);
  transition: transform 0.4s ease;
  transform-origin: left;
}
.magnetic-btn:hover .btn-line {
  transform: scaleX(1);
}

/* --- [STAGE 2] CINEMATIC OVERLAY (서막) --- */
.cinematic-scene {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: #000;
  z-index: 100;
  display: flex;
  justify-content: center;
  align-items: center;
  opacity: 0;
  visibility: hidden;
  pointer-events: none; /* 초기 상태 숨김 */
}
.cinematic-text-box {
  text-align: center;
}
.pre-text-line {
  font-family: 'Noto Sans KR', sans-serif;
  font-size: 1.5rem;
  font-weight: 300;
  color: #fff;
  margin-bottom: 15px;
  letter-spacing: 0.1rem;
}
.pre-text-line.eng-line {
  font-family: 'Cinzel', serif;
  font-size: 1rem;
  color: #666;
  letter-spacing: 0.3rem;
  margin-top: 30px;
}

/* --- [STAGE 3] GALLERY (가로 스크롤 레이아웃) --- */
.gallery-wrapper {
  display: flex;
  height: 100vh;
  perspective: 2000px;
  position: absolute;
  top: 0;
  left: 0;
  z-index: 10;
}
.prologue-scene {
  background-color: #050505;
  border-right: 1px solid #111;
}
.prologue-content {
  max-width: 800px;
  padding: 0 50px;
}
.prologue-eyebrow {
  font-family: 'Cinzel', serif;
  color: #555;
  letter-spacing: 0.2rem;
  margin-bottom: 2rem;
}
.reveal-text {
  overflow: hidden;
  line-height: 1.4;
}
.reveal-text span {
  display: inline-block;
}
.prologue-text {
  font-size: 3rem;
  font-weight: 300;
  margin: 0;
  color: #eee;
  font-family: 'Noto Sans KR', sans-serif;
}
.prologue-sub {
  margin-top: 2rem;
  font-size: 1.2rem;
  color: #888;
  font-weight: 300;
}

.artwork-scene {
  background-color: #0a0a0a;
  border-right: 1px solid #1a1a1a;
  padding: 0 5vw;
}
.artwork-layout {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 80px;
  width: 80vw;
  max-width: 1400px;
}
.art-visual {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 15px;
  transform-style: preserve-3d;
}
.artwork-num {
  font-family: 'Cinzel', serif;
  font-size: 1.2rem;
  color: #666;
  border-bottom: 1px solid #333;
  padding-bottom: 5px;
  width: max-content;
}
.img-box {
  position: relative;
  width: 100%;
  height: 60vh;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
}
.parallax-img {
  width: 120%;
  height: 100%;
  object-fit: cover;
  transform: translateX(-10%);
  filter: brightness(0.8);
  transition: filter 0.5s;
}
.img-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Cinzel', serif;
  font-size: 1.5rem;
  letter-spacing: 0.2rem;
  opacity: 0;
  transition: opacity 0.4s;
  backdrop-filter: blur(2px);
}
.img-box:hover .parallax-img {
  filter: brightness(1);
}
.img-box:hover .img-overlay {
  opacity: 1;
}

.art-story {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.art-category {
  font-size: 0.8rem;
  letter-spacing: 0.3rem;
  color: #777;
  margin-bottom: 10px;
}
.art-title {
  font-family: 'Cinzel', serif;
  font-size: 3.5rem;
  letter-spacing: 0.1rem;
  margin: 0 0 30px 0;
  line-height: 1.1;
}
.art-desc-box {
  background: rgba(255, 255, 255, 0.02);
  padding: 40px;
  border-left: 2px solid #333;
  margin-bottom: 40px;
}
.art-desc-box p {
  color: #bbb;
  font-size: 1.05rem;
  line-height: 1.8;
  font-weight: 300;
  margin-bottom: 20px;
}
.tech-tags {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.tech-tags li {
  border: 1px solid #444;
  padding: 6px 15px;
  font-size: 0.8rem;
  border-radius: 20px;
  color: #aaa;
}

/* --- [STAGE 4] ENDING CREDITS (엔딩/마지막 페이지) --- */
.final-scene {
  background-color: #000;
  width: 100vw;
  display: flex;
  justify-content: center;
  align-items: center;
}
.credits-container {
  width: 100%;
  max-width: 800px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 80px;
  padding: 100px 0;
}

.credit-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* "감사합니다" 메인 타이틀 */
.title-credit {
  margin-bottom: 40px;
}
.kor-thank-you {
  font-family: 'Noto Sans KR', sans-serif;
  font-size: 4.5rem;
  font-weight: 300;
  letter-spacing: 0.5rem;
  margin: 0 0 10px 0;
  color: #fff;
}
.eng-thank-you {
  font-family: 'Cinzel', serif;
  font-size: 1rem;
  color: #555;
  letter-spacing: 0.4rem;
}

/* 역할 및 이름 */
.credit-role {
  font-family: 'Cinzel', serif;
  font-size: 1rem;
  color: #666;
  letter-spacing: 0.2rem;
  margin-bottom: 15px;
  border-bottom: 1px solid #222;
  padding-bottom: 10px;
}
.credit-name {
  font-size: 1.5rem;
  font-weight: 300;
  letter-spacing: 0.1rem;
  color: #ddd;
}

/* 이력 및 정보 */
.credit-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 15px;
  text-align: center;
}
.credit-list li {
  font-weight: 300;
  color: #bbb;
  font-size: 1.1rem;
}
.credit-list .year {
  font-family: 'Cinzel', serif;
  color: #888;
  font-weight: 700;
  margin-right: 15px;
}

.credit-desc {
  font-weight: 300;
  color: #bbb;
  font-size: 1.1rem;
  margin-bottom: 10px;
  letter-spacing: 0.05rem;
}
.return-action {
  margin-top: 50px;
}
</style>
