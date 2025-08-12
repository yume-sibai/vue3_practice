<template>
  <div id="Cloud-Container" ref="cloudContainer">
    <div class="cloud cloud-1"></div>
    <div class="cloud cloud-2"></div>
    <div class="cloud cloud-3"></div>
  </div>
</template>

<script lang="ts">
import { onMounted, ref } from "vue";
export default {
  name: "Cloud",
  props: ["op", "posLeft",'posBottom'],
  setup(props) {
    const cloudContainer = ref<HTMLDivElement | null>(null);
    onMounted(() => {
      if(cloudContainer.value){
        cloudContainer.value.style.opacity = props.op
        cloudContainer.value.style.left = `${props.posLeft}px`
        cloudContainer.value.style.bottom = `${-props.posBottom}px`
      }
    });

    return { cloudContainer };
  },
};
</script>

<style scoped>
#Cloud-Container{
  position: fixed;
  left: 0;
  bottom: 0;
  width: 100%;
  z-index: 10000;
}
.cloud {
  position: absolute;
  background-color: #fff;
  --opacity: 1;
}

.cloud-1 {
  bottom: 210px;
  left: -100px;
  z-index: 1000;
  opacity: 1;
  transform: scale(1.5);
}
.cloud-1::after {
  content: "";
  position: absolute;
  bottom: -250px;
  left: 200px;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}
.cloud-1::before {
  content: "";
  position: absolute;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}
.cloud-2 {
  right: 350px;
  bottom: 100px;
  z-index: 1000;
}

.cloud-2::after {
  content: "";
  position: absolute;
  bottom: -250px;
  left: 100px;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}
.cloud-2::before {
  content: "";
  position: absolute;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}

.cloud-3 {
  left: 220px;
  bottom: 50px;
  z-index: 999;
}
.cloud-3::after {
  content: "";
  position: absolute;
  bottom: -250px;
  left: 100px;
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}
.cloud-3::before {
  content: "";
  position: absolute;
  bottom: -200px;
  left: 300px;
  width: 300px;
  height: 250px;
  border-radius: 50%;
  background: linear-gradient(
    to bottom,
    rgba(255, 255, 255, 1) 50%,
    transparent 10%
  );
}
</style>