The risk of ADS could be due to 4 main triggering events including: 

1. reasonably foreseeable failures (system malfunction);
2. in the presence of functional insufficiency; 
3. reasonably foreseeable misuse; 
4. abuse (malicious attack). 

This analysis is trying to analyze the system collision avoidance capability under the nominal conditions which risks are due to the functional insufficiency and misuse (SOTIF 21448, 2022). 

By reviewing the best practice (e.g., Waymo safety readiness paper), STPA (System-Theoretic Process Analysis) is an important method to conduct safety analysis for the complex systems like the ADS system. Hence, STPA is adopted in the analysis in the above process. The following figure illustrates the STPA steps to the SOTIF processes. 
# STPA Step 1: Define the purpose of analysis
The first step is to define the purpose of analysis, which includes defining the system, the losses, and corresponding system hazards. Overall system and ODD description
Define Losses
From the safety perspectives, the losses are collisions considering the severity potentials and collision types. The severity is categorized into minor and major severe collisions based on the PMAIS3+ values. As illustrated in Figure 1: the collision types are categorized as: 

**Table 1. Loss categories**
Loss category | Collision type | Description
-- | -- | --
L1 | V2P | ADV collide with pedestrian
L2 | V2B | ADV collide with bicyclist
L3 | V2M | ADV collide with motorcyclist
L4 | V2T | ADV collide with Tricyclist
L5 | SV | ADV road departure/rollover/collide with stationary objects (e.g., parked vehicle)
L6 | V2V_RearEnd | Vehicle to Vehicle collision: Rear End
L7 | V2V_SideSwipeSameDirection | Vehicle to Vehicle collision: Same Direction Sideswipe when vehicles are in the same traffic way
L8 | V2V_SideSwipeOppoDirection | Vehicle to Vehicle collision: Opposite Direction Sideswipe when vehicle are in the same traffic way
L9 | V2V_HeadOn | Vehicle to Vehicle collision: Opposite Direction Head On when vehicle are in the same traffic way
L10 | V2V_TurnAcrossPath | Vehicle to Vehicle collision: Turn Across Path when a vehicle is turning to change the trafficway across another vehicle’s path
L11 | V2V_TurnIntoPath | Vehicle to Vehicle collision: Turn Into Path when a vehicle is turning to change the trafficway into another vehicle’s path
L12 | V2V_IntersectionCrossingPath | Vehicle to Vehicle Collision: Intersection Crossing Path
L13 | Backing | Collision when ADC is backing
L14 | Other | Collision types do not fit the above types

