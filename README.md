# 行空板 K10 表情屏程序

从当前接在这台电脑上的行空板 K10 里只读导出。芯片是 ESP32-S3（MAC `58:e6:c5:59:59:7c`），16MB 闪存、8MB PSRAM。板上没有源码，只有编译后的固件，所以这里是固件、从里面拆出的界面帧，以及能从字符串里确认的交互方式。

## 这是什么程序

串口一上电只打印 `idle mode`。固件里的标题是 `=== K10 emotion screen ===`。屏幕上播的是一只胸前印着 **USST** 的机器人，每帧 240×240，一共 536 帧，连在一起约 3MB。

用 PlatformIO 编的，板型 `unihiker_k10`，框架是 DFRobot 的 Arduino（`framework-arduinounihiker`），屏幕走 `TFT_eSPI`，蓝牙走 `NimBLE-Arduino`。应用描述里的工程名是 `arduino-lib-builder`，那是核心库的名字，不是这块表情屏的源码工程名。编译日期写的是 2023-02-08，那是 Arduino 核心的编译时间。

表情名（固件字符串里成对出现）：

| 中文 | 英文 |
| --- | --- |
| 平静 | calm |
| 待机 | idle |
| 开心 | |
| 迎接 | greet |
| 聆听 | listen |
| 思考 | think |
| 讲解 | speak |
| 指路 | guide |
| 庆祝 | celebrate |
| 转圈 | spin |

另外还有 `默认` 和 `neutral`。帧是按播放顺序拆出来的，固件里没有带每段的起止下标。动作比较大的一段在 `frame_0087` 到 `frame_0125` 附近（身体倾斜，对应转圈）；`frame_0226` 附近是抬手。其余帧主要是表情变化。

## 没有云端客户端

整份固件里没有 `http://`、`https://`、MQTT、WebSocket，也没有服务器域名。Wi-Fi 相关字符串只来自 ESP-IDF / Arduino 核心，程序自己没用。

和外界的通道是蓝牙。广播名是 `K10-test`，服务是 Nordic UART：

- 服务 `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
- 特征 `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`

固件里出现的文本指令是：`EMO:`、`SUB:`、`PCM:`、`SUBCLR`、`BEEP`、`MIC`、`ECHO`。`SUB:` 用来改字幕，`PCM:` 用来送音频，`MIC` / `ECHO` 是麦克风测试和 2 秒录音回放，`BEEP` 是蜂鸣。播放日志的格式是 `play -> 开心` 这种。

所以桌面端如果要接这块板，应该做蓝牙客户端，而不是云端客户端。云端要另做，固件里没有现成协议可以接。

## 另外两块数据分区

这两块不是表情屏画出来的界面，是行空板自带的乐鑫语音包，这次没有放进仓库：

- `model`（约 4.5MB）：ESP-SR，中文 MultiNet7，唤醒词模型 `wn9_nihaoxiaoxin`。命令表是空调/家电那套词，另外有唤醒词「小乐小乐」「小新小新」。
- `voice_data`（约 2.5MB）：提示音包 `xiaoxin_20220718`。

`fr` 分区是空的（全 `0xFF`）。

## 目录

- `firmware/k10-emotion.bin`：工厂应用分区里的程序，已截到校验和与 SHA256，`esptool image-info` 校验通过。烧回时地址是 `0x10000`。
- `extracted/frames/frame_0000.jpg` … `frame_0535.jpg`：从固件 DROM 里按 JPEG 标记拆出的 240×240 帧。

改界面不能只改这些 JPG 再指望原固件认出来。帧是编进程序里的，尺寸和顺序对不上就会在 `prepare` / `decomp` 失败。要改表情、字幕或蓝牙指令，需要原来的 PlatformIO 工程重新编译。那个工程不在这块板子上。
