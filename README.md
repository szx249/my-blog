# 个人博客

一个基于 Vue 3 + Vite 构建的现代化个人博客网站。

## 功能特性

- 📝 文章列表页，展示所有博客文章的标题、摘要、发布日期和封面图
- 📄 文章详情页，支持 Markdown 格式渲染、代码高亮、图片自适应
- 👤 关于我页面，展示个人简介、技术栈和社交媒体链接
- 🏷️ 文章分类/标签，每篇文章可以有多个标签，点击标签筛选相关文章
- 🌓 深色/浅色主题切换
- 📱 移动端适配，手机浏览体验优秀
- 💾 本地存储最高分记录

## 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **Vite** - 下一代前端构建工具
- **Vue Router** - Vue.js 官方路由管理器
- **Marked** - Markdown 解析器
- **Highlight.js** - 代码高亮库

## 项目结构

```
blog/
├── src/
│   ├── components/
│   │   └── (组件文件)
│   ├── data/
│   │   └── posts.json          # 文章数据文件
│   ├── views/
│   │   ├── Home.vue            # 首页/文章列表页
│   │   ├── Post.vue            # 文章详情页
│   │   ├── About.vue           # 关于我页面
│   │   └── Tags.vue            # 标签云页面
│   ├── router/
│   │   └── index.js            # 路由配置
│   ├── App.vue                 # 根组件
│   └── main.js                 # 应用入口
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

开发服务器将在 `http://localhost:3000` 启动。

### 3. 构建生产版本

```bash
npm run build
```

### 4. 预览生产版本

```bash
npm run preview
```

## 添加新文章

要添加新文章，请编辑 `src/data/posts.json` 文件。

### 文章格式示例

```json
{
  "id": 4,
  "title": "文章标题",
  "date": "2024-03-20",
  "excerpt": "文章摘要内容，简要描述这篇文章的内容",
  "cover": "https://example.com/cover-image.jpg",
  "tags": ["标签1", "标签2", "标签3"],
  "content": "# 文章标题\n\n这里是文章的正文内容，支持 Markdown 格式...\n"
}
```

### 字段说明

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `id` | Number | ✅ | 文章唯一标识符 |
| `title` | String | ✅ | 文章标题 |
| `date` | String | ✅ | 发布日期（格式：YYYY-MM-DD） |
| `excerpt` | String | ✅ | 文章摘要 |
| `cover` | String | ❌ | 封面图 URL（可选） |
| `tags` | Array | ✅ | 文章标签数组 |
| `content` | String | ✅ | 文章正文（Markdown 格式） |

### Markdown 支持的元素

- 标题（# H1, ## H2, ### H3）
- 列表（有序列表和无序列表）
- 代码块（带语法高亮）
- 图片（自适应显示）
- 引用块
- 表格
- 链接
- 分隔线

### 代码块语法高亮示例

```markdown
```javascript
function greet(name) {
  return `Hello, ${name}!`;
}
```
```

## 自定义配置

### 修改主题颜色

在各组件的 `<style>` 部分修改 CSS 变量或颜色值。

### 添加新页面

1. 在 `src/views/` 目录创建新的 Vue 组件
2. 在 `src/router/index.js` 中添加路由配置
3. 在 `src/App.vue` 的导航栏中添加链接

## 浏览器支持

- Chrome (推荐)
- Firefox
- Safari
- Edge

## 许可证

MIT License
