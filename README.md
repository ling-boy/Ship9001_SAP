# Ship9001_SAP

船舶多协议数据采集与通信管理系统

## 项目描述

Ship9001_SAP（Ship 9001 System Application Platform）是一个专为船舶应用设计的多设备驱动和通信协议集成系统。该项目整合了多种通信方式（GPS、LoRa、蓝牙、4G 蜂窝网络、ESP8266 WiFi 等）和数据管理模块，支持通过 Modbus 协议进行设备控制和数据交互。

### 主要功能模块

- **设备驱动**: GPS、LoRa、蓝牙、4G（Cell4G）、ESP8266、USB 控制等
- **通信协议**: Modbus RTU/TCP 协议支持
- **数据管理**: 数据存储、数据包处理、注册管理
- **系统管理**: 软件看门狗、线程接收管理、通信管理
- **接入设备**: 多种外设接入与控制

## 环境要求

本项目的开发和运行环境要求如下：

- **操作系统**: Ubuntu ≥ 20.04 LTS 或 Linux 发行版
- **构建工具**: CMake ≥ 3.15
- **编译器**: GCC ≥ 9.1 / G++ ≥ 9.1
- **依赖库**:
  - **libmodbus**: ≥ 3.0.0（Modbus 协议库）
  - **标准 C++ 库**: C++11 及以上支持

### 硬件要求

- UART/USART 接口（用于 GPS、LoRa 等串口设备）
- USB 接口（USB 设备控制）
- 蓝牙模块支持
- 4G/LTE 模块支持
- WiFi 模块支持（ESP8266 或类似）

## 快速开始

### 克隆项目并进入项目目录

```bash
git clone <repository-url>
cd Ship9001_SAP
```

### 生成构建文件

```bash
cmake .
```

### 编译项目

```bash
make
```

或编译所有 C++ 文件：

```bash
g++ -g src/*.cpp -o WorkerSystem.exe -finput-charset=UTF-8 -fexec-charset=GBK
```

### 运行可执行文件

```bash
./WorkerSystem.exe
```

**注意**: 某些功能需要特殊权限，可能需要使用 `sudo` 运行。

## 项目结构

```
Ship9001_SAP/
├── CMakeLists.txt              # CMake 构建配置文件
├── CMakePresets.json           # CMake 预设配置
├── arm.toolchain.cmake         # ARM 交叉编译工具链
├── include/                    # 头文件目录
│   ├── access_device.h         # 设备接入模块
│   ├── bluetooth.h             # 蓝牙通信驱动
│   ├── communicaManage.h       # 通信管理
│   ├── dataStore.h             # 数据存储模块
│   ├── de_cell4g.h             # 4G/LTE 模块驱动
│   ├── esp8266.h               # ESP8266 WiFi 模块
│   ├── get.h                   # 数据获取接口
│   ├── gps.h                   # GPS 定位模块
│   ├── lora.h                  # LoRa 通信驱动
│   ├── packet_show.h           # 数据包展示
│   ├── protocol_process.h      # 协议处理
│   ├── registManage.h          # 注册管理
│   ├── softwarewdt.h           # 软件看门狗
│   ├── thread_recv.h           # 线程接收管理
│   ├── usart.h                 # UART 通信
│   └── usbctl.h                # USB 控制
├── src/                        # 源文件目录（对应的 .cpp 实现文件）
├── libmodbus/                  # Modbus 库
│   ├── include/
│   │   └── modbus/             # Modbus 头文件
│   ├── lib/                    # Modbus 动态库
│   └── share/                  # 文档资源
└── README.md                   # 本文件
```

## 模块说明

### 通信驱动模块

| 模块 | 说明 | 用途 |
|------|------|------|
| GPS | GPS 定位模块驱动 | 实时定位与导航 |
| LoRa | 长距离无线通信驱动 | 远程数据传输 |
| Bluetooth | 蓝牙通信驱动 | 短距离无线通信 |
| Cell4G | 4G/LTE 蜂窝网络驱动 | 移动网络连接 |
| ESP8266 | WiFi 模块驱动 | WiFi 网络连接 |
| USART | 串口通信驱动 | UART 设备通信 |

### 系统模块

| 模块 | 说明 |
|------|------|
| communicaManage | 统一的通信管理接口 |
| dataStore | 数据存储和缓存管理 |
| protocol_process | 数据协议处理与解析 |
| registManage | 设备注册与管理 |
| softwarewdt | 软件看门狗，监控系统健康状态 |
| thread_recv | 多线程接收管理 |

## 依赖库安装

### Ubuntu 20.04/22.04

```bash
# 更新包管理器
sudo apt update

# 安装基础构建工具
sudo apt install -y cmake gcc g++ make

# 安装 Modbus 库（可选，如果需要 Modbus 支持）
sudo apt install -y libmodbus-dev
```

### 从源码编译 Modbus

如项目自带 libmodbus，可在配置时链接项目内的库文件。

## 快捷指令

### 系统版本检查

```bash
# 检查 Ubuntu 版本
lsb_release -a

# 检查 Linux 内核版本
uname -r
```

### 编译工具检查

```bash
# 检查 CMake 版本
cmake --version

# 检查 GCC 版本
gcc --version

# 检查 G++ 版本
g++ --version

# 检查 Make 版本
make --version
```

### 权限配置

```bash
# 给予串口设备权限（如使用 UART 设备）
sudo chmod 666 /dev/ttyUSB0

# 给予视频设备权限（如使用摄像头）
sudo chmod 666 /dev/video0

# 或添加当前用户到 dialout 组（永久解决方案）
sudo usermod -a -G dialout $USER
# 需要重新登录才能生效
```

### 调试命令

```bash
# 列出串口设备
ls -l /dev/tty*

# 查看进程信息
ps aux | grep WorkerSystem

# 查看系统日志（如果应用输出到系统日志）
journalctl -f
```

## 构建和运行

### 使用 CMake 构建

```bash
# 清理之前的构建
rm -rf build/

# 创建构建目录
mkdir build
cd build

# 生成 Makefile
cmake ..

# 编译项目
make

# 运行
./WorkerSystem.exe
```

### 使用 make 直接编译

项目包含预定义的编译任务，可直接运行：

```bash
make -f Makefile build_all_cpp
```

### 交叉编译（针对 ARM 平台）

```bash
cmake -DCMAKE_TOOLCHAIN_FILE=arm.toolchain.cmake .
make
```

## 常见问题

### Q: 编译失败，提示找不到 libmodbus
A: 确保 libmodbus 库已安装或项目的 `libmodbus/` 目录完整。检查 CMakeLists.txt 中的库路径配置。

### Q: 运行时提示权限不足
A: 某些功能需要管理员权限，使用 `sudo ./WorkerSystem.exe` 运行，或配置设备权限。

### Q: 串口设备无法打开
A: 检查是否有权限访问 `/dev/ttyUSB*`，运行 `sudo chmod 666 /dev/ttyUSB0` 赋予权限。

### Q: 编码问题（中文乱码）
A: 编译时已指定字符编码 `-finput-charset=UTF-8 -fexec-charset=GBK`，确保源文件编码正确。

## 开发注意事项

1. **多线程同步**: 项目使用多个工作线程进行数据接收和处理，需要特别注意线程间的同步问题。
2. **资源管理**: 确保设备正确初始化和清理，避免资源泄漏。
3. **实时性**: GPS、LoRa 等传感器数据接收具有实时性要求，注意响应延迟。
4. **错误处理**: 通信失败、设备断开等异常情况需要妥善处理。


