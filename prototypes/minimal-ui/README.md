# Z30 操控模拟器

下载 [Z30-Minimal.html](Z30-Minimal.html)，用浏览器打开。默认进入取景，屏幕下方的模拟按键按功能分组，位置与机身有区别。

![极简设置和按键](menu-demo.png)

| 操作 | 结果 |
| --- | --- |
| 取景时短按 MENU 或 M | 松开后打开六宫格极简菜单 |
| 取景时按住 MENU 或 M 达 600 ms | 直接进入原厂菜单示意，释放不重复打开 |
| 更多设置 | 进入原厂菜单示意，左右切换标签 |
| 方向键、前后拨轮、OK 或 Enter | 选择与确认，返回键或 Esc 取消 |
| 半按快门或空格 | 退出菜单回到取景 |
| Fn1 或 F | 左侧切换滤镜，后拨轮选滤镜，前拨轮调强度 |
| DISP 或 D | 隐藏或显示取景信息 |
| i 或 I | 快捷设置 |
| Fn2、ISO、± | 对焦模式（可重设）、感光度、曝光补偿 |

可选择本地照片或主动开启电脑摄像头。画面仅在本机预览。滤镜为 CSS 模拟，曝光、对焦、图像效果等主要用于验证操作流程，回放只预览当前画面，刷新重置。原厂菜单覆盖范围见下表。

600 ms 是原型参数。机身开发仍需确认 MENU 的按下和释放消息，以及如何延迟原厂打开动作并避免重复触发。参考 [ISO 按键处理](../../src/z30_extensions/features/photo/iso_double_click.py) 和 [菜单恢复](../../src/z30_extensions/features/menu/tab.py)。本原型不包含机身补丁。

![滤镜选择](filters.png)
![取景](live.png)

## V4 拍摄设置与原厂功能核对

![照片快捷设置](quick-v4.png)

按 i 进入照片快捷设置，按「连拍」或 R 选择释放模式。选择低速连拍后可调 1–4 幅/秒，选择自拍后可调延迟、张数和间隔。白平衡下可选自动偏好、荧光灯类型、预设槽或以 100 K 为步长的模拟色温。先选择模式，再进入细项，返回仅取消当前细项。照片的快捷入口和菜单共享选项，视频设置另存于当前页面内存。

