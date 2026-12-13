# 贪吃蛇 · Snake

一个用原生 HTML + Canvas + JavaScript 写的贪吃蛇小游戏：无框架、无依赖、单文件，打开即玩。

[![Deploy to GitHub Pages](https://github.com/25cd/snake-game/actions/workflows/deploy.yml/badge.svg)](https://github.com/25cd/snake-game/actions/workflows/deploy.yml)

## 在线试玩

👉 **https://25cd.github.io/snake-game/**

![游戏画面](preview.png)

## 特性

- **平滑移动**：基于 `requestAnimationFrame` 的步进插值，蛇身滑行而不是一格一格跳
- **手感细节**：头部眼睛随方向转动、食物脉冲发光、吃到时粒子爆散、死亡画面抖动
- **难度递增**：每吃一颗光点加 10 分并稍微提速（速度等级 1–9）
- **本地最高分**：`localStorage` 保存，刷新不丢
- **多端操作**：键盘方向键 / WASD，手机上支持滑动和虚拟方向键
- **暂停与续玩**：`空格` 暂停，切到后台自动暂停
- **合成音效**：WebAudio 实时生成，可一键静音（不加载任何音频文件）

## 玩法

| 操作 | 键位 |
| --- | --- |
| 移动 | `↑` `↓` `←` `→` 或 `W` `A` `S` `D`，手机可滑动屏幕 |
| 暂停 / 继续 | `空格` |
| 重新开始 | `R` |

撞墙或咬到自己即结束。每颗光点 +10 分。

## 本地运行

不需要任何构建工具，直接双击 `index.html`，或者起一个静态服务器：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 自动部署

仓库内置 GitHub Actions 工作流 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)：

- 推送到 `main` 分支（或在 Actions 页面手动触发）
- 工作流打包站点并发布到 GitHub Pages
- 仓库 **Settings → Pages → Source** 需选择 **GitHub Actions**

## 目录结构

```
.
├── index.html                  # 游戏本体（单文件，唯一必需）
├── preview.png                 # 游戏截图
└── .github/workflows/deploy.yml # GitHub Pages 自动部署
```

## License

MIT
