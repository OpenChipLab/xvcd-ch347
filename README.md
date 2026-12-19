# CH347 Xilinx Virtual Cable（XVC）

通过 CH347 把本地 JTAG 链提供给 Vivado 的 XVC 客户端。适合希望在 Vivado 里识别和调试 Xilinx FPGA 的用户。

**[Windows GUI 下载](https://github.com/OpenChipLab/xvcd-ch347/releases/tag/CH347_XVCD_GUI)** · [源码与原项目](https://github.com/AIOT-CAT/xvcd-ch347)

## 先识别器件

1. 按板卡说明接好 CH347 与 FPGA 的 JTAG，检查供电、地线和 I/O 电平。
2. Windows 解压 GUI 后启动 XVC 服务。先在本机使用，不要把可操作 JTAG 的服务直接暴露到公网。
3. 在 Vivado Hardware Manager 里连接该服务显示的主机和端口，先确认能看到目标器件，再选择位流下载。若链路不稳定，先降低 JTAG 时钟。

## 从源码构建

```text
git clone https://github.com/OpenChipLab/xvcd-ch347.git
cd xvcd-ch347
cmake -S . -B build
cmake --build build --config Release
```

- **Windows**：使用 Visual Studio 的 Developer PowerShell，按原项目要求准备 WCH 的 [CH347DLLA64.DLL](https://www.wch.cn/downloads/CH341PAR_ZIP.html)。
- **Linux**：先装 C/C++ 编译工具、CMake 和 libusb 1.0 开发包。上面的 Windows GUI 下载不是 Linux 安装包。

本项目源自 [AIOT-CAT/xvcd-ch347](https://github.com/AIOT-CAT/xvcd-ch347)，XVC 实现基于 [xvcd](https://github.com/tmbinc/xvcd)。


[更多 OpenChipLab 工具](https://github.com/OpenChipLab)
