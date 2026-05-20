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

      <!-- 콘텐츠: 양쪽 모두 이미지 박스 -->
      <div class="content-left">
        <div class="img-box">
          <img :src="imageSrc1" :alt="imageAlt1" class="parallax-img" />
          <div class="img-overlay">VIEW DETAIL</div>
        </div>
      </div>
      
      <div class="content-right">
        <div class="img-box">
          <img :src="imageSrc2" :alt="imageAlt2" class="parallax-img" />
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
</script>

<style scoped>
/* 1. 바깥 씬: 영역 전체를 화면 정중앙에 고정 */
.artwork-scene { 
  background-color: #0a0a0a; 
  border-right: 1px solid #1a1a1a; 
  padding: 10vh 5vw; 
  display: flex;
  justify-content: center;
}

/* 2. 레이아웃: 강제 5:5 고정 및 Grid 폭발 방지 */
.artwork-layout { 
  display: grid; 
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); 
  grid-template-rows: auto 60vh; 
  column-gap: 80px; 
  width: 100%; 
  max-width: 1400px; 
  margin: 0 auto;
}

/* 3. Grid 자식 요소 강제 고정 (내용물이 길어도 뚫고 나가지 못하게 함) */
.header-left, .header-right, .content-left, .content-right {
  min-width: 0;
}

.header-left, .header-right { 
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

/* 4. 제목 글자 강제 줄바꿈 & 마진 초기화 */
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

.content-left, .content-right { 
  width: 100%; 
  height: 100%; 
}

.img-box { 
  position: relative; 
  width: 100%; 
  height: 100%; 
  overflow: hidden; 
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8); 
}

/* 5. 이미지 블록 처리: 옆/아래로 생기는 의문의 공백 차단 */
.parallax-img { 
  
  display: block; 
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

.img-box:hover .parallax-img { filter: brightness(1); }
.img-box:hover .img-overlay { opacity: 1; }
</style>