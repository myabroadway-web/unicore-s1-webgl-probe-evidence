# S1 变更文件清单

- 分支：`experiment/s1-webgl-probe`（基于 `experiment/continuous-world-prep` 创建）
- 变更性质：仅新增独立实验工程与证据交付物；未修改生产视频链。

## 1. 新增：实验工程 `experiment/s1-webgl-probe/`

| 文件 | 作用 |
|---|---|
| `package.json` | 独立工程声明，精确版本依赖（无 `^`） |
| `package-lock.json` | 锁定完整依赖树，保证可回退与可复现 |
| `.gitignore` | 排除 `node_modules/`、`out/`、`.remotion/` |
| `src/index.js` | Remotion 入口，调用 `registerRoot` |
| `src/Root.jsx` | 注册 Composition：1080×1920、30fps、78 帧 |
| `src/S1Probe.jsx` | 探针场景与逐帧驱动逻辑（frameloop="never" + advance + delayRender） |
| `install.log` | npm 安装原始输出（含依赖告警），作为环境证据 |

说明：`node_modules/` 与 `out/` 不入库；所有需要交付的渲染产物已复制到 `deliverables/s1-webgl-probe-20261207/`。

## 2. 新增：交付物 `deliverables/s1-webgl-probe-20261207/`

| 文件 | 说明 |
|---|---|
| `s1-webgl-probe.mp4` | 78 帧、1080×1920、30fps、2.6 秒测试视频 |
| `keyframes/frame-000/015/030/045/060/077.png` | 6 张原始 PNG 关键帧（Remotion still 直出，非视频截帧） |
| `contact-sheet.png` | 6 帧 3×2 联系表 |
| `render-logs/render-1.log`、`render-2.log` | 两次渲染完整日志 |
| `render-logs/frame-md5-run1.txt`、`frame-md5-run2.txt` | 逐帧 MD5 原始清单 |
| `render-logs/ffprobe.json` | 视频规格实测 |
| `render-logs/adjacent-frame-diff.txt` | 相邻帧差异原始统计 |
| `render-logs/frame-brightness-stats.txt` | 逐帧亮度原始统计 |
| `environment-and-dependencies.md` | 环境、精确版本、WebGL 后端、安装范围 |
| `stability-report.md` | 三次渲染复现性、黑屏/闪烁/上下文丢失检查 |
| `performance-report.md` | 耗时、体积、可取得的资源数据 |
| `technical-risks-and-next-step.md` | 技术限制、失败定位、下一阶段风险与回退 |
| `changed-files.md` | 本文件 |
| `SHA256SUMS.txt` | 全部交付物校验清单（不含自身） |

## 3. 明确未变更（有 Git 证据）

| 对象 | 核查方式 | 结果 |
|---|---|---|
| `unicore-video/` 生产视频链 | `git diff --stat bcaad92 HEAD -- unicore-video` | 输出为空 |
| T1 / V1 / V2 | 同上，均不在 diff 中 | 未改动 |
| `deliverables/continuous-world-prep-20261207/` | 本轮未写入 | 未改动 |

## 4. 依赖变更范围

仅在本工程内新增：`three@0.180.0`、`@react-three/fiber@8.18.0`、`@react-three/drei@9.122.0`，以及独立工程必需的 `remotion@4.0.400`、`@remotion/cli@4.0.400`、`react@18.3.1`、`react-dom@18.3.1`。

- 未安装 `@remotion/three`。
- 未升级 `unicore-video/` 任何依赖。
- 未下载模型、外部贴图、HDR、音乐或音效。

## 5. 回退方式

删除 `experiment/s1-webgl-probe/` 与 `deliverables/s1-webgl-probe-20261207/`，或直接回退本次 commit；对生产链无影响，无需线上回滚。