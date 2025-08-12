<template>
  <Mask/>
  <Moon/>
  <Sky/>
  <Stars/>
  <Meteor/>
  <Cloud :op="1" :posLeft="0"  :posBottom="0"/>
  <Cloud :op="0.5" :posLeft="800" :posBottom="75"/>
  <Cloud :op="0.1" :posLeft="400"  :posBottom="50"/>
</template>

<script lang="ts">
import Cloud from './components/Cloud.vue';
import Mask from './components/Mask.vue';
import Moon from './components/Moon.vue';
import Sky from './components/Sky.vue';
import Stars from './components/Stars.vue';
import Meteor from './components/Meteor.vue';

export default {
  name: 'App',
  components: {
    Mask,Moon,Sky,Stars,Cloud,Meteor
  }
}
</script>

<!-- <script setup lang="ts">

</script> -->

<style>
  *{
    padding: 0;
    margin: 0;
  }

  html,body{
    width: 100%;
    height: 100%;
    min-width: 1000px;
    min-height: 400px;
    overflow: hidden;
  }
</style>
