<template>
  <Teleport to="body">
    <Transition name="modal-fade">
      <div v-if="isOpen" class="modal-overlay" @click.self="close">
        <div class="modal-content">
          <button class="close-btn" @click="close">
            <svg
              viewBox="0 0 24 24"
              width="24"
              height="24"
              stroke="currentColor"
              stroke-width="2"
              fill="none"
            >
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>

          <div v-if="project.imageSrc" class="modal-cover">
            <img :src="project.imageSrc" :alt="project.imageAlt" />
          </div>

          <div class="modal-body">
            <h1 class="modal-title">{{ project.title }}</h1>

            <div class="properties-grid">
              <div class="prop-row">
                <span class="prop-label">📅 Date</span>
                <span class="prop-value">{{ project.date || '202X년 X월 ~ 202X년 X월' }}</span>
              </div>
              <div class="prop-row">
                <span class="prop-label">🏷️ 태그</span>
                <div class="prop-value tags">
                  <span class="tag pill-red">Project</span>
                  <span v-if="project.category" class="tag pill-default">{{
                    project.category
                  }}</span>
                </div>
              </div>
              <div class="prop-row">
                <span class="prop-label">👥 인원(역할)</span>
                <div class="prop-value tags">
                  <template v-if="Array.isArray(project.teamSize)">
                    <span
                      v-for="(item, index) in project.teamSize"
                      :key="index"
                      class="tag pill-purple"
                    >
                      {{ item }}
                    </span>
                  </template>

                  <template v-else>
                    <span class="tag pill-purple">{{ project.teamSize || '개인/팀' }}</span>
                  </template>
                </div>
              </div>
              <div class="prop-row">
                <span class="prop-label">🔗 Github</span>
                <a :href="project.github" target="_blank" class="prop-value link">
                  {{
                    project.github
                      ? project.github.replace('https://', '')
                      : 'github.com/username/repo'
                  }}
                </a>
              </div>
              <div class="prop-row">
                <span class="prop-label">🛠 언어 및 프레임워크</span>
                <div class="prop-value tags">
                  <span v-for="tech in project.techTags" :key="tech" class="tag pill-yellow">{{
                    tech
                  }}</span>
                </div>
              </div>
            </div>

            <hr class="divider" />

            <div class="desc-content">
              <p>{{ project.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  isOpen: {
    type: Boolean,
    required: true,
  },
  project: {
    type: Object,
    default: () => ({}),
  },
})

const emit = defineEmits(['close'])

const close = () => {
  emit('close')
}

// 모달이 열렸을 때 배경 스크롤 방지
watch(
  () => props.isOpen,
  (newVal) => {
    if (newVal) {
      document.body.style.overflow = 'hidden'
    } else {
      document.body.style.overflow = ''
    }
  },
)
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 500;
  cursor: default; /* 오버레이에서는 기본 커서 복구 */
}

.modal-content {
  background-color: #191919; /* 노션 다크모드 배경색과 유사하게 설정 */
  width: 90vw;
  max-width: 900px;
  height: 85vh;
  border-radius: 12px;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  color: #e0e0e0;
}

/* 닫기 버튼 */
.close-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.5);
  border: none;
  color: #fff;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  z-index: 10;
  transition: background 0.2s;
}
.close-btn:hover {
  background: rgba(255, 255, 255, 0.2);
}

.modal-cover {
  width: 100%;
  height: 250px;
}
.modal-cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-body {
  padding: 40px 60px;
}

.modal-title {
  font-family: 'Noto Sans KR', sans-serif;
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 30px;
  color: #ffffff;
}

/* 노션 스타일 Properties Grid */
.properties-grid {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 40px;
}

.prop-row {
  display: flex;
  align-items: center;
}

.prop-label {
  width: 180px;
  color: #9b9a97;
  font-size: 0.95rem;
  display: flex;
  align-items: center;
  gap: 8px;
}

.prop-value {
  flex: 1;
  font-size: 0.95rem;
  color: #d4d4d4;
}

.link {
  color: #5e87c9;
  text-decoration: underline;
  text-underline-offset: 3px;
}
.link:hover {
  color: #79a2e3;
}

/* 태그 칩(Pill) 스타일 */
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.tag {
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.85rem;
  line-height: 1.5;
}
.pill-default {
  background: #333333;
  color: #e0e0e0;
}
.pill-red {
  background: #5c2b29;
  color: #ff9e9e;
}
.pill-purple {
  background: #492f64;
  color: #ce9df9;
}
.pill-blue {
  background: #28456c;
  color: #92bdf6;
}
.pill-yellow {
  background: #594a24;
  color: #f4d27a;
}

.divider {
  border: 0;
  border-top: 1px solid #333;
  margin: 30px 0;
}

.desc-content p {
  white-space: pre-wrap; /* \n 을 실제 줄바꿈으로 렌더링 */
  line-height: 1.8;
  color: #cccccc;
  font-size: 1.05rem;
}

/* 트랜지션 애니메이션 */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

/* 모바일 대응 */
@media (max-width: 768px) {
  .modal-body {
    padding: 30px 20px;
  }
  .prop-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }
  .prop-label {
    width: 100%;
  }
}
</style>
