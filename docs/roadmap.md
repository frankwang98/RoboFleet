# RoboFleet 维护范围

目标：轻量级机器人连接、监控与任务/指令下发，不绑定 ROS2Drive。

| 范围 | 最低验收 |
| --- | --- |
| 连接 | 多机器人 ID 隔离、心跳、离线与重连 |
| 状态 | 位姿、速度、运行状态、当前故障；过期数据标记未知 |
| 地图 | 展示地图、车辆及路线；明确坐标系，不编辑地图 |
| 任务 | FollowRoute 下发、取消、执行反馈及最终结果 |
| 指令 | 暂停、恢复及 ACK；软件急停仅为请求，不替代硬件安全系统 |

## 协议

沿用 [v2](protocol-v2.md) MQTT JSON envelope 和 `robot_contracts/`，不创建第二套协议。最小接入使用 heartbeat、telemetry（位姿/速度）、runtime_status、mission_command、mission_feedback、mission_result、commands、command_ack；fault 与 trajectory 按展示需求使用。其余已有类型保留兼容，不作为新增接入的必选项。任务与指令必须关联 ID，处理重复、超时及断线，不将发送成功当作执行成功。控制消息不得 retained；重连不自动重放过期任务。协议变更须同步代码、文档与契约测试。

## 维护策略

复用现有 FastAPI、MQTT、静态 Web 和本地部署。保留已有适配器，后续联调按需进行。暂不开发自动调度、交通管制、地图编辑、路径规划、仿真、Redis/Kubernetes 扩容、账号或报表。不直接暴露无鉴权控制接口到公网。

## 验证

以现有契约测试、后端测试和模拟机器人任务闭环为基础；真实机器人/ROS2 联调不视为已完成，需单独验证。
