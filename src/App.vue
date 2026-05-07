<template>
  <div class="container">
    <a-card class="main-card" :bordered="false" hoverable>
      <h1 class="title">启动倒计时</h1>
      
      <!-- 倒计时显示区域 -->
      <div class="timer-display">
        <FlipItem :value="hours" label="时" />
        <div class="separator">:</div>
        <FlipItem :value="minutes" label="分" />
        <div class="separator">:</div>
        <FlipItem :value="seconds" label="秒" />
      </div>

      <!-- 控制区域 -->
      <div class="controls">
        <div class="input-section" v-if="status === 'idle'">
          <span class="label">设置时长:</span>
          <a-input-number v-model:value="inputMinutes" :min="1" :max="9999999" size="large" class="time-input" />
          <span class="unit">分钟</span>
        </div>

        <div class="button-group">
          <a-button type="primary" size="large" @click="startTimer" v-if="status === 'idle' || status === 'paused'">
            {{ status === 'paused' ? '继续' : '开始' }}
          </a-button>
          <a-button type="primary" danger size="large" @click="pauseTimer" v-if="status === 'running'">
            暂停
          </a-button>
          <a-button size="large" @click="resetTimer" :disabled="status === 'idle'">
            重置
          </a-button>
        </div>
      </div>
    </a-card>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue';
import { message } from 'ant-design-vue';
import FlipItem from './components/FlipItem.vue';

const status = ref('idle'); // idle, running, paused
const inputMinutes = ref(1);
const remainingSeconds = ref(0);
let timerInterval = null;

const hours = computed(() => Math.floor(remainingSeconds.value / 3600));
const minutes = computed(() => Math.floor((remainingSeconds.value % 3600) / 60));
const seconds = computed(() => remainingSeconds.value % 60);

const startTimer = () => {
  if (status.value === 'idle') {
    if (!inputMinutes.value || inputMinutes.value <= 0) {
      message.warning('请设置有效的时间');
      return;
    }
    remainingSeconds.value = Math.floor(inputMinutes.value * 60);
  }
  
  status.value = 'running';
  message.success('计时开始');
  
  if (timerInterval) clearInterval(timerInterval);
  
  timerInterval = setInterval(() => {
    if (remainingSeconds.value > 0) {
      remainingSeconds.value--;
    } else {
      finishTimer();
    }
  }, 1000);
};

const pauseTimer = () => {
  status.value = 'paused';
  clearInterval(timerInterval);
  message.info('计时已暂停');
};

const resetTimer = () => {
  status.value = 'idle';
  clearInterval(timerInterval);
  remainingSeconds.value = 0;
};

const finishTimer = () => {
  status.value = 'idle';
  clearInterval(timerInterval);
  message.success('倒计时结束！');
};

onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval);
});
</script>

<style>
body {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.container {
  width: 100%;
  max-width: 800px;
  padding: 20px;
}

.main-card {
  text-align: center;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.title {
  color: #1890ff;
  margin-bottom: 40px;
  font-weight: 700;
  font-size: 36px;
  letter-spacing: 1px;
  text-shadow: 0 2px 4px rgba(24, 144, 255, 0.1);
}

.timer-display {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  margin-bottom: 50px;
  gap: 20px;
}

.separator {
  font-size: 60px;
  font-weight: 300;
  color: #333;
  line-height: 1.2;
  margin-top: 24px;
  opacity: 0.8;
}

.controls {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 25px;
}

.input-section {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
}

.input-section .label {
  font-weight: 600;
  color: #555;
}

.time-input {
  width: 120px;
}

.unit {
  color: #888;
}

.button-group {
  display: flex;
  gap: 15px;
}

/* Hover effects */
.main-card:hover {
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
}

/* Responsive */
@media (max-width: 600px) {
  :deep(.flip-card) {
    width: 60px;
    height: 80px;
    font-size: 40px;
  }
  
  /* Adjust bottom half offset for smaller height (80px / 2 = 40px) */
  :deep(.bottom-layer-bg span), 
  :deep(.back-leaf span) {
    margin-top: -40px;
  }

  .separator { 
    font-size: 40px; 
    margin-top: 15px; /* Adjusted alignment */
  }
  
  .title { 
    font-size: 28px; 
    margin-bottom: 30px; 
  }
  
  .button-group {
    gap: 10px;
  }
}
</style>
