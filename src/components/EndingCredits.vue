<template>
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
      <div class="credit-item return-action">
        <button class="magnetic-btn return-btn" @click="$emit('return')">
          <span class="btn-text">RETURN TO LOBBY</span>
          <div class="btn-line"></div>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineEmits(['return'])
</script>

<style scoped>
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
.return-action {
  margin-top: 50px;
}
</style>
