# 🚀 TRAE AI编程教学网站

一个展示TRAE AI编程助手能力的专业教学网站，由萧尘（围巾哥）创建，展示AI编程领域的成就和作品集。采用现代化的Trae AI设计风格，智能绿主色调配合黑白灰辅助色系，打造专业而优雅的视觉体验。

## 📋 项目简介

本网站是一个现代化的单页面应用，专门用于展示TRAE AI编程助手的强大功能和萧尘在AI编程领域的专业成就。网站采用响应式设计，完美适配各种设备。

## ✨ 主要特性

### 🎨 视觉设计
- **Trae AI设计风格**：智能绿主色调(#10B981)配合黑白灰辅助色系
- **现代化UI**：玻璃拟态效果和渐变背景
- **响应式布局**：完美适配桌面端、平板和移动端
- **优雅动画**：流畅的悬浮效果和页面过渡
- **专业排版**：优化的留白空间和信息密度
- **视觉增强**：粒子背景和自定义滚动条

### 🚀 交互功能
- 智能导航栏，自动高亮当前浏览区域
- 移动端汉堡菜单，支持触摸操作
- 平滑滚动和页面内锚点导航
- 联系信息一键复制到剪贴板
- 完整的键盘导航支持
- 滚动动画和元素进入视口效果

### 📱 内容模块
- **英雄区域**：展示个人品牌和核心信息
- **关于我**：详细的个人简介和专业成就
- **官方案例**：5个TRAE官方示例项目展示
- **个人作品**：谷歌浏览器插件和网站项目
- **联系方式**：便捷的联系信息展示

## 🛠️ 技术栈

- **前端框架**：原生HTML5 + CSS3 + JavaScript ES6+
- **样式技术**：CSS Grid + Flexbox + CSS变量 + CSSO压缩
- **设计系统**：Trae AI设计规范 + 智能绿色主题
- **动画效果**：CSS动画 + Intersection Observer API
- **响应式**：移动优先的响应式设计
- **性能优化**：节流函数 + 图片预加载 + 代码分离 + CSS压缩
- **开发工具**：CSSO-CLI + 本地服务器 + 实时预览

## 📁 项目结构

```
简历/
├── index.html          # 主页面文件
├── styles.css          # 源样式文件
├── styles.min.css      # 压缩样式文件
├── script.js           # 源交互脚本
├── script.min.js       # 压缩脚本文件
├── 围巾哥萧尘.png      # 个人头像
├── 书籍封面.webp       # 书籍封面图片
├── 个人简介.md         # 个人信息源文件
├── manifest.json       # PWA应用清单
├── sw.js              # Service Worker
├── browserconfig.xml   # 浏览器配置
├── vercel.json         # Vercel部署配置
├── .vercelignore       # Vercel忽略文件
├── .trae/             # Trae AI配置目录
│   └── documents/     # 文档存储
└── README.md           # 项目说明文档
```

## 🚀 快速开始

### 本地运行

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd 简历
   ```

2. **启动本地服务器**
   ```bash
   # 使用Python
   python3 -m http.server 8000
   
   # 或使用Node.js
   npx serve .
   
   # 或使用PHP
   php -S localhost:8000
   ```

3. **访问网站**
   打开浏览器访问 `http://localhost:8000`

### 在线部署

本项目支持多种部署平台：

- **Vercel**：已配置 `vercel.json`，支持一键部署
- **Netlify**：拖拽文件夹即可部署
- **GitHub Pages**：推送到GitHub后启用Pages功能

### 开发环境设置

1. **安装CSSO压缩工具**
   ```bash
   npm install -g csso-cli
   ```

2. **编译压缩CSS**
   ```bash
   csso styles.css --output styles.min.css
   ```

3. **实时预览**
   ```bash
   # 启动本地服务器（端口8080）
   python3 -m http.server 8080
   ```

## 📊 展示内容

### 官方案例作品
1. **音乐播放器** - 现代化音乐播放应用
2. **电影推荐网站** - 智能电影推荐系统
3. **电商平台** - 全功能电子商务网站
4. **贪吃蛇游戏** - 经典游戏的现代实现
5. **生鲜电商** - 专业的生鲜食品电商平台

### 个人作品集

#### 谷歌浏览器插件
- **Video Speed Master** - 视频播放速度控制插件
- **Smart Icon Converter** - 智能图标转换工具
- **其他创新插件** - 提升浏览体验的实用工具

#### 个人网站项目
- **Breathe Cards** - 冥想和放松应用
- **Smart Icon Converter** - 在线图标处理平台
- **Face Master** - 人脸识别和处理工具

## ⚡ 性能优化

- **代码分离**：HTML、CSS、JavaScript完全分离
- **资源压缩**：使用CSSO压缩CSS，减少文件大小
- **图片优化**：WebP格式图片，预加载和懒加载
- **事件优化**：使用节流函数优化滚动事件
- **动画优化**：使用CSS3硬件加速和transform
- **加载优化**：关键资源优先加载，非关键资源延迟加载
- **PWA支持**：Service Worker缓存，离线访问能力

## 🔧 自定义配置

### 修改个人信息
1. 编辑 `个人简介.md` 文件更新个人信息
2. 替换 `围巾哥萧尘.png` 为您的个人头像
3. 在 `index.html` 中更新联系方式和作品链接

### 样式定制
- 在 `styles.css` 中修改CSS变量来改变主题色彩
- 调整响应式断点以适配不同设备
- 自定义动画效果和过渡时间

### 功能扩展
- 在 `script.js` 中添加新的交互功能
- 集成第三方分析工具
- 添加多语言支持

## 🌐 浏览器支持

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ 移动端浏览器

## 📝 开发规范

### Git提交规范
遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

- `feat`: 新功能
- `fix`: 修复问题
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具变动

### 代码风格
- 使用2空格缩进
- 遵循语义化HTML标签
- CSS类名使用kebab-case
- JavaScript使用camelCase

## 🤝 贡献指南

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 👨‍💻 作者

**萧尘（围巾哥）**
- 🌟 TRAE AI编程专家
- 🏆 多项AI编程成就获得者
- 📧 联系方式：[在网站中查看]

## 🚀 最新更新

### v2.0.0 - Trae AI设计风格升级
- ✨ 全新的Trae AI设计风格
- 🎨 智能绿主色调(#10B981)和黑白灰辅助色系
- 📱 优化的响应式布局和留白空间
- ⚡ CSS压缩优化，提升加载性能
- 🔧 改进的开发工具链和构建流程

## 🔄 持续集成

本项目采用现代化的开发流程：

- **版本控制**：Git + GitHub
- **代码规范**：遵循Conventional Commits规范
- **自动化构建**：CSS/JS压缩和优化
- **实时预览**：本地开发服务器
- **一键部署**：支持Vercel、Netlify等平台

## 🙏 致谢

感谢TRAE AI编程助手提供的强大技术支持，让AI编程变得更加高效和有趣！

特别感谢：
- 🤖 **Trae AI**：提供智能编程辅助
- 🎨 **设计灵感**：现代化UI/UX设计理念
- 🛠️ **开源社区**：各种优秀的开发工具

---

⭐ 如果这个项目对您有帮助，请给它一个星标！

🚀 **让AI编程改变世界！**