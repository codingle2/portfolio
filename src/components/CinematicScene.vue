<template>
  <div class="cinematic-scene">
    <div class="cinematic-text-box">
      <p class="pre-text-line">프론트엔드 엔지니어링,</p>
      <p class="pre-text-line">그것을 예술의 경지로 끌어올리다.</p>
      <p class="pre-text-line eng-line">THE PORTFOLIO BEGINS</p>
    </div>
  </div>
</template>

<style scoped>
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
  pointer-events: none;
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
</style>