| 按 Z30 手册核对的菜单 | 有模拟设置的项目 | 仅显示原厂操作路径 |
| --- | --- | --- |
| [照片 i 菜单](https://onlinemanual.nikonimglib.com/z30/zh-cn/07-02.html) | 11 / 12 | Wi-Fi 连接 |
| [照片拍摄](https://onlinemanual.nikonimglib.com/z30/zh-cn/09-03.html) | 23 / 34 | 重设、存储文件夹、文件命名、管理优化校准、闪光控制、自动包围、多重曝光、HDR、间隔拍摄、延时摄影视频、焦距变化拍摄 |
| [视频拍摄](https://onlinemanual.nikonimglib.com/z30/zh-cn/09-04.html) | 21 / 26 | 重设、文件命名、管理优化校准、释放模式（保存帧）、时间码 |

数量统计的是顶层入口，部分设置仅选取代表性档位。仅显示路径的项目不会启动机身菜单。其他标签仍为示例。浏览器测试检查了照片和视频菜单的 60 项能进入对应页面并返回，未验证机身功能。

### 实机移植待验证

- 先保留原厂 MENU、i 和释放模式键，极简入口先做成可关闭的附加页。未证明长按恢复可靠前，不让其成为唯一入口。
- 逐项比对原厂当前值、可用档位、禁用条件和实际拍摄结果。原厂改值后再打开极简页，检查回读。切换拍摄模式、换镜头、断电重启后重复检查。
- 低速、高速、延长连拍和自拍分别试拍，检查实际张数与缓存恢复，另测静音、RAW、LUT 组合。色温、自动白平衡、手动预设需对照 JPEG 和拍摄信息。
- 确认原厂菜单、固件版本页和无补丁启动均可用。任何失败均应保留原厂入口，暂停对应自定义控制上机。

# Nikon Z30 照片直出开发笔记

依据 [Wonder Lantern Z30 d7a6c1d](https://github.com/WonderLantern/wonder-lantern-z30/tree/d7a6c1d6a3e820eb6a401bb5e95f67afa85e02df)。以下是设计与试拍建议，不能作为卡文件加载。

## 先手动试出喜欢的风格

在电脑端用仓库的 [LUT 转换器](../../docs/lut-tutorial.md) 将内置预设按下表顺序放入空白测试卡的 01–04 槽。现有菜单中分别调节各项，换槽后记得手动重设颗粒、柔焦和日期。所有数值均为未实拍的起点。

| 槽位与用途 | 内置文件 | 强度 | 颗粒 | 柔焦 | 日期 |
|---|---|---|---|---|---|
| 01 日光人像 | kodak-portra-400.cube | 50% | FUJI400 1 | 白柔弱 | 关 |
| 02 暖调旅行 | kodak-gold-200.cube | 75% | FUJI400 2 | 关 | 橙色年月日 |
| 03 黑白街头 | kodak-trix-400.cube | 100% | HP5 3 | 关 | 关 |
| 04 夜景灯光 | kodak-5219t.cube | 50% | 关 | 黑柔弱 | 关 |

第一轮固定曝光、白平衡和优化校准，拍 NEF+JPEG，关闭颗粒的 NEF 写入。每个场景依次拍原厂、仅 LUT、叠加其余效果三张。对比肤色、天空渐变、暗部噪点和灯牌高光。取景色彩只作参考，检查实际 JPEG。额外记录切槽后首张等待时间和连拍写卡时间。

## 开发顺序

1. 先实现配方选择。第一版只联动照片 LUT、强度、颗粒、柔焦和日期。云创色彩与 LUT 互斥，进入云创时提示用户。保留用户原有 NEF 写入选择，不跟配方更改。按槽位绑定时记录 LUT 名称以识别换卡错配。
2. 增加独立的配方菜单，先不改变 Fn+拨盘习惯。应用前检查所有模块、文件和参数，缺项则保持原设置。先保存切换前的快照，等色彩加载成功再启用其余效果。切换失败恢复快照。手调任一参数后显示“自定义”。测试重启后各项是否一致。
3. 水印先做固定英文签名，构建时生成字模，复用日期定位与方向处理。现有日期字库以数字为主。任意中文、Logo 和带边框的参数条另做布局与耗时验证。水印会写入 JPEG 像素。

## 源码入口

路径相对 src/z30_extensions/。电脑端 Python 生成机身执行的 ARM 代码。优先沿用内置 WL.PATCH 路线，[独立 Mod 框架已暂停](../../docs/mod-framework-architecture.md)。

| 任务 | 文件及注意事项 |
|---|---|
| 色彩切换 | features/photo/color_mode.py、photo_lut_strength_ui.py、fn_lut_strip.py。WL.CFG 同时管理两个色彩引擎，复用现有切换和预览刷新逻辑 |
| 其他状态 | features/photo/film_grain_ui.py、soft_focus_ui.py、date_stamp_ui.py。分别涉及 WL-FILM.CFG、WL-SOFT.CFG、WL-STAMP.CFG，多个文件分开写入要考虑中断恢复 |
| 配方菜单 | features/menu/slots.py、features/sound/shutter_sound.py。参考 docs/ui-qemu.md，现有自绘页最多 8 行 |
| 新水印 | host/date_stamp.py 是电脑端参考，features/photo/date_stamp.py 是机身端实现。用 tools/verify_date_stamp.py 对比输出，覆盖横竖拍、不同尺寸和亮暗背景 |
| 性能 | features/photo/pipeline.py 将图像按条带处理，MAX_STAGES 为 4。配方只协调参数，无须增加全图处理步骤 |

## 上机前

核对设定菜单的固件版本和项目要求 C 1.20，留存[尼康原厂文件](https://downloadcenter.nikonimglib.com/en/download/fw/556.html)。按 [项目安装说明](../../docs/gui-tutorial.md) 核对所用发布版和匹配的加载器。首次刷入第三方加载器有机身无法启动的风险。关机取卡只能停用卡上扩展，不能卸载加载器。常规刷回原厂需要仍能进入升级页面。

本地测试在仓库目录运行，PowerShell 命令如下。

```powershell
$env:PYTHONPATH='src;tests'
python -m unittest test_date_stamp test_film_grain test_lut
```

本次通过 43 项。缺少 Z_30_0120.bin，跳过 5 项颗粒模块构建测试。未构建固件，未实机验证。
