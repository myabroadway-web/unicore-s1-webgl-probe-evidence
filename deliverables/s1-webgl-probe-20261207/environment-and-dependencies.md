# S1 运行环境与依赖记录

- 采集时间：2026-12-07（Asia/Shanghai）
- 机器：Intel Core Ultra 9 285H / Windows 11 专业版 10.0.26300（64 位）
- 显卡：Intel Arc 140T GPU (16GB)、NVIDIA GeForce RTX 5060 Laptop GPU
- 实验目录：`experiment/s1-webgl-probe/`（独立工程，未接入生产视频链）

## 1. 运行时版本

| 组件 | 实际版本 | 说明 |
|---|---|---|
| Node.js | v24.18.0 | 实测 `node -v` |
| npm | 11.16.0 | 实测 `npm -v` |
| Remotion / @remotion/cli | 4.0.400 | 与 `unicore-video` 现有版本一致 |
| React / React DOM | 18.3.1 | R3F v8 的兼容版本 |
| three | 0.180.0 | 精确锁定，无 `^` |
| @react-three/fiber | 8.18.0 | 精确锁定，对应 React 18 |
| @react-three/drei | 9.122.0 | 精确锁定，对应 R3F v8 |
| Chrome | 158.0.8127.90 | 系统安装版，经 `--browser-executable` 指定 |
| FFmpeg / ffprobe | 9.0.2-full_build-www.gyan.dev | 用于校验与逐帧解码 |

锁文件：`experiment/s1-webgl-probe/package-lock.json`（126,024 bytes），所有版本均为精确版本。

## 2. WebGL 实际后端（关键证据）

用与渲染完全相同的 Chrome 启动参数 `--headless=new --use-gl=angle` 直接查询 WebGL 上下文，返回原文：

```
RENDERER:ANGLE (Intel, Intel(R) Arc(TM) 140T GPU (16GB) (0x00007D51) Direct3D11 vs_5_0 ps_5_0, D3D11)
VENDOR=Google Inc. (Intel)
VERSION=WebGL 2.0 (OpenGL ES 3.0 Chromium)
```

结论：本次渲染走的是 **硬件 GPU（Intel Arc 140T，ANGLE→Direct3D11）**，不是 SwiftShader 软件光栅。
说明：该查询是独立的环境探测，不是从渲染日志中提取；渲染日志本身不打印 GL 字符串。

## 3. 渲染参数

```
npx remotion render src/index.js S1Probe out/s1-webgl-probe.mp4 \
  --frames=0-77 --concurrency=1 --gl=angle \
  --browser-executable="C:\Program Files\Google\Chrome\Application\chrome.exe" \
  --codec=h264 --crf=18 --pixel-format=yuv420p
```

- Remotion 的 `--gl=angle` 映射为 Chrome 参数 `--use-gl=angle`（见 `@remotion/renderer/dist/open-browser.js`），未额外指定 SwiftShader。
- 单帧截图（still）使用同样参数，用于 S2 与关键帧原图。

## 4. 浏览器来源与偏差说明

Remotion 默认会下载 Chrome Headless Shell。本次下载在 9.5 MB / 102.3 MB 处停滞，已终止，未完成。
因此全部渲染改用**系统 Chrome 158**（`--browser-executable`）。

- 影响：浏览器版本与 Remotion 4.0.400 默认打包版本可能不同，存在版本漂移风险。
- 未发生：渲染报错、WebGL 上下文丢失、黑屏（见 `stability-report.md`）。

## 5. 安装范围

仅安装本工程运行所需依赖：`three`、`@react-three/fiber`、`@react-three/drei`，以及独立工程必需的 `remotion`、`@remotion/cli`、`react`、`react-dom`。

- 未升级 `unicore-video/` 的任何依赖。
- 未安装 `@remotion/three`。
- 未下载模型、外部贴图、HDR 或音乐。

npm 安装过程出现一条来自 drei 传递依赖的提示：`three-mesh-bvh@0.7.8` 标记为 deprecated（与较新 three 存在兼容性提示）。本探针未使用 BVH 功能，渲染未受影响；作为已知兼容性风险记录在 `technical-risks-and-next-step.md`。

另：当前 npm 的 allow-scripts 策略未执行 `esbuild@0.25.0` 的 postinstall；实际打包与渲染正常（esbuild 平台二进制来自 optional dependency）。原始安装输出见 `experiment/s1-webgl-probe/install.log`。

## 6. 未修改生产链

`git diff --stat bcaad92 HEAD -- unicore-video` 输出为空；T1、V1、V2 均未改动。