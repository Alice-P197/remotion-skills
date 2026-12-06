---
name: remotion-video-production
name_en: Remotion Video Production
name_zh: Remotion 视频制作
version: 1.1.0
description: Produce explainer/animated videos and platform covers with Remotion (React-based video), render to H.264 mp4, and integrate real computed data (e.g. Optiland ray-tracing JSON) into the animation. Use when making or editing a 科普/讲解/动态图表 video, rendering mp4 or still frames, or generating a 4:3 cover image.
description_en: Produce explainer/animated videos and platform covers with Remotion, render to H.264 mp4, and integrate real computed data into the animation.
description_zh: 用 Remotion 制作讲解/科普/动态图表视频与平台封面：动画场景、真实数据可视化、mp4 渲染与上传版转码。
argument-hint: Describe the video idea, target length, and any real data to visualize
argument-hint-en: Describe the video idea, target length, and any real data to visualize
argument-hint-zh: 说明视频主题、时长，以及要用到的真实数据
user-invocable: true
metadata:
  owner: local
  created: 2026-12-06
---

# Remotion 视频制作

## 何时使用

- 制作讲解 / 科普 / 动态图表视频（横屏或竖屏）
- 把真实计算数据（JSON）变成动画图形
- 渲染成片 mp4、抽查单帧、生成平台封面图

## 本机运行时（已就绪）

- Node 24 + npm；可复用已有 Remotion 工程的结构与组件（Remotion 4.0.548，已完成依赖安装）
- **Remotion 官方 Agent Skills 已装入全局技能库**（`remotion-best-practices`、`render`、`studio`、`markup`、`captions`、`multimedia` 等），可按需触发或直接读取其 `SKILL.md`
- ffmpeg：需加入 PATH，用于成片转码
- 新项目可用 `npx create-video@latest`；**所有 `remotion` / `@remotion/*` 包版本必须完全一致**

## 工程要点

- `src/Root.tsx` 注册 `<Composition id durationInFrames fps width height component />`
- 场景内用 `useCurrentFrame()` / `useVideoConfig()`；动画用 `spring()` 与 `interpolate(..., {extrapolateLeft:'clamp', extrapolateRight:'clamp'})`
- 多场景转场：`@remotion/transitions` 的 `TransitionSeries + fade() + linearTiming`
- 真实数据放 `src/data/*.json` 直接 `import`，用 SVG / Canvas 绘制
- 字体直接用 Windows 系统字体（微软雅黑 / Consolas），无需下载

## 工作流

1. 写/改场景组件。抽查单帧：
   `cd remotion && npx remotion still src/index.tsx <CompositionId> out/check.png --frame=90`
2. 渲染成片：
   `npx remotion render src/index.tsx <CompositionId> out/video.mp4 --codec=h264 --crf=16 --pixel-format=yuv420p`
3. 若输出 `yuvj420p`，转标准上传版：
   `ffmpeg -y -i out/video.mp4 -c:v libx264 -crf 16 -pix_fmt yuv420p -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -movflags +faststart out/upload.mp4`
4. 封面：另建静态 `<Composition id="Cover" width={1440} height={1080}>`，然后
   `npx remotion still src/index.tsx Cover out/cover.png --frame=0`
   （目标平台为小红书时，封面必须是 4:3）
5. 质量检查：逐幕确认真实数据与文案一致、无超框文字、字号 ≥30px（1080p）、对比度足够、首帧可作封面

## 与其它技能组合

- 真实光学数据：光学设计类技能可产出指标；可导出镜头的真实光线路径 / 点列图 / MTF JSON 供动画使用
- 发布：成片与封面交给 `xiaohongshu-publish`
- 官方技能更新：`npx remotion skills update`

## 常见坑

- 版本不一致会导致渲染报错；缓存问题可重跑或清 `node_modules/.cache`
- 逐帧截图慢，先 `still` 抽查关键帧，完整渲染放后台
- SVG 发光用 CSS `filter: drop-shadow(...)`，Chromium 渲染正常
