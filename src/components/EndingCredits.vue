<template>
  <section class="scene final-scene">
    <div class="credits-grid">
      <div class="credit-col intro-col">
        <div class="title-credit">
          <h2 class="kor-thank-you">감사합니다</h2>
          <p class="eng-thank-you">THANK YOU FOR WATCHING</p>
        </div>
        <div class="developer-info">
          <h3 class="credit-role">DIRECTOR & DEVELOPER</h3>
          <p class="credit-name">이원형 (Lee Won Hyung)</p>
        </div>
        <div class="return-action">
          <button class="magnetic-btn return-btn" @click="$emit('return')">
            <span class="btn-text">RETURN TO LOBBY</span>
            <div class="btn-line"></div>
          </button>
        </div>
      </div>

      <div class="credit-col list-col">
        <h3 class="section-title">AWARDS</h3>
        <ul class="compact-list">
          <li v-for="(award, index) in awards" :key="index" class="list-item">
            <div class="item-header">
              <span class="item-date">{{ award.date }}</span>
              <span class="item-highlight">{{ award.awardName }}</span>
            </div>
            <div class="item-body">
              <p class="item-main">{{ award.competition }}</p>
              <p class="item-sub">
                {{ award.content }} <span class="item-org">({{ award.host }})</span>
              </p>
            </div>
          </li>
        </ul>
      </div>

      <div class="credit-col list-col">
        <h3 class="section-title">EXPERIENCE</h3>
        <ul class="compact-list">
          <li v-for="(act, index) in activities" :key="index" class="list-item">
            <div class="item-header">
              <span class="item-date">{{ act.period }}</span>
            </div>
            <div class="item-body">
              <p class="item-main">{{ act.title }}</p>
              <p class="item-role">{{ act.role }}</p>
              <ul class="item-bullets">
                <li v-for="(detail, dIdx) in act.details" :key="dIdx">· {{ detail }}</li>
              </ul>
            </div>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
defineEmits(['return'])

const awards = [
  {
    date: '2025.11.18',
    awardName: '장려상',
    competition: 'IT대학 졸업작품 경진대회',
    content: '캡스톤',
    host: '강원대학교',
  },
  {
    date: '2025.11.14',
    awardName: '우수상',
    competition: 'UpStage',
    content: 'N8N을 이용한 대학생활 어시스턴트',
    host: 'Upstage',
  },
  {
    date: '2025.09.08',
    awardName: '우수상',
    competition: '강원 SW중심 대학 SW 페스티벌',
    content: '캡스톤',
    host: '강원대학교, 한림대학교, 한라대학교',
  },
  {
    date: '2025.09.04',
    awardName: '대상 (총장상)',
    competition: '강원대학교 캡스톤 디자인 페스티벌',
    content: '캡스톤',
    host: '강원대학교',
  },
  {
    date: '2025.08.01',
    awardName: '대상 (총장상)',
    competition: '강원대학교 창업 미네르바스쿨',
    content: '밀리미터파 레이더를 활용한 화장실 스마트 안전 감지',
    host: '강원대학교, 강릉원주대학교',
  },
]

const activities = [
  {
    period: '2025.07.07 ~ 2025.08.01',
    title: '인구보건복지협회 강원도지회',
    role: '개발 및 데이터 자동화', // 직책이 비어보이지 않게 임의로 추가했습니다. 원치 않으시면 비워두셔도 됩니다.
    details: ['인구데이터 및 병원 데이터 엑셀 매크로 개발'],
  },
  {
    period: '2024.10.01 ~ 2025.12.31',
    title: '강원대학교 첨단ICT분야 동아리',
    role: '빅데이터-융합보안사업단 소속 메타버스 AI 동아리 부원',
    details: ['X Virtual Bot : 가상의 캐릭터가 하는 SNS', '악성 URL 분류 AI 개발'],
  },
  {
    period: '2024.07.08 ~ 2024.07.26',
    title: '주식회사 아이들',
    role: '프롬프트 엔지니어링 및 앱 검수',
    details: ['어플리케이션 검수 및 오류 발견', 'RAG 및 프롬프트 엔지니어링 공부'],
  },
  {
    period: '2024.07.02 ~ 2024.12.31',
    title: '강원대학교 개발동아리 CURSOR',
    role: 'CURSOR 창설 및 회장',
    details: ['코딩 교육 진행 및 운영'],
  },
]
</script>

