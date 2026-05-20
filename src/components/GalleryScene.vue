<template>
  <!-- 프롤로그 (작가의 말) -->
  <section class="scene prologue-scene">
    <div class="prologue-content">
      <p class="prologue-eyebrow">CURATOR'S NOTE</p>
      <h2 class="prologue-text reveal-text"><span>"코드는 단순한 논리가 아닙니다.</span></h2>
      <h2 class="prologue-text reveal-text"><span>그것은 현대의 캔버스입니다."</span></h2>
      <p class="prologue-sub reveal-text">
        <span>단순한 기능 구현을 넘어, 프로젝트를 최적화합니다.</span>
      </p>
    </div>
  </section>

  <!-- 분리된 프로젝트 컴포넌트 반복 렌더링 -->
  <ArtworkScene
    v-for="project in projects"
    :key="project.id"
    :number="project.number"
    :imageSrc="project.imageSrc"
    :imageAlt="project.imageAlt"
    :category="project.category"
    :title="project.title"
    :description="project.description"
    :techTags="project.techTags"
  />
<ArtworkScene2
    v-for="item in projects2"
    :key="item.id"
    :leftNumber="item.leftNumber"
    :leftCategory="item.leftCategory"
    :leftTitle="item.leftTitle"
    :imageSrc1="item.imageSrc1"
    :imageAlt1="item.imageAlt1"
    :rightNumber="item.rightNumber"
    :rightCategory="item.rightCategory"
    :rightTitle="item.rightTitle"
    :imageSrc2="item.imageSrc2"
    :imageAlt2="item.imageAlt2"
  />

</template>
<script setup lang="ts">
import ArtworkScene from '@/ui/ArtworkScene.vue'
import ArtworkScene2 from '@/ui/ArtworkScene2.vue';

// 프로젝트 데이터 관리
// 프로젝트 데이터 관리
const projects = [
  {
    id: 1,
    number: '01',
    imageSrc: '/imgs/plango.webp', 
    imageAlt: 'PLANGO Project Thumbnail',
    category: '사용자 맞춤 여행 일정 추천 서비스',
    title: 'PLANGO',
    description: `복잡한 여행 계획을 자동화하는 개인화 여행 일정 생성 플랫폼입니다.

    🧭 자동 생성 알고리즘
    TourAPI, 여기어때 등 다양한 API를 연동하여 사용자 목적지와 취향(자연, 체험 등)에 맞는 최적의 일정을 제안합니다.

    🧠 LLM & RAG 기반 파이프라인
    LLM이 여행지 리뷰와 중요 정보를 요약하며, LangGraph와 CoT(Chain of Thought) 추론을 활용해 일정을 자동 구성합니다. RAG 기반 검색으로 정보의 정확도를 한층 높였습니다.`,
    techTags: [
      'React', 
      'KaKao Map', 
      'LLM / RAG', 
      'LangGraph', 
      'Tour API', 
      'CoT Prompting'
    ]
  },
  {
    id: 2,
    number: '02',
    imageSrc: 'https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1200',
    imageAlt: 'Milli Project Thumbnail',
    category: '밀리미터파 레이더를 활용한 화장실 스마트 안전 감지',
    title: 'Milli',
    description: '노인 어쩌구 저쩌구',
    techTags: ['Nuxt 3', 'Geolocation API', 'PWA']
  },
  {
    id: 3,
    number: '03',
    imageSrc: 'https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1200',
    imageAlt: 'KNU Festival Web Thumnail',
    category: '강원대학교 축제 웹사이트',
    title: 'KNU Festival Web',
    description: '',
    techTags: ['Nuxt 3', 'Geolocation API', 'PWA']
  }
]
const projects2 = [
  {
    id: 4,
    leftNumber: "04",
    leftCategory: "Desktop 일정관리",
    leftTitle: "Mooda",
    imageSrc1: 'https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1200',
    imageAlt1: "Mooda Project Thumbnail",
    
    rightNumber: "05",
    rightCategory: "AI 이삿짐 견적 서비스",
    rightTitle: "Fit Truck",
    imageSrc2: '/imgs/issajjim.webp',
    imageAlt2: "issajjim Project Thumbnail",
  }
]
</script>

<style scoped>
/* 부모 컴포넌트에는 프롤로그 관련 스타일만 남깁니다. */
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
</style>