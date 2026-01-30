# 实时可绘制白板 Web 应用

一个功能完整的在线白板工具，支持实时绘制、多种画笔工具、操作历史管理和画布导出功能。界面美观，交互流畅，适用于在线协作、教学演示、创意设计等场景。

### 功能特性

- 🎨 完整工具栏：包含画笔、橡皮擦、清空画布、撤销/重做和保存功能
- ✏️ 画笔自定义：支持调节画笔颜色、粗细和不透明度
- ⏪ 操作历史：多步撤销/重做功能，支持操作回溯
- 📱 响应式设计：适配桌面端和移动端，支持触摸屏操作
- 💾 画布导出：一键保存为PNG格式图片
- 🌐 纯前端实现：无需后端服务，直接在浏览器中运行

### 技术栈

- HTML5 Canvas API
- Tailwind CSS 框架
- Font Awesome 图标库
- 原生 JavaScript (ES6+)

### 快速开始

**【在线体验】**

直接在浏览器中打开 `index.html` 文件即可使用。


**【本地运行】**
1. 克隆项目到本地：
   ```bash
   git clone https://github.com/yourusername/whiteboard-app.git
   ```
2. 进入项目目录：
   ```bash
   cd whiteboard-app
   ```
3. 使用本地服务器打开 `index.html`（推荐使用 VS Code Live Server 或 Python SimpleHTTPServer）

### 浏览器支持
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### 使用说明

1. 选择工具：
   - 画笔：默认工具，用于绘制
   - 橡皮擦：擦除画布内容
   - 清空：清空整个画布
   - 撤销/重做：回退或重做操作
   - 保存：导出画布为PNG图片

2. 调节画笔属性：
   - 颜色选择器：更改画笔颜色
   - 粗细滑块：调节画笔粗细(1-50px)
   - 不透明度滑块：调节画笔透明度(0.1-1.0)

3. 绘制操作：
   - 鼠标左键点击并拖拽进行绘制
   - 在触摸屏上直接触摸绘制

### 项目结构

```
whiteboard-app/
├── index.html          主页面
├── style.css           样式文件
├── script.js           核心逻辑
├── README.md           项目说明文档
└── LICENSE             开源许可证
```

### 贡献指南

欢迎提交 Issue 和 Pull Request 来帮助改进项目：

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request


### 致谢

- [Tailwind CSS](https://tailwindcss.com/) - 用于快速UI开发的实用优先CSS框架
- [Font Awesome](https://fontawesome.com/) - 精美的图标库
```

