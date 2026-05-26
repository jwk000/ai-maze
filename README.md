# 🌀 无限3D迷宫 (Infinite 3D Maze)

每次进入都是全新随机生成的 3D 迷宫，在 100 秒内找到金色出口！

## 🎮 游戏玩法

- **W/A/S/D** 或 **方向键** 移动
- **鼠标** 控制视角
- 在时间内穿过迷宫，找到右下角的金色出口即可通关
- 移动端自动显示虚拟摇杆，触屏拖动旋转视角
- 右上角小地图显示已探索区域和出口方向

## 🛠 技术栈

- [Three.js](https://threejs.org/) (r160) — 3D 渲染引擎
- 纯静态 HTML5 — 无需构建工具，无需 npm
- 程序化迷宫生成（递归回溯算法）
- Procedural sky dome（GLSL 着色器）
- Web Audio API 音效系统

## 🚀 部署到 GitHub Pages

本项目是纯静态文件，无需构建，直接部署即可。

### 方法一：GitHub Pages 设置（推荐，最简单）

1. 将代码推送到 GitHub：

```bash
git add .
git commit -m "Initial release"
git push origin main
```

2. 打开仓库页面，点击 **Settings** → **Pages**

3. 在 "Build and deployment" 下：
   - **Source**: Deploy from a branch
   - **Branch**: `main`，目录选择 `/ (root)`
   - 点击 **Save**

4. 等待 1-2 分钟，页面会显示部署地址，格式为：
   ```
   https://jwk000.github.io/ai-maze/
   ```

### 方法二：使用 GitHub Actions 自动部署

创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Pages
        uses: actions/configure-pages@v4
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: .
      - name: Deploy
        id: deployment
        uses: actions/deploy-pages@v4
```

然后在 Settings → Pages 中将 Source 改为 **GitHub Actions**。

### ⚠️ 注意事项

- 确保仓库是 **Public**（私有仓库需要 GitHub Pro 才能使用 Pages）
- 音频文件较大（约 2.5MB），首次加载可能需要几秒
- 如果部署后发现资源 404，检查仓库 Settings → Pages 中的分支和目录设置是否正确
- Three.js 从 unpkg CDN 加载，需要网络连接

## 📁 项目结构

```
ai-maze/
├── index.html          # 游戏主文件（HTML + CSS + JS）
├── audio/
│   ├── bgm.ogg         # 背景音乐
│   ├── Footstep_Tile_Left.mp3
│   └── Footstep_Tile_Right.mp3
└── README.md
```

## 📝 音频版权

- BGM: "Midnight Mist" by Eric Matyas ([soundimage.org](https://soundimage.org/)) — CC-BY
- 脚步声: CC0 from BigSoundBank
