# 🎮 坦克大战 (Tank Battle)

经典 FC 坦克大战复刻版，基于 HTML5 Canvas 的浏览器游戏。

## 🕹️ 游戏操作

| 按键 | 功能 |
|------|------|
| `W/A/S/D` 或 `↑↓←→` | 移动坦克 |
| `空格` 或 `J` | 射击 |
| `P` | 暂停/继续 |

## 🎯 游戏规则

- 消灭所有敌方坦克即可通关
- 保护你的基地（地图下方鹰标），基地被摧毁则游戏失败
- 击毁砖墙可开辟道路，钢铁墙壁无法摧毁
- 每关 20 辆敌方坦克，消灭全部进入下一关
- 共有 3 条生命，被击中会重生并有短暂无敌时间

## 🚀 快速开始

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者使用任意 HTTP 服务器
python -m http.server 8000
# 访问 http://localhost:8000
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- 无外部依赖

## 📁 项目结构

```
tank-war/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
