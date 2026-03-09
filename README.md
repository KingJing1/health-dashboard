# health-dashboard

> 一个本地优先的 Apple Health 看板，把日汇总 CSV 变成趋势、洞察和下一步建议

在线体验：暂未公开

## 这是什么

Apple Health 原始导出能看，但不够直观，也不容易转化成行动。这个项目把日汇总 CSV 直接留在浏览器里处理，先给趋势，再给解读，最后给建议，让健康数据从“记录”变成“反馈”。

## 能做什么

- 用示例数据直接体验页面
- 上传 Apple Health 日汇总 CSV
- 生成趋势图和关键统计
- 输出多张健康洞察卡和行动建议
- 生成分享卡片
- 浏览器本地处理，数据不离开你的设备

## 为什么做这个

很多健康数据工具要么过于原始，只是把数字摊开；要么过于复杂，需要额外注册、同步和上传。这个项目想做的是更轻的一层：不改变你的数据来源，只把已有数据翻译成更容易理解、也更容易执行的反馈。

## 页面里有什么

- 上传入口和示例数据模式
- 多指标趋势图和阶段统计
- 自动生成的洞察卡片
- 三栏行动建议
- 分享卡片导出
- 单文件静态页面，无构建步骤

## 本地打开

这是一个纯静态页面，直接用浏览器打开 `index.html` 即可。

```bash
open index.html
```

如果你更想通过本地服务访问，也可以：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>

## 部署

这个项目没有构建依赖，可以直接把仓库作为静态站点导入 Vercel，或直接部署根目录下的 `index.html`。

## 隐私

CSV 解析和可视化发生在浏览器本地。只要你不主动把页面部署成带后端的服务，数据就不会离开你的设备。

## 文件

- `index.html`：页面源码
- `README.md`：项目说明
- `LICENSE`：版权与使用限制说明
- `.gitignore`：忽略本地系统文件

## 版权说明

版权所有 © 2026 KingJing1 ([@一龙小包子](https://x.com/KingJing001))。保留所有权利。

本仓库代码与设计仅供查看与学习参考。未经作者事先书面许可，不得复制、修改、再发布、商用、镜像部署，或用于创建实质相似的衍生作品。

## License

All Rights Reserved

## What This Does

`health-dashboard` is a local-first Apple Health dashboard that turns a daily summary CSV into trends, interpretation, and next-step suggestions.

It is built for the case where raw health exports are technically available but still too dense to be actionable. The goal is not to replace Apple Health, but to make existing data easier to read and easier to act on.

## Key Features

- upload an Apple Health daily summary CSV
- try the interface with built-in demo data
- generate trend charts and key summary stats
- surface insight cards and next-step suggestions
- export a shareable summary card
- keep parsing and visualization inside the browser

## Installation

No build step is required.

- open `index.html` directly in a browser, or
- serve the repository as a static site

## Usage

1. Open `index.html`
2. Choose demo mode or upload your own CSV
3. Review trends, highlights, and suggested actions
4. Export the share card if needed

## Architecture

- `index.html` contains the full UI, parsing logic, chart rendering, and export flow
- the app runs as a single static page with no backend requirement
- CSV parsing and analysis happen locally in the browser

## Philosophy

This project is built on the belief that:

1. Health data is only useful when it becomes readable feedback.
2. A lighter local tool can be more practical than a heavier health platform.
3. Interpretation and action matter more than raw numeric display.
4. Personal health data should stay on-device by default.

## Requirements

- a modern desktop browser
- an Apple Health daily summary CSV if you want to use your own data
- static hosting only, if you choose to deploy it

## Credits

- Product, writing, and design direction by KingJing1
- Public author profile: [@一龙小包子](https://x.com/KingJing001)
