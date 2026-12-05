# 硬件

行空板 K10 上已经烧好的表情屏放在这里。正文是中文，文件名用英文。

| 路径 | 内容 |
|---|---|
| [firmware/k10-emotion.bin](firmware/k10-emotion.bin) | 从工厂应用分区读出的程序。烧回地址是 `0x10000`。`esptool image-info` 校验通过 |
| [frames/](frames) | 从固件里拆出的 536 张 240×240 界面帧，`frame_0000.jpg` 到 `frame_0535.jpg` |
| [tests/bringup-checklist.md](tests/bringup-checklist.md) | 样机上机检查。软件有了自动测试之后，再接到仓库的 GitHub Actions |

板子是 ESP32-S3，MAC `58:e6:c5:59:59:7c`，16MB 闪存、8MB PSRAM。串口上电打印 `idle mode`。固件标题是 `K10 emotion screen`，用 PlatformIO 的 `unihiker_k10` 编的。源码不在板子上，这里只有编译结果和拆出来的帧。

表情帧嵌在程序里。换掉 JPG 再烧回这份 bin，对不上就会在 `prepare` / `decomp` 失败。改表情要有原来的 PlatformIO 工程，那个工程不在这个仓库里。

另外两块分区还在板子上，没有放进仓库：`model` 是乐鑫语音命令包，`voice_data` 是提示音 `xiaoxin_20220718`。`fr` 分区是空的。

桌面客户端在 `software/`。
