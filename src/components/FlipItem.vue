<template>
  <div class="flip-container">
    <div class="flip-card" :class="{ 'flipping': isFlipping }">
      <!-- Top Half (Static Background - Next Value) -->
      <div class="digit-layer top-layer-bg"><span>{{ format(nextValue) }}</span></div>
      
      <!-- Bottom Half (Static Background - Current Value) -->
      <div class="digit-layer bottom-layer-bg"><span>{{ format(currentValue) }}</span></div>
      
      <!-- Front Leaf (Top Half - Current Value - Flips Down) -->
      <div class="digit-layer front-leaf"><span>{{ format(currentValue) }}</span></div>
      
      <!-- Back Leaf (Bottom Half - Next Value - Flips Up/Reveals) -->
      <div class="digit-layer back-leaf"><span>{{ format(nextValue) }}</span></div>
    </div>
    <div class="label">{{ label }}</div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  value: {
    type: Number,
    required: true
  },
  label: {
    type: String,
    required: true
  }
});

const currentValue = ref(props.value);
const nextValue = ref(props.value);
const isFlipping = ref(false);

const format = (v) => v.toString().padStart(2, '0');

watch(() => props.value, (newVal, oldVal) => {
  if (newVal === oldVal) return;
  
  // Set next value and start animation
  nextValue.value = newVal;
  isFlipping.value = true;

  // After animation duration, update current value and stop flipping
  setTimeout(() => {
    currentValue.value = newVal;
    isFlipping.value = false;
  }, 600);
});
</script>

<style scoped>
/* Flip Card Styles */
.flip-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.flip-card {
  position: relative;
  width: 110px;
  height: 140px;
  font-size: 90px;
  font-weight: 700;
  line-height: 140px;
  border-radius: 12px;
  color: #fff;
  perspective: 500px;
  font-family: 'Roboto Mono', monospace;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
  overflow: hidden; /* Ensure rounded corners clip content */
}

.flip-container .label {
  margin-top: 15px;
  font-size: 14px;
  color: #555;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
}

/* Layering System */
.digit-layer {
  position: absolute;
  left: 0;
  width: 100%;
  height: 50%;
  overflow: hidden;
  backface-visibility: hidden;
  background: #333;
}

/* Inner span to handle text alignment */
.digit-layer span {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 200%; /* Double the height of the half-container = Full Card Height */
  width: 100%;
  text-align: center;
}

/* Top Halves */
.top-layer-bg, .front-leaf {
  top: 0;
  border-radius: 12px 12px 0 0;
  z-index: 1; /* Background z-index */
  background: linear-gradient(to bottom, #434343 0%, #2a2a2a 100%);
  border-bottom: 1px solid rgba(0,0,0,0.5);
}

/* Bottom Halves */
.bottom-layer-bg, .back-leaf {
  bottom: 0;
  border-radius: 0 0 12px 12px;
  z-index: 0;
  background: linear-gradient(to bottom, #3a3a3a 0%, #222 100%);
  border-top: 1px solid rgba(255,255,255,0.1);
}

.bottom-layer-bg span, .back-leaf span {
  margin-top: -70px; /* Shift up by half height (140px / 2) */
}

/* Specific Layer Order & Visibility */

/* 1. Top Background (Next Value) - Sits behind everything at the top */
.top-layer-bg {
  z-index: 1;
}

/* 2. Bottom Background (Current Value) - Sits behind everything at the bottom */
.bottom-layer-bg {
  z-index: 1;
}

/* 3. Front Leaf (Current Top) - The one that flips down */
.front-leaf {
  z-index: 2;
  transform-origin: bottom center;
  backface-visibility: hidden; /* Hide when flipped */
}

/* 4. Back Leaf (Next Bottom) - The one that is revealed */
.back-leaf {
  z-index: 2;
  transform-origin: top center;
  transform: rotateX(90deg); /* Start hidden (perpendicular) */
  backface-visibility: hidden;
}

/* Animation */
.flip-card.flipping .front-leaf {
  animation: flip-down-front 0.6s ease-in-out forwards;
}

.flip-card.flipping .back-leaf {
  animation: flip-up-back 0.6s ease-in-out forwards;
}

@keyframes flip-down-front {
  0% { transform: rotateX(0deg); }
  100% { transform: rotateX(-180deg); }
}

@keyframes flip-up-back {
  0% { transform: rotateX(90deg); }
  100% { transform: rotateX(0deg); }
}
</style>
