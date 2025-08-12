<template>
  <div id="meteor-container" ref="meteors"></div>
</template>

<script lang="ts">
export default {
  name:"Meteor"
}
</script>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from "vue";

const meteors = ref<HTMLDivElement | null>(null);
let timer: number | null = null;

function animationMeteor(meteor: HTMLElement) {
  const startLeft = parseFloat(meteor.style.left);
  const startTop = parseFloat(meteor.style.top);

  // 1. 增加移动距离（原20-30% → 改为50-150%）
  const distance = Math.random() * 10 + 20; 
  // 2. 缩短动画时长（原200-300ms → 改为100-300ms）
  const duration = Math.random() * 1000 + 2000; 
  const startTime = performance.now();
  const fadeInDuration = 1000;

  function updatAnimation(currentTime: number) {
    // 3. 修复进度计算错误（原代码重复除以duration，导致进度异常）
    const elapsed = currentTime - startTime; // 正确：已运行的毫秒数
    const progress = Math.min(elapsed / duration, 1); // 进度 = 已运行时间 / 总时长
    const opacity = 1 - progress;

    // 4. 增加X轴移动幅度（让横向速度更快，匹配45度角视觉）
    meteor.style.left = `${startLeft - distance * progress}%`; 
    meteor.style.top = `${startTop + distance * progress}%`;

    if(elapsed <= fadeInDuration){
      meteor.style.animation=`enterMeteor ${fadeInDuration/1000}s`
    }
    else{
      meteor.style.opacity = opacity.toString();
    }

    if (progress < 1) {
      requestAnimationFrame(updatAnimation);
    } else {
      meteor.remove();
    }
  }

  requestAnimationFrame(updatAnimation);
}

function meteorCreate() {
  if (meteors.value) {
    for (let i = 1; i <= 4; i++) {
      const delay = Math.random() * 1500;

      const meteor = document.createElement("div");
      meteor.className = "meteor";

      // 5. 限制初始位置在顶部/右侧（避免从屏幕中间开始，让移动距离更完整）
      meteor.style.left = `${20 + Math.random() * 70}%`; // 右侧30%-100%出现
      meteor.style.top = `${Math.random() * 50}%`; // 顶部0%-40%出现

      // 随机长度
      const tailLength = Math.random() * 50 + 50;
      meteor.style.setProperty("--tail-length", `${tailLength}px`);

      // 随机亮度
      const brightness = Math.random() * 0.2 + 0.6;
      meteor.style.setProperty("--brightness", `${brightness}`);
      

      setTimeout(() => {
        if(meteors.value){
          meteors.value.appendChild(meteor);
          animationMeteor(meteor);
        }
      }, delay);
    }
  }
}

onMounted(() => {
  meteorCreate();
  //缩短生成间隔（原3000ms → 2000ms，流星更密集，增强速度感）
  timer = window.setInterval(() => {
    meteorCreate();
  }, 2000);
});

// 补充：组件卸载时清理定时器，避免内存泄漏
onUnmounted(() => {
  if (timer) clearInterval(timer);
});
</script>

<style>
#meteor-container {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
  overflow: hidden;
}

.meteor {
  position: absolute;
  opacity: 1;
  z-index: 10000;
  --tail-length: 60px;
  --brightness: 0.8;
}

.meteor::after {
  content: "";
  display: block;
  border: solid;
  border-width: 2px 0 2px var(--tail-length);
  border-color: transparent transparent transparent
    rgba(255, 255, 255, var(--brightness));
  border-radius: 2px 0 0 2px;
  transform: rotate(-45deg);
  transform-origin: 0 0 0;
  box-shadow: 0 0 20px rgba(255, 255, 255, var(--brightness) * 0.5);
}

@keyframes enterMeteor{
  0%{
    opacity: 0;
  }
  50%{
    opacity: var(--brightness/2);
  }
  100%{
    opacity: var(--brightness);
  }
}
</style>