<template>
  <div id="stars" ref="stars"></div>
</template>

<script lang="ts">
export default {
  name: "Stars",
};
</script>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from "vue";

const stars = ref<HTMLDivElement | null>(null);
let timer: number | null = null;

function starsCreate() {
  if (stars.value) {
    for (let i = 1; i <= 16; i++) {
      // 每个星星添加随机延迟（0-500ms），避免同时出现
      const delay = Math.random() * 500;
      setTimeout(() => {
        if (!stars.value) return;

        const star = document.createElement("div");
        star.className = "star";

        // 随机位置
        star.style.left = `${Math.random() * 100}%`;
        star.style.top = `${Math.random() * 80}%`;

        // 随机大小 (2-6px)
        const size = Math.random() * 4 + 2;
        star.style.width = `${size}px`;
        star.style.height = `${size}px`;

        // 随机动画时长 (2-4秒) - 更长的周期让闪烁更舒缓
        const duration = Math.random() * 2 + 2;
        star.style.animationDuration = `${duration}s`;

        // 初始透明度为0（用于渐入）
        star.style.opacity = "0";
        // 随机最终亮度
        const finalOpacity = Math.random() * 0.4 + 0.6;

        stars.value.appendChild(star);

        // 触发渐入动画（必须在DOM更新后）
        setTimeout(() => {
          star.style.opacity = `${finalOpacity}`;
        }, 10);

        // 动画结束后淡出并移除
        setTimeout(() => {
          if (star.parentNode) {
            star.style.opacity = "0";
            setTimeout(() => star.remove(), 800); // 更长的淡出时间
          }
        }, duration * 1000);
      }, delay);
    }
  }
}

onMounted(() => {
  starsCreate();
  timer = window.setInterval(starsCreate, 2000);
});

onUnmounted(() => {
  if (timer) {
    clearInterval(timer);
  }
});
</script>

<style>
#stars {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
  overflow: hidden;
}

.star {
  position: absolute;
  background-color: rgba(255, 255, 255, 0.9);
  border-radius: 50%;
  box-shadow: 0 0 15px rgba(255, 255, 255, 0.5);
  z-index: 9998;
  /* 延长过渡时间，使透明度变化更平滑 */
  transition: opacity 0.8s ease-in-out, transform 0.5s ease;
  animation: twinkle forwards infinite; /* 循环闪烁 */
  transform: scale(0.5); /* 初始缩小状态 */
}

/* 调整闪烁动画节奏，让变化更平缓 */
@keyframes twinkle {
  0% {
    box-shadow: 0 0 5px rgba(255, 255, 255, 0.3);
    transform: scale(0.8);
  }
  50% {
    box-shadow: 0 0 20px rgba(255, 255, 255, 0.8);
    transform: scale(1);
  }
  100% {
    box-shadow: 0 0 5px rgba(255, 255, 255, 0.3);
    transform: scale(0.8);
  }
}
</style>
