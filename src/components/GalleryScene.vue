<template>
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

  <!-- 프로젝트 1 -->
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
        <p class="art-category">여행 일정 추천 플랫폼</p>
        <h2 class="art-title">PLANGO</h2>
        <div class="art-desc-box">
          <p>
            자산 흐름을 시각적으로 아름답게 표현한 프로젝트입니다. Vue 3와 Pinia를 결합하여 거대한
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
        <p class="art-category">데스크톱의 일정 관리</p>
        <h2 class="art-title">MOODA</h2>
        <div class="art-desc-box">
          <p>데스크탑과 다양한 플랫폼에서 연동해서 쓰는 일정관리 시스템입니다.</p>
          <ul class="tech-tags">
            <li>Nuxt 3</li>
            <li>Geolocation API</li>
            <li>PWA</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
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
</style>
