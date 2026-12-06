# 智元灵犀X1模型推理与训练指南

## 概述

智元灵犀X1是一款模块化、高自由度人形机器人。其软件栈分为两部分：

1. **推理软件 (`infer`)**：基于AimRT中间件，包含模型推理、仿真、平台驱动和手柄控制模块，用于在仿真或真实机器人上运行训练好的强化学习模型。(本指南聚焦于模拟仿真运行）
2. **训练代码 (`train`)**：基于Isaac Lab/Isaac Gym，用于训练强化学习运动控制策略。

---
## 目录
- [1. 推理软件（Infer）安装与运行](#推理软件（Infer）安装与运行)
    - [1.1 系统要求与依赖安装](#系统要求与依赖安装)
        - [1.1.1 基础编译环境](#基础编译环境)
        - [1.1.2 安装ROS2 Humble](#安装ROS2-Humble)
        - [1.1.3 安装仿真环境依赖](#安装仿真环境依赖)
    - [1.2 获取代码与编译](#获取代码与编译)
    - [1.3 运行仿真](#运行仿真)
    - [1.4 手柄操控](#手柄操控)
- [2. 模型训练（Train）安装与运行](#模型训练(Train)安装与运行)
    - [2.1 环境配置](#环境配置)
    - [2.2 模型训练](#模型训练)
        - [2.2.1 开始训练](#开始训练)
        - [2.2.2 回放](#回放)
    - [2.3 模型导出](#模型导出)
    - [2.4 Sim2Sim验证（使用MuJoCo）](#Sim2Sim验证使用MuJoCo)
    - [2.5 训练时的手柄控制](#训练时的手柄控制)
- [3.许可](#许可)

## 1.推理软件 (`infer`) 安装与运行
<a id="推理软件（Infer）安装与运行"></a>

### 1.1 系统要求与依赖安装
<a id="系统要求与依赖安装"></a>

### 推荐配置
| 组件 | 推荐配置 |
| :--- | :--- |
| **操作系统** | Ubuntu 22.04 LTS |
| **CPU** | Intel Core i7 (第7代) / AMD Ryzen 5 或更高 |
| **内存** | 32 GB |
| **GPU** | NVIDIA GeForce RTX 3070 (8GB显存) |
| **GPU驱动** | 版本 535.129.03+ |
| **存储** | 50 GB 可用空间的 SSD |

#### 1.1.1 基础编译环境
<a id="基础编译环境"></a>
- 安装[GCC-13](https://www.gnu.org/software/gcc/gcc-13/)。
- 安装[cmake](https://cmake.org/download/)3.26以上版本。
- 安装[ONNX Runtime](https://github.com/microsoft/onnxruntime)。
```bash
sudo apt update
sudo apt install -y build-essential cmake git libprotobuf-dev protobuf-compiler

git clone --recursive https://github.com/microsoft/onnxruntime

cd onnxruntime
./build.sh --config Release --build_shared_lib --parallel

cd build/Linux/Release/
sudo make install
```

#### 1.1.2 安装ROS2 Humble
<a id="安装ROS2-Humble"></a>

1.  **确保支持`UTF-8`**：
    ```bash
    sudo apt update && sudo apt install locales
    sudo locale-gen en_US en_US.UTF-8
    sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
    export LANG=en_US.UTF-8
    ```
2.  **添加`ROS2 apt`仓库**：
    确保`Ubuntu Universe repository`生效
    ```bash
    sudo apt install software-properties-common
    sudo add-apt-repository universe
    ```
    添加`ROS2`的`Github`仓库。**`Github`仓库需要较稳定的网络环境，如后续安装失败可自行寻找`Gitee`镜像替换指令中的`Github`地址**。
    ```bash
    sudo apt update && sudo apt install curl -y
    export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
    curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo     ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
    sudo dpkg -i /tmp/ros2-apt-source.deb
    ```
3.  **安装ROS2包**:
    ```bash
    sudo apt update
    sudo apt upgrade
    ```
    
    安装`ROS2 Humbel Desktop`版本包
    ```bash
    sudo apt install ros-humble-desktop
    ```
    
#### 1.1.3 安装仿真环境依赖
<a id="安装仿真环境依赖"></a>

```bash
sudo apt install jstest-gtk libglfw3-dev libdart-external-lodepng-dev
```

### 1.2 获取代码与编译
<a id="获取代码与编译"></a>

由于`AimRT`依赖较多，建议使用`Gitee`镜像加速下载。**若在使用仓库提供的`Gitee`源环境变量仍出现网络不通情况可自行在`Gitee`上寻找可用的`AimRT`镜像手动安装**。
```bash
# 获取仓库代码
git clone https://github.com/AgibotTech/agibot_x1_infer.git

# 进入仓库
cd agibot_x1_infer/

# 使用提供的 gitee 源环境变量
source url_gitee.bashrc

# 确保 ROS2 环境已激活
source /opt/ros/humble/setup.bash

# 编译
./build.sh $DOWNLOAD_FLAGS
# 运行测试 (可选)
./test.sh $DOWNLOAD_FLAGS
```
编译完成后，可执行文件位于`agibot_x1_infer/build/`目录下。

### 1.3 运行仿真
<a id="运行仿真"></a>

**在运行前请插入手柄手柄接收器**。若在AimRT图标出现前崩溃请确认前置环境依赖是否安装完善，若在AimRT图标出现后崩溃请确认是否插入手柄。
```bash
cd build/
./run_sim.sh
```
运行成功后有窗口打开并显示机器人仿真画面。

### 1.4 手柄操控
<a id="手柄操控"></a>
具体内容参见[手柄模块](https://github.com/AgibotTech/agibot_x1_infer/blob/main/doc/joy_stick_module/joy_stick_module.zh_CN.md)。
**注：仿真时，先将机器人切换至`ZERO`状态，然后点击`reset`让机器人站立，再切换至行走模式**。
1.  启动程序后，默认状态为`idle`。
2.  按手柄上的`START`键切换到`idle`空闲状态。按手柄上的`BACK`键切换到`keep`保持状态
3.  按`B`键切换到`zero`归零状态。按`A`键切换到`stand`站立状态。按`X`键切换到`walk_leg`行走状态。按`Y`键切换到`walk_leg_arm`行走状态。
4.  在仿真界面中，点击`Reset`按钮，使机器人调整到站立准备姿态。
5.  在行走模式下，按住 LB，同时：
    - 推动`左摇杆`控制机器人行走。
    - 推动`右摇杆`控制机器人转弯。
6.  在任何状态，按 RB 键可以挥手 (需在 keep, stand, walk_leg 状态)。按 START 键可随时切回`idle`状态。

## 2. 模型训练(Train)安装与运行
<a id="模型训练(Train)安装与运行"></a>

### 2.1 环境配置
<a id="环境配置"></a>

推荐使用`Conda`进行虚拟环境的配置:
1. 创建一个`Python 3.8`的虚拟环境:
    - `conda create -n myenv python=3.8`
2. 在环境中安装`pytorch 1.13`和`cuda-11.7`:
    - `conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.7 -c pytorch -c nvidia`
3. 安装`numpy-1.23`:
    - `conda install numpy=1.23`
4. 安装`Isaac Gym`:
    - 下载并安装[Isaac Gym Preview 4](https://developer.nvidia.com/isaac-gym)
    - 安装依赖`cd isaacgym/python && pip install -e .`
    - 运行示例`cd python/examples && python 1080_balls_of_solitude.py`
5. 安装代码训练(Train)依赖:
    - 克隆Train仓库`git clone https://github.com/AgibotTech/agibot_x1_train.git`
    - 安装依赖`cd agibot_x1_train/ && pip install -e .`

### 2.2 模型训练
<a id="模型训练"></a>

#### 2.2.1 开始训练
<a id="开始训练"></a>

`python scripts/train.py --task=x1_dh_stand --run_name=<your_run_name> --headless`
- --task: 任务名，对应`envs/`目录下的配置。
- --run_name: 本次训练运行的标识名称。
- --headless: 无头模式（不显示GUI），适用于服务器训练。
- 模型将保存在`logs/<experiment_name>/exported_data/<date_time>_<run_name>/`目录下。

#### 2.2.2 回放
<a id="回放"></a>

观察模型在仿真中的表现:
- `python scripts/play.py --task=x1_dh_stand --load_run=<date_time>_<run_name>`

### 2.3 模型导出
<a id="模型导出"></a>

训练完成后，需要将模型导出为推理软件可用的格式
1. 导出`JIT`模型:
   - `python scripts/export_policy_dh.py --task=x1_dh_stand --load_run=<date_time>_<run_name>`。
2. 导出`ONNX`模型(用于infer):
   - 在训练仓库的 `humanoid/` 目录运行 `python scripts/export_onnx_dh.py --task=x1_dh_stand --load_run=<训练运行目录名>`（参见[上游 ONNX 导出说明](https://github.com/AgibotTech/agibot_x1_train/blob/main/README.zh_CN.md#生成onnx模型)）。
   - 导出的`ONNX`模型位于`log/exported_policies/<date_time>/`目录下。需要将其复制到`infer`工程配置文件中`policy_file`字段指定的路径。
   - 关于`ONNX`的具体配置可参见[RL控制模块](https://github.com/AgibotTech/agibot_x1_infer/blob/main/doc/rl_control_module/rl_control_module.zh_CN.md)

### 2.4 Sim2Sim 验证（使用 MuJoCo）
<a id="Sim2Sim验证使用MuJoCo"></a>

用于在`MuJoCo`仿真器中验证策略的迁移性:
- `python scripts/sim2sim.py --task=x1_dh_stand --load_model /path/to/exported_policies/`

### 2.5 训练时的手柄控制
<a id="训练时的手柄控制"></a>

在运行`play.py`或`sim2sim.py`时，可以使用手柄控制机器人：
- 按住`LB`同时转动摇杆可以控制机器人前后，左右和旋转
- 在[Agibot_X1_Train_Readme文件](https://github.com/AgibotTech/agibot_x1_train/blob/main/README.zh_CN.md)最后部分可见手柄使用图

## 3. 许可
<a id="许可"></a>

- 本指南采用 [MIT License](LICENSE) 许可。
- 本教程所描述和引用的推理软件与训练代码来自 **[Agibot_X1_Infer](https://github.com/AgibotTech/agibot_x1_infer)**和**[Agibot_X1_Train](https://github.com/AgibotTech/agibot_x1_train)**，其源代码与数据遵循其自身的开源许可证：**Mulan Permissive Software License，Version 2 (Mulan PSL v2)**。
- 重要声明：本指南根据官方文档和实践经验整理而成，仅供参考。实际操作中请结合官方最新文档，并严格遵守安全规范。作者不对因使用本指南造成的任何损失负责。
