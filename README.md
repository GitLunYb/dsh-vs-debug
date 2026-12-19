# dsh-vs-debug

针对消费级显卡部署的小模型（如Qwen4-35B-A3B等）对于较大工程的理解能力有限问题，开发了专门用于辅助小模型理解程序的一系列工具。
用本地大模型辅助 Windows C/C++ 调试。VS 2026 负责断点和单步，dsh 通过本机 MCP 工具读取证据。没有大模型也能用编号脚本独立核对。

假设计数器从 0 变成了 1。中间只加了一次，还是先加一、清零、再加一？这两种过程在起点和终点看起来一样。随包的 C 演示会走第二条路径，带你在 VS 里核对三次写入。

| 想解决的问题 | 本地操作 | dsh 技能 |
| --- | --- | --- |
| B · 输出字段来自哪一行 | 03 建索引，08 反查 | `/reverse-output` |
| A · 黄色箭头处两边的值是多少 | 04 连接，05 标记，06 查看 | `/vs-breakpoint` |
| C · 运行中有没有清零 | 07 读取事先采集的记录 | `/history-review` |
| 三类证据能否对应同一进程 | 09 本地联合核对 | `/abc-debug` |

## 下载

| 文件 | 适合谁 |
| --- | --- |
| **[完整离线包 · 含源码和 4 个 wheel](https://github.com/GitLunYb/dsh-vs-debug/raw/refs/heads/main/dsh-vs-debug.zip)** | 想直接安装或拷到离线机 |
| [轻量源码包](https://github.com/GitLunYb/dsh-vs-debug/raw/refs/heads/main/dsh-vs-debug-source.zip) | 想看源码，省去二进制依赖。运行前按包内 README 补齐 wheel |
| [SHA-256 校验值](./SHA256SUMS.txt) | 下载后核对文件 |

## 从演示开始

1. 完整解压 **dsh-vs-debug.zip**。把其中的 **11-ABC-debug** 文件夹复制到 `C:\AI\`，放在被分析的源码目录外。
2. 准备 Windows x64、Python 3.12 x64、VS 2026 的 C++ 桌面开发工作负载、MSVC v145 和 Windows SDK。确认命令行能运行 `python --version`。
3. 双击 **01-操作手册.html**，按第 1、2 节操作。先运行 **01-离线安装.cmd**。四个 Python 依赖已随包提供，安装时只从本地读取。
4. 需要模型解读时，准备好 dsh 桌面版和可用的本机模型，完全退出 dsh，再运行 **02-接入dsh.cmd**。它会备份并更新当前用户的桌面配置，安装四个技能。需要撤销时退出 dsh 再运行 **10-撤销接入.cmd**。只用本地脚本可跳过接入。
5. 用 VS 打开 `demo/ABCDemo.sln`，选 Debug x64。按手册在 `demo.c` 的 STOP 1 和 STOP 2 设断点，依次运行 03、04、05、07、09。第二次停住时应看到源为 1、目标为 0，历史为 **0 → 1 → 0 → 1**。按 F10 后运行 06，核对目标变为 1。

### 试着问一次

```text
/abc-debug reportCount 只调一次 abc_review。三行内说明赋值行、两边当前值、单步后预期值、保留的写入次数与变化、是否清零。缺失或不完整请明说。
```

## 使用范围

- 静态反查支持本地 C/C++ 源码。真实断点读取限本机 Windows 原生主 EXE 与对应 PDB。自定义监视项限 .c 帧中的简单标量和点号字段。
- 历史记录需在单独的仿真调试版本加入记录点，见 `demo/demo.c`、`tools/ct_history.h` 和 **02-功能讲解.html**。同进程匹配仍需人工核对信号、实例与周期。
- 已在公开 NASA cFS sample_app 函数的 Windows 测试副本上用 VS 2026、dsh 0.3.0-rc.2 自带命令行和本地 Qwen4 进行六组联合测试。部分系统调用由测试替身提供。结果仅覆盖这些预设场景，未验证完整 cFS 或 VxWorks 实机。
- 模型可能会错读字段或方向。请用本地读数和真实单步核实。调试记录和暂停会干扰时序。

## 隐私与依赖

启用前请确认 dsh 当前选中的模型及服务地址。源码片段、变量和日志可能随对话发给该模型。请勿上传个人配置、工程索引、实际日志或已安装的工作目录。问题反馈请使用演示工程或脱敏后的最小复现。

随包提供 pywin32、tree-sitter、tree-sitter-c 和 tree-sitter-cpp 的 Windows wheel。版本和哈希见 `tools/requirements.txt`，各自的许可文件保留在 wheel 中。模型权重、dsh、Python、Visual Studio 和 NASA 工程需另行准备，运行随包演示无需 NASA 源码。