![Figure 1. Illustration of collision types](https://github.com/wy0306/Repository_Jason/blob/main/Collision%20type%20illustration.png?raw=true)
                                         Figure 1. Illustration of collision types
Table 2. Identified Hazards
Hazard ID | Link to the Losses | Vehicle-level hazards
-- | -- | --
H1 | L1-L4, L6-L13 | ADC could not maintain a safe buffer from nearby objects
H2 | L1-L4, L6-L12 | ADC could not maintain a safe relative velocity with other objects (e.g., PET, TTC)
H3 | L1-L13 | ADC exceeds safety motion control for environment (e.g., operating speed, lateral/longitudinal acceleration, jerk)
H4 | L1-L14 | ADC enters into a dangerous area or region (e.g., work zone, undetected objects, icy roads, slope)
H5 | L1-L13 | ADC enters into an adverse environment (e.g., adverse weather, loss communication signal)

# STPA Step 2: ADS control structure
This analysis focuses on the system safety of the software system. As shown in Figure 2, the control structure of the Xurban software system is compromised of 10 different major components and 2 hardware components interacted with the software system. Then, we can get 12 controller/controlled process in the control structure.

**Table 3. Controller /controlled process**
Controller/controlled process | ITEM | Type
-- | -- | --
C-1 | Localization | software
C-2 | HD map | software
C-3 | Perception | software
C-4 | Prediction | software
C-5 | Interactive prediction | software
C-6 | Routing | software
C-7 | Planning | software
C-8 | Control | software
C-9 | Guradian | software
C-10 | Canbus | software
C-11 | Sensor | hardware
C-12 | Base vehicle | hardware

In the figure, blue arrows indicate control actions and green arrows indicate feedbacks. As summarized in the following 2 tables, we can identify 6 control actions and 28 feedback processes.

**Table 4. Control actions**
Control Actions | source | target | Description
-- | -- | -- | --
CA-1 | C-6 | C-7 | Routing向planning发送road level的Waypoint 命令
CA-2 | C-7 | C-8 | Planning向control发送具体的lane level的车辆轨迹，还有gear, vehicle signal 等车身信号
CA-3 | C-7 | C-10 | Planning 向 Canbus 发送 Collision mitigation brake 命令
CA-4 | C-8 | C-9 | Control向Guardian发送 brake percentage(-100,0) , throttle percentage (0,100), steering percentage (-100,100) 运动命令，还有gear (P/R/N/D), vehicle signal 等车身信号
CA-5 | C-8 | C-10 | Control向Canbus发送brake percentage(-100,0) , throttle percentage (0,100), steering percentage (-100,100) 运动命令，还有gear, vehicle signal 等车身信号
CA-6 | C-9 | C-10 | Guardian 向Canbus 发送过滤后的control命令（基本复制）， E-stop, BCM等命令
CA-7 | C-10 | C-12 | Canbus 向底盘chassis发送具体的TX控制命令: steering angle target/steering torque, brake torque(Pacifica)/deceleration(Hiphix), remapped throttle percentage(Pacifica)/acceleration (Hiphix), gear, body control (e.g., door, turning light )

Table 5. Feedbacks
Feedbacks | source | target | Description
-- | -- | -- | --
FB-1 | C-1 | C-2 | Localization 反馈给HD ADC 的 UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-2 | C-1 | C-3 | Localization 反馈给Perception ADC的UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-3 | C-1 | C-4 | Localization 反馈给Prediction ADC的UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-4 | C-1 | C-6 | Localization 反馈给Routing ADC的UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-5 | C-1 | C-7 | Localization 反馈给Planning ADC的UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-6 | C-1 | C-8 | Localization 反馈给Control ADC的UTM 坐标，orientation，euler angle, linear velocity, linear acceleration and angular velocity
FB-7 | C-2 | C-1 | HD map 反馈给 Localization ADC所在的UTM zone
FB-8 | C-3 | C-1 | Perception 反馈给 Localization ADC 周围moving object信息，定位用来去掉当前点云中动态物体的点
FB-9 | C-2 | C-3 | HD map 反馈给 Perception ADC 周围的Semantic map
FB-10 | C-2 | C-4 | HD map 反馈给 Prediction ADC 周围的Semantic map
FB-11 | C-2 | C-6 | HD map 反馈给 Routing ADC 周围的Semantic map
FB-12 | C-2 | C-7 | HD map 反馈给 Planning ADC 周围的Semantic map
FB-13 | C-3 | C-4 | Perception 反馈给 Planning ADC 周围的objects和Scenary，包括对应的category, velocity_heading and its stddev, speed and its stddev, forward acceleration and its stddev, Vec3Proto acceleration (物体在世家坐标系中3个方向的加速度), curvature and its stddev (heading rate 的导数，stddev通过Kalman filter计算得出，可能的错误大小相关), heading rate and its stddev, reversing, box confidence, box dimension (length, width, height), Vec3dProto locaition (a tracking reference point, 物体旋转中心), Vec2dProto contour, human_understanding, vehicle_understanding, stuff pillar segments (OCC：大范围的静态物体), min_z, max_z, distance_to_ground, traffic signal status (per planning request the target traffic signal)
FB-14 | C-3 | C-7 | Perception 反馈给 Planning ADC 周围的objects和Scenary，包括对应的category, velocity_heading and its stddev, speed and its stddev, forward acceleration and its stddev, Vec3Proto acceleration (?), curvature and its stddev (?), heading rate and its stddev, reversing, box confidence, box dimension (length, width, height), Vec3dProto locaition (a tracking reference point, 物体坐标位置？), Vec2dProto contour, human_understanding, vehicle_understanding, stuff pillar segments (?), min_z, max_z, distance_to_ground, traffic signal status (per planning request the target traffic signal)
FB-15 | C-4 | C-5 | Prediction 反馈给 Interactive prediction ADC 周围的objects 对应的轨迹信息
FB-16 | C-4 | C-7 | Prediction 反馈给 Planning ADC 周围的objects 对应的轨迹信息
FB-17 | C-5 | C-7 | Interactive prediction 给 Planning 反馈周边object 和ADC的轨迹
FB-18 | C-7 | C-4 | Planning 给 Prediction 反馈 ADC desired trajectory
FB-19 | C-7 | C-5 | Planning 给 Interactive Prediction 反馈 ADC desired trajectory
FB-20 | C-7 | C-6 | Planning 给 Routing 反馈 需要新的 routing
FB-21 | C-7 | C-8 | Planning 给 Perception 反馈需要对应某个intersection/roundabout/tidal-lane signal 信息
FB-22 | C-7 | C-9 | Planning 给 Control 反馈 PnC 状态 （e.g., drive, stop, reverse 等）
FB-23 | C-10 | C-1 | Canbus 给 Localization 反馈 chassis 信息 （车轮速度）
FB-24 | C-10 | C-7 | Canbus 给 Planning 反馈 chassis 信息 （gear, door status, 和 engagement status信息）
FB-25 | C-10 | C-8 | Canbus 给 Control 反馈 chassis （gear，速度，加减速，转角（用于判断底盘是否有问题），转角速度，electronic parking brake状态）
FB-26 | C-10 | C-9 | Canbus 给 Guardian 反馈 chassis （gear，速度，加减速，转角（用于判断底盘是否有问题），转角速度，electronic parking brake状态）
FB-27 | C-11 | C-1 | Sensor 给 Localization 发送 GPS, IMU, 和 Lidar 数据
FB-28 | C-11 | C-3 | Sensor 给 Perception 发送 Lidar, Camera, Radar等数据
FB-29 | C-12 | C-11 | Base vehicle 给 Canbus 发送 车辆状态信息（RX）: gear，速度，加减速，转角（用于判断底盘是否有问题），转角速度，steering hand wheel torque，brake override flag，throttle override flag，electronic parking brake状态，底盘状态监控的指标（电量，热管理等）

Also, the process time between different components of the main ADS software system is display in Figure 3. The time between each input and output is the process time in the input component. In normal process, the total process time from perception →prediction→planning→interactive prediction→planning→control→canbus is t1+t2+t3+t4+t5+t6. It should be noted that the interactive process between interactive prediction and planning is estimated together, i.e., the latency of planning usually includes: t3+t4+t5. When the collision mitigation brake (CMB) is activated under the emergency condition, the process time from perception→planning→canbus is t1+t7. 

# STPA Step3: UCA

UCAs should specify the context in which the control action is unsafe. The context is critical. The context is critical. Suppose that the control issue a brake control command to ADC. It is impossible to assess if the control command is safe or not without considering the context.

Context can be referenced in a UCA, including: (1) ODD-Scenery; (2) ODD-Environment; (3) ODD-Dynamic elements; (4) Additional context. The first three contexts are related to the target ODD taxonomy. The last one is identified in step 3, like controlled process states, states of the controller, previous actions by the controller (e.g. repetitive actions), states of other controllers, previous actions by others, simultaneous or conflicting actions, parameters or properties of the control action (e.g. a particular braking rate being programmed), or any other relevant conditions. In Step 4, the additional text is further parameterized regarding: (a) why would UAC occur? (b) why would CA be improperly executed or not executed, leading to hazards?

ODD related context definition

The discussion about ODD definition could be found in the wiki: https://wiki.autox.clu/doc/odd-taxonomy-for-ads-wip-gDvpgvxVEL.

# STPA Step 4: Loss Scenarios

# STPA Extension: Test Scenarios
