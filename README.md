# Remotion Skills

一套围绕 [Remotion](https://www.remotion.dev/)（基于 React 的编程式视频框架）的 Agent Skills 集合，覆盖从工程脚手架、React 标记编写、可编辑时间线、元素组件库、地图动画、字幕、多媒体元数据、预览渲染，到 SaaS 应用集成、文档检索、许可与版本升级的完整链路。

这些技能以 Markdown 指引与参考文档为主，供智能体或开发者在制作讲解视频、动态图表、数据可视化、地理飞行动画等场景时按需加载对应 `SKILL.md` / `REFERENCE.md`。

> 本仓库为技能文档与参考片段的整理集合，**非 Remotion 官方仓库**。命令、API 与页面结构以 Remotion 官方文档为准；版本号标注为整理时的 Remotion 4.0.548。

---

## 仓库结构

```text
remotion-skills/
├── README.md
└── skills/
    ├── remotion-best-practices/      # 总路由：按任务类型分发到对应技能
    ├── remotion-create/              # 新建 Remotion 工程与合成
    ├── remotion-markup/              # React 标记、动画、特效、素材、时序最佳实践
    ├── remotion-interactivity/       # 让图层/时序/样式在 Studio 中可编辑的结构约定
    ├── remotion-elements/            # 安装可复用 Element 组件库与单个 Element
    ├── remotion-maps/                # 静态地图 / Mapbox / MapLibre / MapTiler / Cesium 飞行动画
    ├── remotion-captions/            # 字幕转写、展示、SRT 导入
    ├── remotion-multimedia/          # 通过 Mediabunny 读取音视频时长与尺寸
    ├── remotion-render/              # 渲染视频、静态图、OpenTimelineIO 时间线导出
    ├── remotion-saas/                # 嵌入 Player、客户端/服务端渲染、Lambda/Vercel/Cloudflare 部署
    ├── remotion-studio/              # 启动与使用 Remotion Studio 预览
    ├── remotion-docs/                # 检索 Remotion 官方文档
    ├── remotion-license/             # 许可信息、FAQ、条款与购买入口
    ├── remotion-upgrade/             # 升级 Remotion 及相关依赖、同步技能
    └── remotion-video-production/    # 端到端视频制作流程与成片转码检查清单
```

---

## 技能导航

| 技能目录 | 用途 | 主要入口 |
|---|---|---|
| `remotion-best-practices` | 总路由：识别任务类型后加载对应技能；保留用户在会话外的改动 | `SKILL.md` |
| `remotion-create` | 用 `create-video` 脚手架空白工程；非空目录如何落地 | `SKILL.md`、`REFERENCE.md`、`video-layout.md`、`tailwind.md` |
| `remotion-markup` | 帧驱动动画、缓动、素材挂载、转场、动效、色彩校正、抠像、3D、字体、GIF/Lottie 等 | `SKILL.md`、`REFERENCE.md` 及同目录各专题 `.md` |
| `remotion-interactivity` | 编辑单元划分、轨道与共享时序、内联可编辑值、Zod schema 字段 | `SKILL.md`、`timeline-structure.md`、`inline-effects.md` |
| `remotion-elements` | 添加 Element 库、干跑、安装 Element 到合成 | `SKILL.md` |
| `remotion-maps` | 五种地图技术路线：静态图、Mapbox、MapLibre、MapTiler、Cesium 3D 地形 | `SKILL.md`、`techniques/<provider>/TECHNIQUE.md` |
| `remotion-captions` | 字幕数据结构 `Caption`、语音转写、时间轴展示、SRT 导入 | `SKILL.md`、`transcribe-captions.md`、`display-captions.md`、`import-srt-captions.md` |
| `remotion-multimedia` | 读取音频时长、视频时长、视频尺寸（Mediabunny） | `SKILL.md` 及同目录三个读取文档 |
| `remotion-render` | `render` / `still` / 多帧导出；透明视频；OTIO 导出到外部剪辑器 | `SKILL.md`、`REFERENCE.md`、`transparent-videos.md`、`opentimeline.md` |
| `remotion-saas` | 选型模板/框架、`<Player>` 嵌入、客户端与服务端渲染、托管渲染选项 | `SKILL.md`、`framework.md`、`player.md`、`rendering.md` |
| `remotion-studio` | 启动 Studio 预览、端口与日志参数、在应用内浏览器打开 | `SKILL.md` |
| `remotion-docs` | Algolia 检索文档、按 `.md` 后缀抓取文档源 | `SKILL.md` |
| `remotion-license` | 许可类型、FAQ、条款与购买入口链接 | `SKILL.md` |
| `remotion-upgrade` | 升级 CLI 与全部 `remotion` / `@remotion/*` 包、对齐辅助依赖、同步技能 | `SKILL.md` |
| `remotion-video-production` | 端到端制作流程：写场景 → 抽帧抽查 → 渲染 → 转上传版 → 封面 → 质检 | `SKILL.md` |

---

## 环境要求

- Node.js 18+（推荐 LTS）与 npm
- Git
- 一个可运行的 Remotion 工程（已有工程可直接复用其结构与组件）

在 Remotion 工程内安装/补充官方包时，使用 Remotion 提供的命令以保证版本一致：

```bash
npx remotion add @remotion/media
```

> 所有 `remotion` 与 `@remotion/*` 包必须锁定**同一版本**；版本不一致是渲染报错的常见原因。

---

## 快速开始

### 1. 新建工程

```bash
# 空目录直接初始化
npx create-video@latest --yes --blank --no-tailwind .

# 非空目录则落到子目录
npx create-video@latest --yes --blank --no-tailwind my-video
cd my-video
```

### 2. 打开预览

工程能跑起来后，先启动 Studio 以便边写边看：

```bash
npx remotion studio
# 应用内浏览器场景可加 --no-open，再打开终端打印的 URL
npx remotion studio --no-open
```

### 3. 编写场景

在 `src/Root.tsx` 注册 `<Composition>`，场景组件内使用帧与配置钩子：

```tsx
import { useCurrentFrame, useVideoConfig, interpolate, Easing } from "remotion";

export const FadeIn = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  return (
    <div
      style={{
        opacity: interpolate(frame, [0, 2 * fps], [0, 1], {
          extrapolateLeft: "clamp",
          extrapolateRight: "clamp",
          easing: Easing.bezier(0.16, 1, 0.3, 1),
        }),
      }}
    >
      Hello World!
    </div>
  );
};
```

### 4. 抽帧抽查

```bash
npx remotion still src/index.tsx <CompositionId> out/check.png --frame=90
```

### 5. 渲染成片

```bash
npx remotion render src/index.tsx <CompositionId> out/video.mp4 \
  --codec=h264 --crf=16 --pixel-format=yuv420p
```

### 6. 转标准上传版（如输出为 `yuvj420p`）

```bash
ffmpeg -y -i out/video.mp4 -c:v libx264 -crf 16 -pix_fmt yuv420p \
  -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -movflags +faststart out/upload.mp4
```

---

## 关键概念速查

- **帧驱动**：动画用 `useCurrentFrame()` + `interpolate()` 驱动；CSS `transition` / `animation` 与 Tailwind 动画类不会正确渲染，需要改写为帧驱动。
- **帧率换算**：秒转帧统一从 `useVideoConfig()` 取 `fps`；时序属性（如 `trimBefore`）保留在 JSX 节点内，便于 Studio 编辑。
- **素材引用**：工程根 `public/` 目录放静态资源，用 `staticFile()` 引用；也可直接传远程 URL。
- **媒体组件**：视频/音频用 `@remotion/media` 的 `<Video>` / `<Audio>`；图片用 `<CanvasImage>`；动图用 `<AnimatedImage>`。
- **可编辑结构**：按用户可独立选择、移动、修剪、改样式的粒度划分组件；可编辑值内联在实例上；外部数据或逐帧计算的部分才保持程序化。
- **特效优先用内置**：目标组件支持 `effects` 时优先用 `@remotion/effects` 内置效果，而非 CSS 近似；整组后处理可包一层 `<HtmlInCanvas>`。

---

## 凭据与安全

- 地图、托管渲染等第三方服务所需的密钥，在示例代码中均以占位符形式出现（如 `YOUR_API_KEY`、`YOUR_MAPBOX_ACCESS_TOKEN`），使用时替换为你自己的密钥。
- 凭据不要写进代码、提交进 Git 或贴进对话；服务端渲染相关密钥通过环境变量或 `.env` 文件注入（例如 `REMOTION_AWS_ACCESS_KEY_ID`、`REMOTION_AWS_SECRET_ACCESS_KEY`），`.env` 不纳入版本控制。
- 安装 Element 时只从你信任的 Element 页面或库来源获取；Element 源码会进入工程，安装前先干跑（`--dry-run`）检查。

---

## 文档与归属

- Remotion 官方文档：<https://www.remotion.dev/docs>
- 本仓库中的技术指引整理自 Remotion 官方 Agent Skills 与公开文档片段，版权归原作者所有。
- 示例中的地图数据源、字体、第三方库各自遵循其许可条款；商用前请核对对应授权。

## 免责声明

本仓库按「现状」提供，不附带任何担保。命令参数、接口与行为可能随 Remotion 版本变化；遇到与文档不一致的情况，以官方最新文档和实际工程行为为准。
