# 银狼 999 卡带

一张可以拿在手里的《崩坏：星穹铁道》银狼卡带。正面三个「9」用 PCB 铜走线画成，斜线从蓝色阻焊里露出沉金，转动板子就能看到反光。翻到背面，是像素墨镜、驶过月面的列车，以及停在 **YES** 的 **TRY AGAIN** 菜单。

![蓝金收藏版正反面渲染，左侧是沉金 999，右侧是游戏重试画面](silver-wolf-999-display/preview.png)

喜欢这张卡带的话，欢迎点一下右上角的 **Star ⭐**。如果你打了样，也欢迎在 Issues 里晒一张实物照。

## 选一张卡带

| 版本 | 拿到裸板后 | 工程与打样文件 |
| --- | --- | --- |
| **蓝金收藏版 · TRY AGAIN** | 双面图案已经在板上，免焊、免供电，可以直接摆上桌 | [EDA 工程](silver-wolf-999-display/Silver-Wolf-999-Retry.epro2) · [Gerber](silver-wolf-999-display/Silver-Wolf-999-Retry-Gerber.zip) · [制板说明](silver-wolf-999-display/README.md) |
| **USB-C 发光版 · V0.2** | 焊好 USB-C、12 颗白色 LED 和 14 颗电阻后，设计为接入 5 V 点亮两侧 | [EDA 工程](dual-edge-cartridge/Silver-Wolf-999.epro2) · [Gerber](dual-edge-cartridge/Silver-Wolf-999-Gerber.zip) · [BOM、贴片坐标和装配说明](dual-edge-cartridge/README.md) |

两个版本的板形都是 **62 × 76 mm**。上沿的七枚触片用于还原卡带造型。收藏版打样选 **2 层 FR-4、1.6 mm、蓝色阻焊、白色丝印、沉金、普通锣边**，只做 PCB 裸板即可。

## 转一圈，再看看背面

下载独立 HTML 后用浏览器打开，即可离线拖动查看正反面。也可以下载 GLB 模型，或者把 A4 支架纸样按 100% 比例打印出来。[离线 3D 查看器](silver-wolf-999-display/rotate.html) · [GLB 模型](silver-wolf-999-display/Silver-Wolf-999-Retry.glb) · [背面大图](silver-wolf-999-display/back.png) · [纸支架 PDF](silver-wolf-999-display/stand-A4.pdf)

仓库中的预览图由制造文件渲染。两个版本均已通过数字工程检查，板材颜色、沉金反光和发光版的点亮效果仍待实物验证。

## 许可与署名

本项目是玩家制作的同人硬件。原创 PCB 设计及其配套工程、模型和渲染采用 CERN-OHL-P-2.0 开源。《崩坏：星穹铁道》及相关游戏名称、标识和美术元素的权利归各自权利人所有。[许可全文](LICENSE)
