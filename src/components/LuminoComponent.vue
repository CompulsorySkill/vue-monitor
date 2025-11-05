<template>
  <div ref="containerRef" class="lumino-container">
    <div class="controls">
      <button @click="addWidget" class="control-btn">添加Widget</button>
      <button @click="removeLastWidget" class="control-btn">移除最后一个Widget</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { GridLayout, Widget } from '@lumino/widgets';
import { UUID } from '@lumino/coreutils';

// 容器引用
const containerRef = ref<HTMLElement>();

// Lumino相关实例
let gridLayout: GridLayout;
let containerWidget: Widget;
let widgets: Widget[] = [];

// 创建示例widget
const createWidget = (title: string, color: string): Widget => {
  const widget = new Widget();
  widget.id = UUID.uuid4();
  widget.title.label = title;
  widget.title.closable = true;

  // 设置widget样式
  widget.addClass('lumino-widget');
  widget.node.style.backgroundColor = color;
  widget.node.style.padding = '20px';
  widget.node.style.borderRadius = '8px';
  widget.node.style.boxShadow = '0 2px 8px rgba(0,0,0,0.1)';
  widget.node.style.margin = '5px';

  // 添加内容
  const content = document.createElement('div');
  content.innerHTML = `
    <h3 style="margin: 0 0 10px 0; color: #333;">${title}</h3>
    <p style="margin: 0; color: #666;">这是一个示例widget内容</p>
    <small style="color: #999;">ID: ${widget.id}</small>
  `;
  widget.node.appendChild(content);

  // 处理关闭事件
  widget.title.changed.connect(() => {
    if (widget.isDisposed) {
      console.log(`Widget ${widget.title.label} 已被关闭`);
      const index = widgets.indexOf(widget);
      if (index > -1) {
        widgets.splice(index, 1);
      }
    }
  });

  return widget;
};

// 添加widget
const addWidget = () => {
  const newWidget = createWidget(`Widget ${widgets.length + 1}`, getRandomColor());
  gridLayout.addWidget(newWidget);
  widgets.push(newWidget);
  containerWidget.update();
};

// 移除最后一个widget
const removeLastWidget = () => {
  if (widgets.length > 0) {
    const lastWidget = widgets[widgets.length - 1];
    if (lastWidget) {
      lastWidget.dispose();
      widgets.pop();
      containerWidget.update();
    }
  }
};

// 获取随机颜色
const getRandomColor = (): string => {
  const colors = [
    '#e3f2fd',
    '#f3e5f5',
    '#e8f5e8',
    '#fff3e0',
    '#ffebee',
    '#fce4ec',
    '#f3e5f5',
    '#ede7f6',
    '#e8eaf6',
    '#e3f2fd',
    '#e1f5fe',
    '#e0f2f1',
    '#e8f5e8',
    '#f1f8e9',
    '#f9fbe7',
    '#fffde7',
  ];
  const randomIndex = Math.floor(Math.random() * colors.length);
  return colors[randomIndex]!;
};

// 初始化GridLayout
const initializeGridLayout = () => {
  if (!containerRef.value) return;

  // 创建GridLayout
  gridLayout = new GridLayout();

  // 创建容器widget
  containerWidget = new Widget();
  containerWidget.layout = gridLayout;
  containerWidget.addClass('lumino-grid-container');

  // 设置容器样式
  containerWidget.node.style.width = '100%';
  containerWidget.node.style.height = '500px';
  containerWidget.node.style.border = '1px solid #ddd';
  containerWidget.node.style.borderRadius = '8px';
  containerWidget.node.style.overflow = 'hidden';
  containerWidget.node.style.marginTop = '20px';

  // 创建初始widgets
  const initialWidgets = [
    createWidget('Widget 1', '#e3f2fd'),
    createWidget('Widget 2', '#f3e5f5'),
    createWidget('Widget 3', '#e8f5e8'),
    createWidget('Widget 4', '#fff3e0'),
  ];

  // 将widgets添加到grid layout中
  initialWidgets.forEach(widget => {
    gridLayout.addWidget(widget);
    widgets.push(widget);
  });

  // 将容器添加到DOM
  const containerNode = containerRef.value;
  const controls = containerNode.querySelector('.controls');
  if (controls) {
    containerNode.insertBefore(containerWidget.node, controls.nextSibling);
  } else {
    containerNode.appendChild(containerWidget.node);
  }

  // 更新布局
  containerWidget.update();
};

// 清理资源
const cleanup = () => {
  if (gridLayout) {
    widgets.forEach(widget => {
      if (!widget.isDisposed) {
        widget.dispose();
      }
    });
    widgets = [];
  }
};

onMounted(() => {
  initializeGridLayout();
});

onBeforeUnmount(() => {
  cleanup();
});
</script>

<style scoped>
.lumino-container {
  width: 100%;
  height: 100%;
  padding: 20px;
  background-color: #f8f9fa;
}

.controls {
  margin-bottom: 20px;
  display: flex;
  gap: 10px;
}

.control-btn {
  padding: 8px 16px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

.control-btn:hover {
  background-color: #0056b3;
}

.control-btn:active {
  transform: translateY(1px);
}

:deep(.lumino-grid-container) {
  background-color: white;
}

:deep(.lumino-widget) {
  border: 1px solid #e0e0e0;
  transition: all 0.3s ease;
  min-height: 120px;
}

:deep(.lumino-widget:hover) {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

:deep(.lm-Widget) {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

:deep(.lm-TabBar) {
  background-color: #f5f5f5;
  border-bottom: 1px solid #ddd;
}

:deep(.lm-TabBar-tab) {
  background-color: #e9ecef;
  border: 1px solid #dee2e6;
  border-bottom: none;
  padding: 6px 12px;
  margin-right: 2px;
  border-radius: 4px 4px 0 0;
}

:deep(.lm-TabBar-tab.lm-mod-current) {
  background-color: white;
  border-bottom: 1px solid white;
}
</style>
