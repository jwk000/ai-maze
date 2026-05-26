# 🌀 无限3D迷宫 (Infinite 3D Maze)

每次进入都是全新随机生成的 3D 迷宫，在 100 秒内找到金色出口！

点击体验 https://jwk000.github.io/ai-maze/[](https://jwk000.github.io/ai-maze/)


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
