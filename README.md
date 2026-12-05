# 行空板桌宠

硬件和软件在同一条 `main`。改代码从 `main` 拉短分支，开 Pull Request，仓库主人看过再合并。协作方式见 [CONTRIBUTING.md](CONTRIBUTING.md)，完整规则见 [docs/开发与代码提交规范.md](docs/开发与代码提交规范.md)。

板子是行空板 K10。上面跑的是已经编译好的表情屏，屏幕上是一只胸前印着 USST 的机器人。电脑这一侧的桌面客户端还没写。板子固件里没有云端地址，桌面端要接它，走蓝牙，不走云。

## 现在有什么

| 路径 | 内容 |
|---|---|
| [hardware/](hardware/README.md) | 从板上读出的固件、536 帧界面、上机检查 |
| [software/](software/README.md) | 桌面客户端。目录先占着，程序还没写 |

## 板子对外怎么说话

广播名 `K10-test`。服务是 Nordic UART：

- 服务 `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
- 特征 `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`

固件字符串里的文本指令：`EMO:`、`SUB:`、`PCM:`、`SUBCLR`、`BEEP`、`MIC`、`ECHO`。表情名有平静、待机、开心、迎接、聆听、思考、讲解、指路、庆祝、转圈。播放日志的样子是 `play -> 开心`。

这些是从固件字符串里读出来的，还没有逐条在真机上对过。对过之后把结果写进 `hardware/tests/`。
