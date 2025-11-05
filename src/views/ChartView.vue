<script setup lang="ts">
import { ref, onMounted } from 'vue';
import ChartComponent from '../components/ChartComponent.vue';

// 模拟实时数据
const chartData = ref<Array<{ frequency: number; value: number }>>([]);

// 生成初始数据
const generateData = (): Array<{ frequency: number; value: number }> => {
  const data: Array<{ frequency: number; value: number }> = [];
  for (let i = 0; i < 1000; i++) {
    data.push({ frequency: i, value: 4 * Math.sin(i / 10) + Math.random() * 4 - 2 });
  }
  return data;
};

const updateDataPoint = () => {
  chartData.value = generateData();
};

onMounted(() => {
  // 初始化数据
  chartData.value = generateData();

  // 模拟实时数据更新
  setInterval(() => {
    updateDataPoint();
  }, 1000 / 10);
});
</script>

<template>
  <div class="chart-view">
    <h1>折线图</h1>
    <p class="description">这是一个使用 Highcharts 绘制的实时更新折线图示例。</p>
    <div class="chart-wrapper">
      <ChartComponent :data="chartData" :width="1000" :height="500" />
    </div>
  </div>
</template>

<style scoped>
.chart-view {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  color: #2c3e50;
  margin-bottom: 0.5rem;
  text-align: center;
}

.description {
  color: #666;
  text-align: center;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.chart-wrapper {
  margin: 2rem 0;
  display: flex;
  justify-content: center;
}
</style>
