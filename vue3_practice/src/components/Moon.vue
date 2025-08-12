<template>
  <div id="moon"></div>
</template>

<script lang="ts">
export default {
    name:'Moon'
}
</script>

<style scoped>
  #moon{
    position: absolute;
    top: 50px;
    right: 150px;
    width: 150px;
    height: 150px;
    border-radius: 50%;
    background-color: rgba(251, 255, 25, .9);
    box-shadow: 0 0 20px rgba(251, 255, 25, .5);
    z-index: 9999;
  }
</style>