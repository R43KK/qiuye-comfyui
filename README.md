# 秋叶 ComfyUI 整合包下载 · Windows 解压即用版

秋叶 ComfyUI 整合包（绘世启动器版）的 Windows 整合包下载与中文使用指引：解压即用，不用自己配 Python 环境、不用装依赖，双击启动器就能打开 ComfyUI 出图。

- 主站：<https://qiuyecomfyui.cn/>
- 当前版本：2026.8 月整合包 `v3.2`（通用版）/ `v1.1`（Intel 显卡版）
- 压缩包体积：通用版 3.02 GB / Intel 显卡版 1.77 GB（整合包本体不含大模型）

> 整合包由 秋葉aaaki 制作发布，本仓库只提供下载指引与中文教程，不包含任何整合包文件。

## 下载

按自己的显卡选版本，**通用版和 Intel 显卡版二选一，不用全下**：

- 夸克网盘（主）：<https://pan.quark.cn/s/5df58841fcd5>
- 百度网盘（备用）：<https://pan.baidu.com/s/1uODFcyZu5BDuy0YWhteOgQ?pwd=aaki>（提取码 `aaki`）
- 解压密码：`bilibili-秋葉aaaki`（区分大小写）

| 版本 | 压缩包 | 给谁用 |
|---|---|---|
| 通用版 v3.2 | `ComfyUI-aki-v3.2.7z`（3.02 GB） | NVIDIA 显卡（主流）、大部分 Windows 用户 |
| Intel 显卡版 v1.1 | `ComfyUI-intel-aki-v1.1.7z`（1.77 GB） | Intel Arc 独显 / 核显用户 |

通用版 v3.2 核心组件：`ComfyUI v0.30.2`、`Python 3.13.11`、`torch 2.13.0+cu130`，适用于 Windows 10 / 11 64 位。

下载方式、网盘内文件清单和常见下载疑问：<https://qiuyecomfyui.cn/download.html>

## 安装（四步）

1. 用 7-Zip 或 Bandizip 把压缩包解压到纯英文、无空格的目录，例如 `D:\ComfyUI`
2. 进入目录双击绘世启动器
3. 等加载完成后，浏览器打开 `http://127.0.0.1:8188`
4. 把 Checkpoint 模型放进 `ComfyUI\models\checkpoints`，刷新后加载默认工作流点运行

完整安装步骤（含「写在前面」的视频演示）：<https://qiuyecomfyui.cn/install.html>

## 硬件要求（速查）

| 档位 | 参考配置 | 能做什么 |
|---|---|---|
| 极限 | 显存低于 3 GB 或无独显 | 加低显存参数仍可跑，纯 CPU 也能出图，最慢 |
| 最低 | GPU 4 GB 显存（如 GTX 1650）、内存 16 GB、50 GB SSD | SD 1.5 基础模型，需开低显存参数 |
| 主流 | 6 GB 显存（如 RTX 2060）+ 16 GB 内存 | 中等分辨率日常出图 |
| 常见工作流 | SDXL 约 12–16 GB；复杂工作流 20–30 GB+ | 看模型、分辨率与节点组合 |

低显存参数怎么加（`--lowvram` / `--novram` / `--cpu`、动态显存、精度压缩）：<https://qiuyecomfyui.cn/hardware.html>

## 常见报错

按症状直接找对应那一节：

| 症状 | 看这篇 |
|---|---|
| 双击后窗口一闪而过、启动没反应 | <https://qiuyecomfyui.cn/errors.html#startup> |
| 节点缺失、插件报错 | <https://qiuyecomfyui.cn/errors.html#plugin> |
| 模型找不到、模型列表是空的 | <https://qiuyecomfyui.cn/errors.html#model> |
| 显存不足、黑图、卡在图生图 | <https://qiuyecomfyui.cn/errors.html#memory> |
| CUDA、驱动、FP8 相关报错 | <https://qiuyecomfyui.cn/errors.html#gpu> |
| 端口被占用、网页打不开 8188 | <https://qiuyecomfyui.cn/errors.html#port> |
| 安装依赖失败 | <https://qiuyecomfyui.cn/errors.html#install> |
| 路径含中文、找不到文件 | <https://qiuyecomfyui.cn/errors.html#path> |

全部报错排查：<https://qiuyecomfyui.cn/errors.html>

## 启动器和插件

- **绘世启动器（秋叶启动器）**：一键启动、版本管理、装扩展插件、改启动参数。打不开 / 列表是空的 / 点了没反应 → <https://qiuyecomfyui.cn/launcher.html>
- **插件推荐与安装**：常用节点插件、GitHub 装不上怎么转 Gitee → <https://qiuyecomfyui.cn/plugins.html>

## 更多内容

- 版本对比（稳定版 / 新版 / 低显存优化）及各自适合谁：<https://qiuyecomfyui.cn/versions.html>
- 工作流入门（界面三块、默认工作流跑通、导入别人的工作流、提示词）：<https://qiuyecomfyui.cn/workflow.html>
- 更新日志（每个整合包版本改了什么）：<https://qiuyecomfyui.cn/changelog.html>
- 免责声明：<https://qiuyecomfyui.cn/disclaimer.html>
- 问题反馈：go1337@126.com

## 免责

- 整合包内均为开源组件的打包，未做破解或功能阉割
- 请勿将生成的图片用于违法违规用途
- 商用前请自行确认模型许可与所在地区的法律要求
