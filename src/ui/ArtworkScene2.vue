<template>
  <section class="scene artwork-scene">
    <div class="artwork-layout">
      <!-- 헤더 -->
      <div class="header-left">
        <span class="artwork-num">No. {{ leftNumber }}</span>
        <p class="art-category">{{ leftCategory }}</p>
        <h2 class="art-title">{{ leftTitle }}</h2>
      </div>

      <div class="header-right">
        <span class="artwork-num">No. {{ rightNumber }}</span>
        <p class="art-category">{{ rightCategory }}</p>
        <h2 class="art-title">{{ rightTitle }}</h2>
      </div>

      <!-- 왼쪽 콘텐츠 -->
      <div class="content-left">
        <div class="img-box" @click="emit('clickLeft')">
          <img :src="imageSrc1" :alt="imageAlt1" class="static-img" />
          <div class="img-overlay">VIEW DETAIL</div>
        </div>
      </div>

      <!-- 오른쪽 콘텐츠 -->
      <div class="content-right">
        <div class="img-box" @click="emit('clickRight')">
          <img :src="imageSrc2" :alt="imageAlt2" class="static-img" />
          <div class="img-overlay">VIEW DETAIL</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps({
  leftNumber: { type: [String, Number], required: true },
  leftCategory: { type: String, required: true },
  leftTitle: { type: String, required: true },

  rightNumber: { type: [String, Number], required: true },
  rightCategory: { type: String, required: true },
  rightTitle: { type: String, required: true },

  imageSrc1: { type: String, required: true },
  imageAlt1: { type: String, default: 'Project Image 1' },

  imageSrc2: { type: String, required: true },
  imageAlt2: { type: String, default: 'Project Image 2' },
})

const emit = defineEmits(['clickLeft', 'clickRight'])
</script>

<style scoped>
/* 바깥 씬 */
.artwork-scene {
  background-color: #0a0a0a;
  border-right: 1px solid #1a1a1a;
  padding: 10vh 5vw;
  display: flex;
  justify-content: center;
}

/* 레이아웃 */
.artwork-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  grid-template-rows: auto 60vh;
  column-gap: 80px;
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
}

/* Grid 자식 overflow 방지 */
.header-left,
.header-right,
.content-left,
.content-right {
  min-width: 0;
}

.header-left,
.header-right {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding-bottom: 20px;
}

.artwork-num {
  font-family: 'Cinzel', serif;
  font-size: 1.2rem;
  color: #666;
  border-bottom: 1px solid #333;
  padding-bottom: 5px;
  margin-bottom: 15px;
  width: max-content;
}

.art-category {
  font-size: 0.8rem;
  letter-spacing: 0.3rem;
  color: #777;
  margin: 0 0 10px 0;
  padding: 0;
}

.art-title {
  font-family: 'Cinzel', serif;
  font-size: 3.5rem;
  letter-spacing: 0.1rem;
  margin: 0;
  padding: 0;
  line-height: 1.1;
  word-break: keep-all;
  overflow-wrap: break-word;
}

.content-left,
.content-right {
  width: 100%;
  height: 100%;
}

.img-box {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
  cursor: pointer;
}

.static-img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease, filter 0.5s ease;
}

.img-box:hover .static-img {
  transform: scale(1.03);
  filter: brightness(0.8);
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

.img-box:hover .img-overlay {
  opacity: 1;
}


</style>