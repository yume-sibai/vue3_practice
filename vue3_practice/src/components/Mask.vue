<template>
  <div id="mask"></div>
</template>

<script lang="ts">
export default {
    name:'Mask'
}
</script>

<style scoped>
    #mask{
        position: absolute;
        left: 0;
        right: 0;
        top: 0;
        bottom: 0;
        background-color: rgba(0, 0, 0, 0.8);
        width: 100%;
        height: 100%;
        z-index: 999;
    }
</style>