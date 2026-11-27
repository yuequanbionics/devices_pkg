# Y_Hand_M2 ROS 节点

`Y_Hand_Node`是 Y-Hand SDK(C++) 提供的原生 ROS 2 节点，作为整套机械手的**统一对外接口节点**。<br>
所有 Y-Hand 的控制逻辑都通过这个 ROS2 节点作为入口: <br>
1. 底层：节点内部调用 **Y-Hand C++ 驱动库**，直接操作 24 个电机；
2. 上行（反馈）：读取 24 台电机状态 + 板载其他传感器数据，封装后发布到 ROS2 相应 Topic；
3. 下行（控制）：外部 ROS2 程序向对应控制 Topic 下发指令，由节点转发给底层 C++ 驱动执行电机控制。<br>

## 1. 构建
环境要求：已安装 ROS 2 与 colcon，并已 source ROS 2 环境。<br>
代码要示： SDK-ROS2 仓库和 SDK 子仓库均需 clone 到本地。

两个仓库可以用一条命令 clone:
```bash
git clone --recurse-submodules git@github.com:yeuquanbionics/devices_pkg.git
```
<br>

如果只 clone 了主仓库未 clone 子仓(C++ SDK)，SDK-ROS 也提供了一个脚本来完成子仓 clone:
```bash
./pull_sdk.sh github
```
<br>

构建命令如下（devices_pkg目录下执行）：

``` bash
cd devices_pkg
source ./install/setup.sh

colcon build
```

> 注意： <br>
> Y_Hand C++ SDK 的配置文件 (/devices_pkg/sdk/config/YAML/Y_Hand_M2/out/TOP.yaml) <br>
> 以及 TOP.yaml 调用的其它 .yaml 文件如果产生了修改，需要重新 `colcon build` 才会同步到ROS。

<br>

## 2. 运行
因为节点以相对路径构建，所以运行时必须在 devices_pkg 目录下。

### 2.1 手动配置 launch 文件启动
```bash
ros2 launch devices_pkg yhand_launch.py
```
<br>
launch 文件中需要手动指定Y_Hand_M2设备如下配置：<br><br>
1. PC_IP：控制Y_Hand的PC (即运行C++ SDK或Y_Hand ROS 节点的PC) 的IP地址；<br>
2. SN： Y_Hand 唯一SN码；<br>
3. ID： Y_Hand ID，一般情况下保持默认即可；<br>
4. IP： Y_Hand IP 网关，保持默认
<br><br>
yhand_launch.py 文件中对应部分如下：<br>

```python
    config_dev_1 = """
PC_IP: 192.168.3.245
SN: 1Y2S2608003M
Boards:
  - Id: 101
    IP: 192.168.3.101
    # Port: 19001
"""
```
<br>
launch 文件还支持分别配置每台电机的电流上限 (调节范围0~2，单位A)：<br>

```python
    #最大电流限制参数(28个)
    max_cur_limit_1 = [0.5,0.5,0.5,0.5,0.5,0.5,0.5,
                       0.5,0.5,0.5,0.5,0.5,0.5,0.5,
                       0.5,0.5,0.5,0.5,0.5,0.5,0.5,
                       0.5,0.5,0.5,0.5,0.5,0.5,0.5]
```


### 2.2 自动获取参数脚本启动

```bash
ros2 launch devices_pkg yhand_m2_auto_launch.py
```
<br>
脚本会调用Get_SN 工具读取设备 SN。

> 注意：<br>
> 脚本只支持同时连接左右两只手的情况，不支持同为左手或同为右手。<br>
> 同时，两只手的ip要配置正确。

# 3. 话题与消息
<br>

| 话题 | 消息类型 | 方向 | 说明 |
| --------------- | ---------------------------------- | ---- | -------------------------------------------------------- |
| `y_hand_m2_cmd` | `devices_pkg/msg/YHandMsg` | 订阅 | 电机指令，`motors[28]`，使用 `pos/vel/tor/kp/kd` |
| `y_hand_m2_data` | `devices_pkg/msg/YHandMsg` | 发布 | 电机反馈，`motors[28]`，使用 `pos/vel/tor/temp/error` |
| `pretightenforce` | `devices_pkg/msg/YHandMsg` | 订阅 | 预紧命令，所有电机会以纯电流环模式运行，手动调整Y_Hand_M2至初始化位置时按 Esc 会将电机当前位置设置为0点并存入flash，注意需要重新给Y_Hand_M2上电 |

同一 `XHandMsg` 类型复用于指令与反馈两个方向，字段含义随方向不同。

<br>

### 3.1 YHandMsg / Motor.msg

`YHandMsg.msg` 为 `devices_pkg/Motor[28] motors`；`types/Motor.msg` 字段：

| 字段      | 类型       | 指令侧                                       | 反馈侧              |
| --------- | ---------- | -------------------------------------------- | ------------------- |
| `pos`   | float32    | 期望位置，归一化 [0,1]（SDK 端超限自动截断） | 当前位置            |
| `vel`   | float32    | 期望速度                                     | 当前速度            |
| `tor`   | float32    | 前馈力矩                                     | 实际力矩            |
| `kp`    | float32    | 位置增益（示例值 500）                       | -                   |
| `kd`    | float32    | 速度增益（示例值 5）                         | -                   |
| `temp`  | float32[2] | -                                            | 电机温度            |
| `error` | uint16     | -                                            | 0=正常，非零=故障码 |

SDK 下发为 MIT-PD 控制，常见用法：纯位置控制设 `tor=0, vel=0` 及 `pos/kp/kd`；纯力矩控制设 `kp=0, kd=0` 及 `tor`。

### 3.2 pretightenforce
预紧命令。Y_Hand_M2 为腱绳驱动，下电时电机并未锁死，可能因为外力导致Y_Hand位置发生变化。故设置预紧命令来
拉紧腱绳并恢复至初始位置。
<br>
预紧开始执行后，所有电机均以纯电流环模式运行，此时每台电机最大扭矩固定，可手动将Y_Hand调整到需要的初始位置，
然后按Esc键，程序会自动将当前电机位置设置为零点，并存入flash。
>注意，设置零点后需要给Y_Hand重新上电。
<br>
零点设置后，如果Y_Hand下电手指状态发生变化，再次上电执行foc动作时会自动恢复零位。
<br>
具体操作详见 C++ SDK 相关 readme 文件: 
<br>

[y_hand_m2_c++_sdk_readme.md](../../sdk/src/Project/Y_Hand_M2/out/readme.md)

### 3.3 消息字段与 C++ 变量对照

| msg 字段 | 指令侧 | 反馈侧 |
| ------------------------- | ----------------------- | -------------------------- |
| `motors[i].pos/vel/tor` | `Send_Datas[i].P/V/F` | `FB_Datas[i].P/V/F` |
| `motors[i].kp/kd` | `Send_Datas[i].KP/KD` | - |
| `motors[i].temp/error` | - | `FB_Datas[i].temp/error` |




