Meta Quest 3 & XHand 遥操执行手册
一、 环境准备
1. 软件环境
*   操作系统: Ubuntu 22.04 或 24.04 (推荐)。
*   Python 版本: 3.12 (必须，因为 XHand SDK 对此版本支持最好)。
*   依赖工具: git, cmake, build-essential, adb (用于 Quest 连接)。
2. 硬件连接
*   PC 与 XHand: 确保 PC 与 XHand 控制盒通过网线连接，且处于同一网段。
*   PC 与 Quest 3: 
    *   无线模式: 处于同一 5G WiFi 下。
    *   有线模式 (推荐): 使用高质量数据线连接 USB 3.0 接口，并确保 PC 已安装 adb。
---
二、 核心组件安装
你需要依次安装三个关键模块：动作重映射引擎、XHand 驱动 和 遥操桥接包。
1. 安装动作重映射 (vr-dex-retargeting)
该模块将人类手部的 21 个 3D 坐标点映射为 XHand 的关节角度。
cd vr-dex-retargeting
# 安装必要的子模块
git submodule update --init --recursive
# 以可编辑模式安装
pip install -e .
2. 安装 XHand 官方控制驱动
你需要 RobotEra 提供的 .whl 安装包。
# 请确保文件名与你的系统和 Python 版本匹配
# 示例：xhand_controller-1.1.7-cp312-cp312-linux_x86_64.whl
pip install [你的路径]/xhand_controller-1.1.7-cp312-cp312-linux_x86_64.whl
3. 安装遥操桥接包 (franka_xhand_teleoperator)
这包含了 C++ 编写的高性能 IK（逆运动学）解算器。
cd franka_xhand_teleoperator
pip install -e .
---
三、 Meta Quest 3 客户端配置
1. 安装 VR App
1.  从 franka-vr-teleop (https://github.com/wengmister/franka-vr-teleop) 仓库下载最新的 .apk 文件。
2.  使用 SideQuest 或 adb 将其安装到 Quest 3：
        adb install hand_tracking_app.apk
    
2. 配置端口转发 (ADB)
为了保证低延迟，我们通过 USB 转发 Quest 发出的 UDP 消息（默认端口通常为 4242 或 12345）：
# 在 LeFranX 根目录下执行 adb 设置脚本
python src/lerobot/teleoperators/adb_setup.py
执行后，你应该能看到 forwarding tcp:XXXXX -> tcp:XXXXX 的提示。
---
四、 遥操运行步骤
第一步：启动 XHand 机器人
1.  开启 XHand 电源。
2.  确保你可以 ping 通机器人的 IP（例如 192.168.1.10）。
第二步：佩戴 Quest 3 并启动 App
1.  在 Quest 3 的“未知来源”中打开安装好的 VR App。
2.  进入 App 后，你应该能看到自己的虚拟手部模型在跟随你的手动作。
3.  注意：保持手部在 Quest 3 摄像头的正前方，以获得最佳追踪效果。
第三步：启动 Python 遥操程序
在 PC 终端运行以下指令：
场景 A：仅遥操 XHand 手部
python scripts/xhand/xhand_vr_teleoperator.py --robot-ip [XHAND_IP]
场景 B：遥操 Franka 机械臂 + XHand 手部（完整 LeVR 模式）
1.  首先在另一终端启动 Franka 服务端：
        cd franka_server/build
    ./franka_server [FRANKA_IP]
    2.  启动双机遥操脚本：
        python scripts/dual_robot/dual_vr_teleoperator.py --robot-ip [FRANKA_IP] --hand-ip [XHAND_IP]
    
---
五、 操作要点与校准
1.  初始姿态校准：
    *   程序启动时，系统通常会将你当前的 VR 手势记录为“零点”。
    *   建议在启动脚本的那一刻，你的手呈 平摊（五指伸直） 状态。
2.  动作范围限制：
    *   XHand 的手指关节有物理限位。如果你的手动作过大，算法会自动截断，这是正常保护现象。
3.  退出程序：
    *   在终端按 Ctrl+C。
    *   脚本会自动发送 stop 指令给机器人，将其置于安全阻尼状态。
六、 常见问题排查
*   问题：手部模型乱动或不跟随
    *   检查：确认 Quest 是否进入了休眠模式；确认 adb_setup.py 是否仍在运行。
*   问题：延迟很高
    *   检查：确保没有通过 WiFi 传输数据，而是使用了 USB 线并成功配置了 ADB 转发。
*   问题：ImportError
    *   检查：确认是否在 Python 3.12 环境下，且已执行过 pip install -e .。




## deployment
sudo chmod 777 /dev/ttyUSB0
python ~/VR/lerobot/src/lerobot/scripts/xhand/xhand_vr_teleoperator.py
adb程序检验
adb reverse tcp:8000 tcp:8000
adb kill-server
 adb start-server
数据录制
python ~/VR/lerobot/src/lerobot/scripts/xhand/xhand_vr_teleoperator_savedata.py