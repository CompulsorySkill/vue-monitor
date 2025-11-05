<template>
  <div class="lumino-view">
    <h1>Lumino GridLayout 演示</h1>
    <p class="description">这是一个使用Lumino框架的GridLayout组件演示</p>
    <LuminoComponent />
  </div>
</template>

<script setup lang="ts">
import LuminoComponent from '@/components/LuminoComponent.vue';
</script>

<style scoped>
.lumino-view {
  padding: 20px;
  height: 100vh;
  background-color: #f8f9fa;
}

h1 {
  color: #333;
  margin-bottom: 10px;
  text-align: center;
}

.description {
  color: #666;
  text-align: center;
  margin-bottom: 30px;
  font-size: 16px;
}
</style>