<style scoped>
/* 가로 스크롤 레이아웃에 맞춰 높이는 고정, 너비는 화면 꽉 차게 */
.final-scene {
  background-color: #000;
  width: 100vw;
  height: 100vh;
  flex-shrink: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden; /* 영역 밖으로 나가는 요소 숨김 */
}

/* 3단 그리드 레이아웃 */
.credits-grid {
  width: 90%;
  max-width: 1600px;
  height: 80vh; /* 화면 상하 여백 확보 */
  display: grid;
  grid-template-columns: 1fr 1.2fr 1fr; /* 좌측:중앙:우측 비율 설정 */
  gap: 40px;
  align-items: center; /* 전체 세로 중앙 정렬 */
}

/* --- 공통 컬럼 스타일 --- */
.credit-col {
  display: flex;
  flex-direction: column;
  height: 100%;
  justify-content: center; /* 컬럼 내 요소들 세로 중앙 정렬 */
}

/* --- 1열: 타이틀 및 버튼 --- */
.intro-col {
  gap: 40px;
  border-right: 1px solid #1a1a1a;
  padding-right: 40px;
}
.title-credit {
  margin-bottom: 0;
}
.kor-thank-you {
  font-family: 'Noto Sans KR', sans-serif;
  font-size: 3.5rem; /* 글자 크기 살짝 축소 */
  font-weight: 300;
  letter-spacing: 0.5rem;
  margin: 0 0 10px 0;
  color: #fff;
  line-height: 1.2;
}
.eng-thank-you {
  font-family: 'Cinzel', serif;
  font-size: 0.9rem;
  color: #555;
  letter-spacing: 0.4rem;
}
.developer-info {
  display: flex;
  flex-direction: column;
}
.credit-role {
  font-family: 'Cinzel', serif;
  font-size: 0.9rem;
  color: #666;
  letter-spacing: 0.2rem;
  margin-bottom: 10px;
}
.credit-name {
  font-size: 1.2rem;
  font-weight: 300;
  letter-spacing: 0.1rem;
  color: #ddd;
  margin: 0;
}
.return-action {
  margin-top: 20px;
}

/* --- 2, 3열: 리스트 (Awards, Experience) --- */
.list-col {
  justify-content: flex-start; /* 리스트는 위에서부터 정렬 */
  padding-top: 4vh; /* 상단 여백 균형 맞추기 */
}
.section-title {
  font-family: 'Cinzel', serif;
  font-size: 1.2rem;
  color: #888;
  letter-spacing: 0.3rem;
  margin-bottom: 30px;
  border-bottom: 1px solid #222;
  padding-bottom: 10px;
  width: 100%;
}

.compact-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 25px; /* 공간 확보를 위해 간격 조절 */

  /* 화면이 작을 경우 내부에서만 스크롤 되도록 (안전장치) */
  max-height: 60vh;
  overflow-y: auto;
  scrollbar-width: none; /* 파이어폭스 스크롤바 숨김 */
}
.compact-list::-webkit-scrollbar {
  display: none;
} /* 크롬 스크롤바 숨김 */

.list-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.item-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: 'Inter', sans-serif;
  font-size: 0.85rem;
}
.item-date {
  color: #666;
  letter-spacing: 0.05rem;
}
.item-highlight {
  color: #fff;
  font-weight: 700;
  border: 1px solid #444;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 0.75rem;
}

.item-body {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.item-main {
  font-size: 1rem;
  color: #ddd;
  margin: 0;
  font-weight: 400;
}
.item-sub,
.item-role {
  font-size: 0.85rem;
  color: #999;
  margin: 0;
  line-height: 1.4;
}
.item-org {
  color: #555;
}

.item-bullets {
  list-style: none;
  padding: 0;
  margin: 4px 0 0 0;
}
.item-bullets li {
  font-size: 0.8rem;
  color: #777;
  margin-bottom: 2px;
}

/* 해상도가 좁은 태블릿/모바일 환경 대비 (가로 스크롤 사이트라도 반응형 대비는 필요) */
@media (max-width: 1024px) {
  .credits-grid {
    grid-template-columns: 1fr;
    height: auto;
    max-height: 90vh;
    overflow-y: auto;
    gap: 60px;
  }
  .intro-col {
    border-right: none;
    padding-right: 0;
    border-bottom: 1px solid #1a1a1a;
    padding-bottom: 40px;
  }
}
</style>
