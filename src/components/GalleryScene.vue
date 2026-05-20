<template>
  <!-- 프롤로그 (작가의 말) -->
  <section class="scene prologue-scene">
    <div class="prologue-content">
      <p class="prologue-eyebrow">Developer'S NOTE</p>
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
    @click="openModal(project)"
    style="cursor: pointer"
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
    @clickLeft="
      openModal({
        title: item.leftTitle,
        category: item.leftCategory,
        imageSrc: item.imageSrc1,
        imageAlt: item.imageAlt1,
      })
    "
    @clickRight="
      openModal({
        title: item.rightTitle,
        category: item.rightCategory,
        imageSrc: item.imageSrc2,
        imageAlt: item.imageAlt2,
      })
    "
  />
  <ProjectModal :isOpen="isModalOpen" :project="selectedProject" @close="isModalOpen = false" />
</template>
<script setup lang="ts">
import { ref } from 'vue' // 이 줄을 추가해 주세요!
import ArtworkScene from '@/ui/ArtworkScene.vue'
import ArtworkScene2 from '@/ui/ArtworkScene2.vue'
import ProjectModal from '@/components/ProjectModal.vue'

const isModalOpen = ref(false)
const selectedProject = ref({})

// 모달 열기 함수
const openModal = (projectData: any) => {
  selectedProject.value = projectData
  isModalOpen.value = true
}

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
    date: '2025년 3월 ~ 2025 9월',
    teamSize: ['4인 팀', '프론트엔드 개발'],
    github: 'https://github.com/plango2025',
    techTags: ['React', 'KaKao Map', 'LLM / RAG', 'LangGraph', 'Tour API', 'CoT Prompting'],
  },
  {
    id: 2,
    number: '02',
    imageSrc: '/imgs/milli.webp',
    imageAlt: 'Milli Project Thumbnail',
    category: '밀리미터파 레이더를 활용한 화장실 스마트 안전 감지',
    title: 'Milli',
    description: `화장실이라는 가장 프라이빗한 공간을 안전하게 지키는 밀리미터파 레이더 기반 스마트 낙상 감지 시스템입니다.

    🛡️ 프라이버시 보호형 안전 감지
    60GHz 밀리미터파 레이더를 활용해 움직임과 낙상을 감지하며, 카메라 없이도 실시간 안전 모니터링이 가능합니다.

    ⚡ 골든타임 대응 시스템
    화장실 내 낙상 및 이상 상황 발생 시 보호자와 관리자에게 즉시 알림을 전송하여 빠른 초기 대응을 지원합니다.

    🧠 AI 기반 실시간 분석
    DSP 신호 처리와 좌표·속도 계산 기술을 통해 사용자의 상태를 분석하며, 독거노인·요양시설 환경에 최적화된 스마트 안전 솔루션을 제공합니다.`,
    date: '2025년 7월 ~ 2025 8월',
    teamSize: ['기획', '파이썬 서버', '프론트엔드 개발'],
    techTags: ['millimeter Wave', 'Hardware', 'Software'],
  },
  {
    id: 3,
    number: '03',
    imageSrc: '/imgs/festival.webp',
    imageAlt: 'KNU Festival Web Thumnail',
    category: '강원대학교 축제 웹사이트',
    title: 'KNU Festival Web',
    description: `강원대학교 축제 정보를 한곳에서 쉽고 빠르게 확인할 수 있도록 제작한 모바일 중심 축제 웹 플랫폼입니다.

    📅 축제 통합 정보 플랫폼
    타임테이블, 부스 정보, 행사 일정, 커뮤니티 기능 등을 제공하여 학생과 방문객이 축제를 더욱 편리하게 즐길 수 있도록 구성했습니다.

    📱 모바일 최적화 & 감성 UI
    430px 기반 모바일 퍼스트 디자인과 글래스모피즘 UI, 순차 애니메이션 효과를 적용하여 축제 분위기를 직관적이고 감각적으로 표현했습니다.

    ⚡ 실제 배포 및 운영 경험
    Vercel 기반 프론트엔드 배포와 HTTPS, CORS, OAuth Redirect URI, 모바일 환경 이슈 등을 직접 해결하며 실제 서비스 운영 경험을 쌓았습니다.`,
    date: '2025년 3월 ~ 2025 9월',
    teamSize: ['팀장', '배포', '프론트엔드 개발'],
    github: 'https://knu2025festival.com/',
    techTags: ['React', 'Kakao Login', 'vercel', 'interation'],
  },
]
const projects2 = [
  {
    id: 4,
    leftNumber: '04',
    leftCategory: 'Desktop 일정관리',
    leftTitle: 'Mooda(개발중)',
    imageSrc1:
      'https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1200',
    imageAlt1: 'Mooda Project Thumbnail',

    rightNumber: '05',
    rightCategory: 'AI 이삿짐 견적 서비스',
    rightTitle: 'Fit Truck(개발중)',
    imageSrc2: '/imgs/issajjim.webp',
    imageAlt2: 'issajjim Project Thumbnail',
  },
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
