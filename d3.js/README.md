# D3.js 可视化演示项目

这个文件夹包含了3个D3.js可视化演示界面，展示了如何使用D3.js进行知识图谱数据可视化。

## 文件说明

### 1. `1-knowledge-graph.html` - 知识图谱网络图可视化
- **功能**: 交互式网络图，展示知识图谱的节点和链接关系
- **特点**:
  - 力导向布局自动排列节点
  - 支持节点拖拽
  - 鼠标悬停显示节点详情
  - 节点类型筛选
  - 缩放和平移功能
- **使用的D3.js功能**:
  - `d3.forceSimulation()` - 力导向图布局
  - `d3.zoom()` - 缩放和平移
  - `d3.drag()` - 节点拖拽

### 2. `2-statistics-chart.html` - 统计图表可视化
- **功能**: 展示节点类型分布的柱状图和饼图
- **特点**:
  - 柱状图显示各类型节点数量
  - 饼图显示节点类型占比
  - 支持切换不同数据集（FILAH/TROUT/Journalist）
  - 平滑的动画过渡效果
- **使用的D3.js功能**:
  - `d3.scaleBand()` - 柱状图比例尺
  - `d3.pie()` - 饼图生成器
  - `d3.arc()` - 饼图路径生成
  - `transition()` - 动画过渡

### 3. `3-comparison-view.html` - 数据集对比可视化
- **功能**: 对比不同数据集（FILAH vs TROUT vs Journalist）的统计信息
- **特点**:
  - 并排显示各数据集的统计数字
  - 雷达图展示节点类型分布
  - 对比柱状图显示差异
  - 自动计算数据差异
- **使用的D3.js功能**:
  - `d3.lineRadial()` - 雷达图路径
  - 多数据集同时可视化
  - 自定义极坐标系统

## 使用方法

### 前置要求
1. 确保以下JSON文件在同一目录或父目录中：
   - `FILAH.json`
   - `TROUT.json`
   - `journalist.json`

2. 使用本地Web服务器打开（避免CORS问题）：
   ```bash
   # 使用Python
   python -m http.server 8000
   
   # 或使用Node.js
   npx http-server
   ```

3. 在浏览器中访问：
   - `http://localhost:8000/d3.js/1-knowledge-graph.html`
   - `http://localhost:8000/d3.js/2-statistics-chart.html`
   - `http://localhost:8000/d3.js/3-comparison-view.html`

### 如果没有数据文件
如果数据文件不在同一目录，页面会使用模拟数据进行演示，功能完全正常。

## D3.js 核心概念演示

### 1. 数据绑定 (Data Binding)
```javascript
d3.selectAll("circle")
    .data(nodes)
    .enter()
    .append("circle")
```

### 2. 比例尺 (Scales)
```javascript
const xScale = d3.scaleBand()
    .domain(data.map(d => d.type))
    .range([0, width]);
```

### 3. 力导向布局 (Force Layout)
```javascript
const simulation = d3.forceSimulation(nodes)
    .force("link", d3.forceLink(links))
    .force("charge", d3.forceManyBody());
```

### 4. 动画过渡 (Transitions)
```javascript
.attr("height", 0)
.transition()
.duration(1000)
.attr("height", d => height - yScale(d.count));
```

## 技术栈

- **D3.js v7**: 数据可视化库
- **HTML5/CSS3**: 页面结构和样式
- **JavaScript ES6+**: 交互逻辑

## 学习资源

- [D3.js 官方文档](https://d3js.org/)
- [D3.js 教程](https://observablehq.com/@d3/learn-d3)
- [D3.js Gallery](https://observablehq.com/@d3/gallery)

## 扩展建议

1. **添加更多交互功能**:
   - 节点搜索
   - 路径查找
   - 社区检测

2. **优化性能**:
   - 使用Web Workers处理大数据
   - 实现虚拟滚动
   - 使用Canvas替代SVG（大数据量时）

3. **增强可视化**:
   - 添加时间轴动画
   - 地理信息可视化
   - 3D可视化

## 注意事项

- 大数据集可能需要性能优化
- 某些浏览器可能需要启用本地文件访问权限
- 建议使用现代浏览器（Chrome, Firefox, Edge）

## 作者

VAST Challenge 2025 C2 项目

## 许可证

本项目用于学术研究和教育目的。


