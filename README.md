# QX·AI Draw Studio (`08-ai-draw`)

一套**纯原生 `diffusers`（合规防封、不启 WebUI）**的 Google Colab 多模型 AI 绘画与改图工作流笔记本。

## 核心文件

- [`colab/ai_draw_studio_qxtime.ipynb`](colab/ai_draw_studio_qxtime.ipynb)：主工作流笔记本，可直接导入 Google Colab（菜单「文件 → 上传笔记本」），或推送到 GitHub 后一键打开。

## 为什么这套笔记本可以「当工作流用」

1. **最开头自选是否连接 Google Drive 直存（第 1 格）**
   - 勾选 `connect_google_drive` 后自动挂载云盘，建好 `MyDrive/<drive_work_folder>/outputs/`（出图与抠图直存，不怕断连丢图）与 `MyDrive/<drive_work_folder>/loras/`（长期存放 `.safetensors` 免每次重传）。
   - 支持 3 档 `download_mode`：默认 `auto`（连了 Drive 就静默直存不弹窗，没连 Drive 自动弹出浏览器下载），也可随时强制双份下载或仅静默保存。
2. **从小模型到 32B 旗舰全覆盖（第 2 格 · 15 项可选 + 自定义仓库）**
   - **轻量级 (2B–6B)**：`Anima-Base v1.0`、`Anima-Aesthetic`、`Anima-Turbo`、`FLUX.2 [klein] 4B`、`Z-Image-Turbo`
   - **中大型 (5B–12B)**：`MOSS-Image-SFT`（中文长文本 + JSON 布局控制）、`Krea-2-Turbo`、`Krea-2-Raw`、`FLUX.1-Krea-dev`
   - **大显存旗舰 (17B–32B)**：`Qwen-Image 2.1`（20B 中文海报排版旗舰）、`HiDream-I1-Full`（17B MoE 四编码器）、`FLUX.2-dev`（32B 文生图/改图）
   - **指令改图 (Edit)**：`Qwen-Image-Edit-2511`（中文修图）、`FLUX.1-Kontext-dev`（角色一致性精修）
   - *注：`Krea 3` 目前为 Krea 官方闭源 API 服务；开源最新权重为 `Krea-2-Turbo / Raw` 与 `FLUX.1-Krea-dev`。*
3. **本地上传 `.safetensors` + 5 槽位多 LoRA 实时热插拔（第 2b 格）**
   - 可一次上传多个本地 `.safetensors`（开启 Drive 时可自动同步备份到 `loras/` 目录），并同时配置最多 **5 个独立 LoRA 槽位与权重滑条**。
   - 支持 3 种写法：仅填文件名（自动在本地与 Drive `loras/` 查找，甚至可省略 `.safetensors` 后缀）、完整路径、或 Hugging Face 仓库（`owner/repo` / `owner/repo::file.safetensors`）。
   - 直接在已加载的底座管线上热切换，**无需重新加载 20B+ 主模型**。
4. **选项自动对应当前模型 & 显存防爆救援（第 4A / 4B / 5 格）**
   - 第 4A 格快捷表单（`steps=0` / `cfg=-1` 自动跟随当前模型推荐值）+ 第 4B 格动态响应式面板（`ipywidgets` 仅展开当前模型支持的控件）。
   - 自动按 T4 / L4 / A100 显存选择 `full_gpu` / `cpu_offload` / `sequential_offload` / `nf4_4bit`，推理 OOM 自动逐层卸载救援。
   - 第 5 格内置 `ZhengPeng7/BiRefNet` 一键智能抠透明底导出 PNG / WebP。
