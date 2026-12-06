# AI 角色开场 Intro 制作知识库

为「AI 排行榜」视频里每位主角做 15–20 秒的开场动画（Remotion 代码动画 × 生成图 × 云端生成视频 × 合成音效），这里沉淀做法、口味和可复用的代码。

第一篇来自 **Claude 开场（书冢圣女）** 从 v1 到 v10 的完整制作过程。

## 先读哪里

| 文件 | 内容 |
| :--- | :--- |
| [`docs/开场Intro制作知识库.md`](docs/开场Intro制作知识库.md) | **主文档**：需求简报模板、工作方式、口味（喜欢的 / 被否的）、Claude 篇最终结构、技术手法库、质检方法、环境要点、下一位主角的开工清单 |
| [`docs/人设_Claude_书冢圣女.md`](docs/人设_Claude_书冢圣女.md) | Claude 的叙事人设（三道伤 → 承担式救赎），人设文档的写法范例 |
| [`code/claude-intro/`](code/claude-intro/) | Claude 开场的 Remotion 源码（参考用） |
| [`tools/`](tools/) | `render.mjs`：PNG 序列 → NVENC → 完整解码校验的渲染脚本；`motion_diff.py`：用帧差测运镜是否平滑 |

## 代码说明

- `code/claude-intro/` 是从原工程 `src/intro/` 原样拷贝的参考代码，**不能单独运行**：它依赖原工程的 Remotion 4 项目、`panel/VendorShow` 主面板组件，以及没有放进本仓库的素材（生成图、生成视频、音乐、字体）。
- 值得直接抄的部分：
  - `timeline.ts`：以「秒」为单位的节拍工具（`prog` / `kickEnv` / `stepped` / 缓动 / 平滑噪声 / 固定种子随机）。
  - `SegType.tsx` 的 `Fable`：平面倒成 3D 地面、沿线飞行、按对数匀速穿门进下一场（解决「先停后冲」）。
  - `clips.tsx` 的 `Clip`：把生成视频按「片段时间 = c0 + (t − t0) × rate」接进时间轴。
  - `clippings.tsx`：代码排版的报纸剪报 / 期刊封面（网点照片、手圈批注）。
  - `proof.tsx`：代码「证明运行」画面（真实 Hardy Z 函数与零点）。
  - `segments.tsx` 的 `Recap`：越来越快的闪回。
  - `ClaudeIntro.tsx`：高潮的「屏息黑帧 → 白光里嵌两帧 → 光慢褪 + 从脸部拉远」。
  - `tunnel.tsx`：星芒 Logo 遮罩隧道（**已被否的方案**，留作反例；其中 SVG data-URL `mask-image` 的做法可复用）。

## 不在仓库里的东西

生成图、生成视频、音乐、音效、角色原设参考图都不公开（部分是社区二创或第三方素材）。文档里的路径指向原工程目录结构，仅作对照。

人设和台词是项目原创整合，基于社区二创母题，不是任何官方设定。
