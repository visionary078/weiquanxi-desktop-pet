# 一起改

完整规则在 [docs/开发与代码提交规范.md](docs/开发与代码提交规范.md)。这里是每天会用到的几条。

从最新的 `main` 拉一条短分支，一两天内开 Draft PR。不要建个人长期分支。

| 类型 | 例子 |
|---|---|
| 硬件 | `feat/hardware-短说明` |
| 软件 | `feat/software-短说明` |
| 修复 | `fix/短说明` |
| 文档 | `docs/短说明` |

只暂存这次的路径。不要 `git add .`。不要提交 `.env`、密钥和虚拟环境。

合并前：

1. 改了 `software/` 里已经有测试的目录，就跑那个目录的测试。还没有测试时，在 PR 里写明怎么点过，或者写「未验证」。
2. 改了 `hardware/` 的固件、表情或蓝牙，按 [hardware/tests/bringup-checklist.md](hardware/tests/bringup-checklist.md) 填写记录。没有样机就写「未上机」。
3. 项目负责人看过再合并进 `main`。

邀请队友时给 **Write**，不要给 Admin。
