<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue';
import Highcharts from 'highcharts';

// 设置 Highcharts 全局配置
Highcharts.setOptions({
  lang: {
    decimalPoint: '.',
    thousandsSep: ',',
    locale: 'zh-CN',
  },
  credits: {
    enabled: false,
  },
  boost: {
    enabled: true,
    useGPUTranslations: true,
  },
  chart: {
    animation: false,
  },
});

interface Props {
  data: Array<{ frequency: number; value: number }>;
  width?: number;
  height?: number;
}

const props = withDefaults(defineProps<Props>(), {
  width: 1000,
  height: 500,
});

const chartContainer = ref<HTMLElement | null>(null);
let chart: Highcharts.Chart | null = null;
let detailChart: Highcharts.Chart | null = null;

// 生成主图表数据
const generateMasterData = () => {
  return props.data.map(point => [point.frequency, point.value]);
};

// 生成详细图表数据（基于主图表的选择范围）
const generateDetailData = (min: number, max: number) => {
  return props.data
    .filter(point => point.frequency >= min && point.frequency <= max)
    .map(point => [point.frequency, point.value]);
};

// 初始化图表
const initChart = () => {
  if (!chartContainer.value) return;

  // 销毁现有图表
  if (chart) {
    chart.destroy();
  }

  const initialData = generateMasterData();

  chart = Highcharts.chart(chartContainer.value, {
    chart: {
      zoomType: 'x',
      height: props.height,
      width: props.width,
    },
    title: {
      text: '实时监控数据 - Master-Detail 图表',
      align: 'left',
    },
    subtitle: {
      text: '点击并拖动主图表区域以查看详细数据',
      align: 'left',
    },
    xAxis: {
      type: 'linear',
      crosshair: true,
      labels: {
        format: '{value:.1f}',
      },
    },
    yAxis: {
      title: {
        text: '数值',
      },
      labels: {
        format: '{value:.1f}',
      },
    },
    tooltip: {
      shared: true,
      valueDecimals: 2,
    },
    plotOptions: {
      series: {
        marker: {
          enabled: false,
        },
      },
    },
    series: [
      {
        type: 'line',
        name: '监控数据',
        data: initialData,
        color: '#2c5aa0',
        lineWidth: 1,
      },
    ],
  } as Highcharts.Options);

  // 添加选择事件监听器
  chart.update({
    chart: {
      events: {
        selection: function (event: any) {
          if (event.xAxis && event.xAxis[0]) {
            const min = event.xAxis[0].min;
            const max = event.xAxis[0].max;

            // 更新详细图表
            updateDetailChart(min, max);

            // 阻止默认的缩放行为
            event.preventDefault();
            return false;
          }
          return true;
        },
      },
    },
  });
};

// 更新详细图表
const updateDetailChart = (min: number, max: number) => {
  if (!chart) return;

  const detailData = generateDetailData(min, max);

  // 检查是否已经存在详细图表
  const existingDetailChart = document.getElementById('detail-chart');
  if (existingDetailChart) {
    existingDetailChart.remove();
  }

  // 创建详细图表容器
  const detailContainer = document.createElement('div');
  detailContainer.id = 'detail-chart';
  detailContainer.style.marginTop = '20px';
  chartContainer.value?.parentNode?.appendChild(detailContainer);

  // 销毁现有详细图表
  if (detailChart) {
    detailChart.destroy();
  }

  // 创建详细图表
  detailChart = Highcharts.chart(detailContainer, {
    chart: {
      type: 'line',
      height: 300,
      width: props.width,
    },
    title: {
      text: `详细数据 (${min.toFixed(2)} - ${max.toFixed(2)})`,
      align: 'left',
    },
    xAxis: {
      type: 'linear',
      min: min,
      max: max,
      labels: {
        format: '{value:.1f}',
      },
    },
    yAxis: {
      title: {
        text: '数值',
      },
      labels: {
        format: '{value:.1f}',
      },
    },
    tooltip: {
      valueDecimals: 2,
    },
    series: [
      {
        name: '详细数据',
        data: detailData,
        color: '#e74c3c',
        lineWidth: 2,
        marker: {
          enabled: true,
          radius: 3,
        },
      },
    ],
  } as Highcharts.Options);
};

// 更新图表数据
const updateChartData = () => {
  if (!chart) return;

  const newData = generateMasterData();

  if (chart.series[0]) {
    chart.series[0].update({
      data: newData,
    } as Highcharts.SeriesOptionsType);
  }
};

// 监听数据变化
watch(
  () => props.data,
  () => {
    nextTick(() => {
      updateChartData();
    });
  },
  { deep: true },
);

onMounted(() => {
  nextTick(() => {
    initChart();
  });
});

onUnmounted(() => {
  if (chart) {
    chart.destroy();
  }
  if (detailChart) {
    detailChart.destroy();
  }
});
</script>

<template>
  <div>
    <div ref="chartContainer" class="chart-container"></div>
  </div>
</template>

<style scoped>
.chart-container {
  margin: 0 auto;
}
</style>
