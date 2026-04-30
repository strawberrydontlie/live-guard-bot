# LiveGuard · 直播合规检测系统

## 部署步骤（5分钟）

### 第一步：上传到 GitHub

1. 打开 https://github.com/new
2. Repository name 填：`live-guard`
3. 设为 **Public**，点击 **Create repository**
4. 点击 **uploading an existing file**
5. 把以下文件全部拖进去：
   - `index.html`
   - `vercel.json`
   - `api/proxy.js`（先建 api 文件夹再上传）
6. 点击 **Commit changes**

### 第二步：部署到 Vercel

1. 打开 https://vercel.com，用 GitHub 账号登录
2. 点击 **Add New → Project**
3. 选择你刚创建的 `live-guard` 仓库，点击 **Import**
4. 点击 **Deploy**（不需要改任何配置）
5. 等待 30 秒 → 部署完成

### 第三步：配置 API Key（推荐）

在 Vercel 项目页面：
1. 点击 **Settings → Environment Variables**
2. 添加：
   - Name: `DASHSCOPE_API_KEY`
   - Value: `sk-56eeec5fcee34119ac8676796394c7d1`
3. 点击 **Save** → **Redeploy**

这样页面上不需要填 API Key，面试官打开即可直接使用。

---

## 功能说明

- **Tab 1 · 实时语音检测**：Chrome 浏览器打开，允许麦克风权限，点按钮开始录音，实时显示转写文本，点「检测」走三节点流水线
- **Tab 2 · 文本粘贴检测**：粘贴或选择预设示例，点「开始检测」

## 技术架构

```
浏览器 → /api/proxy (Vercel Serverless) → DashScope API
                                           ├── qwen-turbo: InputParser
                                           ├── qwen-turbo: RuleEngine  
                                           └── qwen-max:   SemanticAnalyzer
```
