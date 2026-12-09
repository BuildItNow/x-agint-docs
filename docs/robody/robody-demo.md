# ROBODY 演示：阳台 ⇄ 餐厅（去程与返程）

一台**真实机器人**，由 AI 智能体通过 robody MCP 工具驱动，画面实时录自主机屏幕。
每一次位姿变化都是机器人真实走过的轨迹。LEAP_ROS 底盘跑 `x-ros2` 这套栈
（ROS2 Humble + micro-ROS + Robody MCP + X-Agent + QWen 3.8 Flash），一次会话走完去程与返程。

---

## 去程：阳台 → 餐厅

![机器人从阳台走到餐厅：穿过家具、迂回试探、被宠物拦停、重新规划](../../assets/robody-demo/robody-move-out.gif)

上面这段是「**穿过过道，进入餐厅**」。完整录像（2 分 23 秒，1562x880，2 倍速）：
**[robody-move-out.mp4](../../assets/robody-demo/robody-move-out.mp4)**。页内播放见 **[演示网页](https://builditnow.github.io/x-agint-docs/demos/robody.html)**。

字幕依次是「从阳台出发」→「避开桌椅板凳，逐步脱困」→「迂回试探，寻找通道」→
「穿过过道，进入餐厅」→「餐厅遇到宠物停下」→「退让后重新规划路线」→「到达餐厅，停稳」。

---

## 返程：餐厅 → 阳台

![机器人从餐厅走回阳台，从家具堆里挤出来](../../assets/robody-demo/robody-back-home.gif)

上面这段是「**桌椅板凳脱困**」。完整录像（1 分 12 秒，1562x880，2 倍速）：
**[robody-back-home.mp4](../../assets/robody-demo/robody-back-home.mp4)**。

起点就是去程停下的那张餐桌边。

客厅那堆家具正是去程绕了半天的同一堆，所以返程是把紧凑机动倒过来看一遍：从餐桌区域挤出来、穿过过道、
然后一路开阔直插回阳台。字幕依次是「餐厅出发，返回阳台」→「桌椅板凳脱困」→「穿过过道」→「到达阳台，停稳」。

---

## 背后的五个控制台页面

五张截图全部打在**真实地图** `home_1f`（家-一楼，37 条部件）上，顺序与页顶导航一致。

### 首页 · `/`

一页看全局：左侧雷达极坐标与速度下发，中间实时地图，右侧地图状态与定位。雷达按 15° 一格铺开，
通过扇区形式，将周边的空间语义反馈给机器人。这张图上定位已经锁住：
`-3.51, -0.24 m @ -175.3°`，匹配成功、分数 2.45（7 根提线，其中 4 根配对分满 1.000）。

![/：首页，雷达扇区带语义标注（绿墙 / 阳台 / 洗衣机 / 沙发 / 过道 / 茶几），中间是 home_1f 实时地图](../../assets/robody-demo/page-home.jpg)

### 地图 · `/map`

编辑这张地图：部件折线（灰）定几何，物件矩形（橙）定家具，空间框（蓝）定房间。它存的就是
`robody_map_objects` 回的内容：5 个空间、17 个物件，也是寻路时墙和家具的先验来源。

![/map：home_1f 俯视图，37 条部件、5 个空间框、17 个物件矩形](../../assets/robody-demo/page-map.jpg)

### 导航 · `/path`

按下发那一帧的雷达现建栅格、现寻路。起点取实测位姿 `-3.63,-0.15 @ -158.4°`，目标 `1.92,0.70`
落在餐厅，回 **27 环节 · 6.64 米 · 13 段直行 · 14 次原地转 · 0.04 秒**，终点残差 0.05 米；
这串环节就是 `move_paths` 的入参本体，页上「执行路径」原样下发。

![/path：home_1f 上用实时雷达帧做栅格寻路，27 个环节、6.64 米路径画回地图](../../assets/robody-demo/page-path.jpg)

### 碰撞 · `/collision`

看拦停判据长什么样：把车身盒和反应走廊画在车体系雷达上，判定本身跑在 service 里、用真下发时
同一批函数，本页只画不算（也不发 `/cmd_vel`，可以随便改速度反复试）。`move` 0.25 米每秒对 309 个
实时点回**放行**：拦停盒半边长 0.200 / 0.150 米，走廊 0.375 × 0.150 米。

![/collision：判定「放行」，车身盒 0.20x0.10 米，反应走廊长 0.375 米，覆盖 309 个实时雷达点](../../assets/robody-demo/page-collision.jpg)

### 位姿 · `/match`

把一帧雷达贴回地图部件上，解出车在地图里的位姿——五页里唯一把匹配过程整个摊开的页面，分三步跑完：
提特征、候选投票、打分。样本 `keting_k2` 第 4 帧（4 条部件）贴 `home_1f`（37 条）：**156 毫秒**，
置信 3.973、4 对全部成立、角度 −1.8°、平移 2.725 米，次高候选为空（解唯一）。

![/match：样本 keting_k2 第 4 帧贴到 home_1f，156 毫秒解出，置信 3.973，4 对全部成立](../../assets/robody-demo/page-match.jpg)

---

## 架构

<img src="../../assets/robody-demo/03-out-architecture.jpg" alt="x-ros2 的六层系统架构图，灰阶，顶部有 Turborepo / Node.js / TypeScript / ROS2 Humble 标签"/>

| 层 | 模块 | 技术栈 |
|---|---|---|
| 应用层 | `X-Agent 智能体`（走 MCP 驱动机器人）· `x-ros2-web` 控制台 | TypeScript · React, Vite, Canvas 2D |
| 上位机服务层 | `x-ros2-mcp` 感知与运动 · `x-ros2-map` 定位建图 · `x-ros2-vis` 视觉 | Node.js · TS（vis 是 Python） |
| ROS2 服务层 | `x-ros2-service` — 唯一对接 ROS2 节点的一层 | Node.js 20 · rclnodejs |
| ROS2 节点层 | `core` 底盘 / 里程计 · `camera` · `lidar` `/scan` | C++ · colcon |
| 通信层 | `micro_ros_agent` — UDP 上的 micro-ROS | XRCE-DDS |
| 硬件层 | ESP32S3 · TT 减速电机 · Camsense 雷达 · 8.4V 锂电 | |

`rclnodejs` 是唯一往 ROS2 里绑的那一环，所以 ROS2 服务层卡在上位机服务与节点中间。

---

## 设备

<img src="../../assets/robody-demo/05-out-hardware.jpg" alt="设备信息页：左边是机器人整机照片，右边是四组参数——驱动电机 / 激光雷达 / 控制板 / 电源与系统"/>

| 组 | 参数 |
|---|---|
| 驱动电机 | TT 直流编码减速电机 · 9V DC · 150 RPM · 减速比 1:90 行星齿轮 |
| 激光雷达 | Camsense · 接口 MX1.25-4P · 波特率 115200 |
| 控制板 | ESP32S3 双核 micro-ROS · 板载电机驱动 / 超声波 / 舵机接口 · Wi-Fi · 蓝牙 · 串口 |
| 电源与系统 | 8.4V 锂电 XH2.54 · ROS2 Humble · 话题 `/cmd_vel` `/odom` `/scan` |

没有 IMU：`robody_state` 只报四路 `camera · battery · odom · scan`。

---

## 素材

```
assets/robody-demo/
├── robody-move-out.mp4 / .gif     去程 142.97 s · GIF 取 66–84 s「穿过过道，进入餐厅」
├── robody-back-home.mp4 / .gif    返程 71.97 s · GIF 取 15–35 s「桌椅板凳脱困」
├── 03-out-architecture.jpg 架构图页 · 05-out-hardware.jpg 设备页
├── 01-out-corridor.jpg · 02-out-dining-pet.jpg · 04-home-start.jpg   途中帧，未内嵌
├── page-home.jpg / page-map.jpg / page-path.jpg / page-collision.jpg / page-match.jpg   五个页面
└── steps.json               两条视频的字幕分段计时
```

两条视频都是 1562x880 @ 30 fps、2 倍速播放；一次 `ffmpeg` `concat=n=5` 合成：片头卡 → 带字幕正文 →
架构图页 → 设备页 → 尾页。
