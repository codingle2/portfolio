<template>
  <section class="scene artwork-scene">
    <div class="artwork-layout">
      <div class="art-visual">
        <span class="artwork-num">No. {{ number }}</span>
        <div class="img-box">
          <img
            :src="imageSrc"
            :alt="imageAlt"
            class="parallax-img"
          />
          <div class="img-overlay">VIEW PROJECT</div>
        </div>
      </div>
      <div class="art-story">
        <p class="art-category">{{ category }}</p>
        <h2 class="art-title">{{ title }}</h2>
        <div class="art-desc-box">
          <p style="white-space: pre-line;">{{ description }}</p>
          <ul class="tech-tags">
            <li v-for="(tag, index) in techTags" :key="index">{{ tag }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineProps({
  number: {
    type: [String, Number],
    required: true
  },
  imageSrc: {
    type: String,
    required: true
  },
  imageAlt: {
    type: String,
    default: 'Project Image'
  },
  category: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  },
  techTags: {
    type: Array,
    default: () => []
  }
})
</script>

<style scoped>
.artwork-scene {
  background-color: #0a0a0a;
  border-right: 1px solid #1a1a1a;
  padding: 0px 5vw 8vh; /* 위아래 간격을 넉넉히 주어 프로젝트 간 구분감 형성 */
}

.artwork-layout {
  display: flex;
  flex-direction: row;
  align-items: flex-end; /* 핵심 1: 두 영역을 '바닥' 기준으로 정렬합니다. */
  gap: 80px;
  width: 80vw;
  max-width: 1400px;
}

.art-visual {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.artwork-num {
  font-family: 'Cinzel', serif;
  font-size: 1.2rem;
  color: #666;
  border-bottom: 1px solid #333;
  padding-bottom: 5px;
  margin-bottom: 20px;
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
  width: 100%;
  height: 100%;
  object-fit: cover;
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
  margin: 0 0 20px 0; /* 타이틀 아래 간격을 번호(No. 1) 아래 간격과 동일하게 세팅 */
  line-height: 1.1;
}

.art-desc-box {
  background: rgba(255, 255, 255, 0.02);
  height: 60vh; /* 핵심 2: 높이 통일 */
  padding: 40px;
  border-left: 2px solid #333;
  margin-bottom: 0; /* 핵심 3: 하단 마진을 없애야 flex-end 정렬 시 바닥이 똑같이 맞습니다. */
  overflow-y: auto; /* 만약 설명글이 너무 길어지면 내부에서 스크롤되도록 처리 */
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