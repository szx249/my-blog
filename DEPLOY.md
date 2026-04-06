# 部署指南：将博客部署到Vercel

## 准备工作

1. **创建Vercel账号**
   - 访问 [Vercel 官网](https://vercel.com/) 并注册账号
   - 推荐使用GitHub账号登录

2. **准备代码仓库**
   - 将博客代码上传到GitHub仓库
   - 确保仓库包含以下文件：
     - `package.json`
     - `vercel.json` (已创建)
     - 完整的项目文件结构

## 部署步骤

### 方法1：通过Vercel Dashboard部署

1. **登录Vercel Dashboard**
   - 访问 [Vercel Dashboard](https://vercel.com/dashboard)

2. **导入项目**
   - 点击 "Add New Project"
   - 选择 "Import Git Repository"
   - 连接你的GitHub账号
   - 选择你的博客仓库

3. **配置部署设置**
   - **Project Name**: 输入项目名称（可选）
   - **Framework Preset**: 选择 "Vue"
   - **Build Command**: 保持默认 (`npm run build`)
   - **Output Directory**: 保持默认 (`dist`)
   - **Environment Variables**: 无需添加额外变量

4. **部署项目**
   - 点击 "Deploy"
   - 等待部署完成

5. **访问部署的网站**
   - 部署完成后，Vercel会提供一个生成的URL
   - 点击URL访问你的博客

### 方法2：通过Vercel CLI部署

1. **安装Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **登录Vercel**
   ```bash
   vercel login
   ```

3. **部署项目**
   - 进入项目目录
   ```bash
   cd path/to/your/blog
   ```
   - 运行部署命令
   ```bash
   vercel
   ```

4. **配置部署**
   - 按照提示回答问题
   - 选择默认配置即可

5. **访问部署的网站**
   - 部署完成后，Vercel会提供一个生成的URL

## 自定义域名（可选）

1. **添加域名**
   - 在Vercel Dashboard中，进入项目设置
   - 点击 "Domains"
   - 输入你的自定义域名

2. **配置DNS**
   - 根据Vercel提供的DNS记录，在你的域名提供商处添加相应的记录

3. **验证域名**
   - 等待DNS生效（通常需要几分钟到几小时）
   - Vercel会自动验证域名

## 部署注意事项

1. **构建环境**
   - Vercel会自动安装依赖并构建项目
   - 确保 `package.json` 中的 `build` 脚本正确配置

2. **路由配置**
   - `vercel.json` 已配置为支持Vue Router的单页应用路由
   - 所有请求都会重定向到 `index.html`

3. **环境变量**
   - 如果需要环境变量，可在Vercel Dashboard的项目设置中添加

4. **部署日志**
   - 部署过程中的日志可在Vercel Dashboard中查看
   - 如有部署失败，可根据日志排查问题

## 常见问题

### 部署失败
- 检查 `package.json` 中的依赖是否正确
- 检查构建脚本是否正常工作
- 查看Vercel部署日志了解具体错误

### 路由问题
- 确保 `vercel.json` 中的路由配置正确
- 对于Vue Router的history模式，需要配置重定向规则

### 静态资源问题
- 确保所有静态资源路径正确
- 检查 `public` 目录中的资源是否被正确复制

## 本地测试

在部署前，建议先在本地测试构建：

```bash
# 安装依赖
npm install

# 构建项目
npm run build

# 预览构建结果
npm run preview
```

确保构建后的项目能正常运行，再进行部署。

---

部署完成后，你的博客将在Vercel上运行，享受全球CDN加速和自动HTTPS支持！