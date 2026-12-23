# 加密电脑上调试报 GDB version 错误，或者 JLink 调试无法暂停

## 问题说明

客户电脑安装了 IP-guard 等透明加密/终端管控软件，在 Nuclei Studio 中打开调试时，出现报错弹框：

```
'Launching test1_debug_jlink' has encountered a problem.

Could not determine GDB version after sending:
D:\NucleiStudio\toolchain\gcc\bin\riscv64-unknown-elf-gdb.exe --version, response:
```

![](asserts/images/30/30-1.png)

在命令行中手动执行同样的 `riscv64-unknown-elf-gdb.exe --version`，可以看到 gdb 内置的 Python 初始化失败，报出类似如下错误：

```
Python path configuration:
  PYTHONHOME = (not set)
  PYTHONPATH = (not set)
  program name = 'python'
  ...
Fatal Python error: init_fs_encoding: failed to get the Python codec of the filesystem encoding
Python runtime state: core initialized
ValueError: source code string cannot contain null bytes

Current thread 0x00000494 (most recent call first):
<no Python frame>
```

![](asserts/images/30/30-2.png)

除 GDB 版本探测失败外，同一个客户的 JLink + Nuclei Studio（Eclipse 版本）调试时还出现**无法暂停**程序的问题。

这个问题有以下特点：

- 客户电脑是加密电脑，安装了 IP-guard 加密软件；
- 同样一套 toolchain，在 VSCode 中使用正常；
- 使用 AI 工具打开调试也正常；
- 客户处理器为 N100EM，换普通电脑后一切正常。

## 解决方案

经过定位，以上问题（gdb --version 失效、JLink 调试无法暂停）**均由 IP-guard 加密软件对进程和文件的拦截导致**，不是 IDE、GDB 或工具链的 bug，需要把调试相关程序加入 IP-guard 白名单后才能正常工作。

原因说明：`riscv64-unknown-elf-gdb.exe` 内置了 Python 解释器，启动时要从同目录的 `python38.zip` / `DLLs` / `lib` 加载 `encodings` 等标准库模块。gdb 进程不在 IP-guard 白名单时，读取到的文件内容会被加密软件篡改（含 null bytes），Python 初始化失败，gdb 异常退出，IDE 的 `--version` 探测就拿不到结果。JLink 调试无法暂停也是加密软件拦截调试进程间通信导致的。

之所以 VSCode 和 AI 工具正常，是因为 IP-guard 按进程/进程链放行：VSCode 或 AI 工具的进程在白名单内，或其调用链未被加密策略拦截，所以同一套工具链换个程序调用结果就不同。

可以将以下程序/目录及以其他相关的路径加入 IP-guard 白名单（放行或排除加密）或者关闭加密/终端管控软件：

```
D:\NucleiStudio\NucleiStudio.exe
D:\NucleiStudio\toolchain\gcc\bin\riscv64-unknown-elf-gdb.exe
D:\NucleiStudio\toolchain\gcc\bin\python38.dll
D:\NucleiStudio\toolchain\gcc\bin\python38.zip
D:\NucleiStudio\toolchain\gcc\bin\DLLs\
D:\NucleiStudio\toolchain\gcc\bin\lib\
C:\Program Files\SEGGER\JLink_V844\JLinkGDBServerCL.exe
C:\Program Files\SEGGER\JLink_V844\JLink.exe
```

如果使用 OpenOCD，还需加入：

```
D:\NucleiStudio\toolchain\openocd\bin\openocd.exe
```

建议直接把整个 `D:\NucleiStudio\` 安装目录加入白名单/排除目录，避免遗漏其他工具（gcc、make、cmake 等）。

加入白名单后，可以按以下步骤验证：

1. 在命令行执行 `riscv64-unknown-elf-gdb.exe --version`，能正常输出 `GNU gdb (GDB) ...` 版本横幅即表示放行成功；
2. 重启 IDE，重新打开调试，确认不再弹出 `Could not determine GDB version`；
3. 使用 JLink 调试，确认暂停/断点功能恢复正常。

> 说明：不建议忽略 GDB 版本探测失败的弹框。Python 初始化失败意味着 gdb 的脚本/变量格式化功能异常，后续调试中的变量显示、断点、暂停都可能出问题。必须从加密软件白名单层面彻底解决。
