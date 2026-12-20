![随风漫剧台 · SuiFeng Anime Studio，月色下的山谷与剪辑时间线](assets/suifeng.svg)

# 随风漫剧台

**支持接入本地 Tela 漫剧整合包和 ComfyUI 整合包。** 有现成的整合包，可以直接选择本机目录。也可以把本地工作流与云端服务分配给不同的制作环节，在同一个项目里打磨剧本、管理角色参考图、调整分镜和选用视频版本。

[下载随风漫剧台 · Windows x64](https://github.com/rickSF/suifeng-anime-studio/releases/latest)　·　[下载使用手册 V1.0（PDF，28 页）](https://github.com/rickSF/suifeng-anime-studio/raw/main/assets/manual-v1.0.pdf)　·　[查看已知问题](https://github.com/rickSF/suifeng-anime-studio/issues)　·　[报告问题](https://github.com/rickSF/suifeng-anime-studio/issues/new?template=bug.yml)

## 接入本地整合包

主程序和本地整合包分开下载。已有整合包的用户可以跳过下载。只使用云端服务时，无需安装下面两项。

| 整合包与下载入口 | 选择哪个目录 | 在软件里怎样接入 |
| --- | --- | --- |
| [**下载 Tela 漫剧整合包 ↗**](https://ncn23j3mkzrg.feishu.cn/wiki/UUW8w5whgiMYSTkBz0DcVuQ2nZd?from=from_copylink) | 包含 `bin/tela.exe`、启动脚本和 `models/diffusion_models` 模型的根目录 | 展开「Tela 漫剧整合包」，选择根目录，校验目录并验证通道。 |
| [**下载 ComfyUI 整合包 ↗**](https://ncn23j3mkzrg.feishu.cn/wiki/FCWgw0KxaiOe5ckySCWcfUsjn5g?from=from_copylink) | 包含 `ComfyUI/main.py` 的整合包根目录。默认查找 `python/python.exe`，也可指定解释器。 | 展开「ComfyUI 整合包」，校验目录并验证通道。按需导入 API 格式的工作流 JSON。 |

打开「算力与整合包」中的「本地整合包配置」，完成上表步骤后保存配置。再到「算力来源路由」选择需要使用本地算力的环节。**通道验证成功后，仍需设置路由才会用于制作。**

> **下一阶段重点是本地整合包实测与优化。** 目前已支持目录接入与通道校验。不同显卡、驱动、模型和工作流的实际生成表现仍需逐项验证。遇到问题时，请在[反馈表单](https://github.com/rickSF/suifeng-anime-studio/issues/new?template=bug.yml)中选择对应整合包，注明整合包版本、显卡与显存、失败步骤及脱敏报错。无需上传模型或作品。

个人非商业用途。请阅读包内适用地区说明及各组件许可。

## 第一次使用

1. **下载。** 打开 [v1.0.7 发布页](https://github.com/rickSF/suifeng-anime-studio/releases/tag/v1.0.7)，在 **Assets** 中选择 `SuiFeng-Anime-Studio-1.0.7-Windows-x64.zip` 和同名的 `.zip.sha256`。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。
2. **校验并解压。** 按下方步骤核对下载文件，完整解压到一个新的、可写的目录。打开 `SuiFeng Anime Studio` 文件夹，双击 `H3-Studio.exe`。请保留同目录下的运行组件，并让日志窗口保持开启。
3. **接入服务。** 在「算力与整合包」中配置并验证自己要用的服务。Core 包不含模型权重、本地 GPU 推理环境、服务账号或额度。界面需要 Microsoft Edge WebView2 运行时。
4. **选定路由。** 在「算力来源路由」里核对指挥官、图片、配音和视频分别使用的平台、模型与账号。验证通过只说明能连接。实际制作按路由选择调用服务，可能产生第三方费用。

## 做一段试片

选择「新剧」，可以先试一段只有一个人物、一个场景的故事。把想要的情绪、镜头长度和结局一起交给指挥官。

> 雨停了，修伞的老人把最后一把伞挂到门外。拍一段约 12 秒的无对白短片。先给我两个结尾，等我选好再写分镜。

![六步制作流程，从剧本与分集、风格定调、可选资产到分镜与机检、视频生成和成片交付](assets/workflow.svg)

| 你想做的事 | 在制作台里这样操作 |
| --- | --- |
| 先把故事讲清楚 | 在「剧本与分集」反复修改，确认剧本后再启动制作。想逐步复核时可以选择手动审核。 |
| 不需要固定角色或道具 | 在第 03 步查看提醒后跳过。需要统一造型时再回来设置。 |
| 做到视频才发现参考图需要换 | 先暂停，在第 03 步对应卡片替换参考图，再回到视频步骤复核受影响的镜头。已有视频仍保留，新参考图用于后续生成。 |
| 想中途接手 | 点击「暂停制作」。已经提交到远端的任务会继续完成，费用按服务商规则结算。等状态变为「已暂停」，保存修改后点击「继续制作」。 |
| 分镜没通过检查 | 查看对应镜头的原因，调整对白、时长或提示词，保存后重新检查。 |

## 核对下载文件

在下载目录打开 PowerShell，运行下面的命令。两行摘要应完全一致，字母大小写不影响结果。

```powershell
$file = "SuiFeng-Anime-Studio-1.0.7-Windows-x64.zip"
(Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
((Get-Content -LiteralPath "$file.sha256" -Raw).Trim() -split '\s+')[0]
```

如果已安装支持发布证明的 GitHub CLI，可继续核验发布来源。

```powershell
gh attestation verify SuiFeng-Anime-Studio-1.0.7-Windows-x64.zip --repo rickSF/suifeng-anime-studio
```

GitHub Actions 的 Sigstore 证明把文件摘要与本仓库的公开发布工作流关联起来。它验证的是该工作流接收并证明的制品，无法证明公开仓库从源代码重建了应用。此版本未做 Windows 发行商签名。若摘要不符、来源异常或校验失败，请暂停运行，回到发布页核对版本。

## 升级与排查

- **准备升级。** 先备份项目目录并保留旧版，解压新版到另一个目录。遇到旧项目迁移提示时，先核对副本位置与可用空间，确认新副本能打开后再继续。
- **窗口打不开。** 检查压缩包是否完整解压、目录是否可写、WebView2 是否可用。查看日志窗口或 `data/logs` 中的第一条错误，记录报错时间。
- **任务看似停住。** 先查看制作状态和服务商任务记录。如果已经有远端任务号，优先查询原任务，避免重复提交和扣费。
- **使用范围。** 请查看包内 `licenses` 中各组件的许可和适用区域说明。使用第三方服务和素材前，请确认对应服务条款与授权。

## 作者与服务入口

在应用的「关于软件」中可以访问[作者的 B 站主页](https://space.bilibili.com/3546731499228115)。算力设置里，RunningHub 和贞贞 AI 工坊旁的「获取KEY」是推广链接。选择后会打开第三方注册页面。也可以自行访问服务商获取密钥。请只在自己的客户端中填写密钥。

## 报告问题与跟踪进度

从顶栏「反馈」进入「问题反馈」，选择「报告问题」，或直接填写 [GitHub 问题表单](https://github.com/rickSF/suifeng-anime-studio/issues/new?template=bug.yml)。请提供版本、操作步骤、预期结果和实际情况。

**反馈是公开的。** 请遮挡密钥、账号、个人路径、订单号和未公开的作品内容。只粘贴必要的脱敏报错片段，不要上传配置文件、完整日志或整个项目。

点击「同步公开反馈」可查看公开问题。按需开启「运行时每 6 小时同步」，默认关闭。「本机待修」只供本机跟踪，不会修改 GitHub 上的问题状态。
