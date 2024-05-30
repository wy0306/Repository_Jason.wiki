This page provide a brief review of typical requirements to establish a working process from STPA (System Theoretic Process Analysis) of HARA (Hazard Analysis and Risk Assessment) activity into software architecture, development, validation testing, management and personnel training requirements.

The below requirements are derived from Unsafe Control Action list UCA-79 and related Loss Scenario 1-9. 

Acceptance Criterion, Degrade and MRM requirements cover UCA-79 to UCA-87.

🔢 SysEng Acceptance Criterion

[UCA-79 Scenario 2] 设置Routing FATAL频率可接受条件

[UCA-79 Scenario 31] 增加对高精地图鲜度的要求

[UCA-79 Scenario 42] 设计车辆定位丢失的的可接受条件；

[UCA-79 Scenario 42] 确保车辆定位不存在规范定义不足(Insufficiency of specification)；

[UCA-79 Scenario 42] 确保定位性能不足(Insufficiency of performance)区域已排除在ODD之外；

[UCA-82 Scenario 14] 设计对感知模块检测施工元素、聚类施工区范围能力的可接受条件（Acceptance Criteria）；

[UCA-82 Scenario 14] 确保施工区感知能力不存在规范定义不足(Insufficiency of specification)；

[UCA-82 Scenario 14] 确保施工区感知能力性能不足(Insufficiency of performance)区域已排除在ODD之外； 

🏛️ Architecture recommendation

Semantic Infra (xMap, PCV)

[UCA-79 Scenario 29] HDMap从后台的导出时应具有格式校验环节

[UCA-79 Scenario 30] HDMap从后台的导出时应具有数据完整性检查环节

[UCA-79 Scenario 31] 增加具有检查地图信息鲜度的工具

SMP

[UCA-79 Scenario 29] SMP服务端向SMP硬盘烧写语义地图、导入车端时应均具有格式校验环节

[UCA-79 Scenario 30] SMP服务端向SMP硬盘烧写语义地图、导入车端时应均具有数据完整性检查环节

[UCA-79 Scenario 29] SMP车端导入来自SMP硬盘的语义地图时应具有格式校验环节

[UCA-79 Scenario 30] SMP车端导入来自SMP硬盘的语义地图时应具有数据完整性检查环节

[UCA-79 Scenario 29] Load_map.sh加载语义地图时应具有格式校验环节；同步各个CPU上的地图时应具有格式校验环节

[UCA-79 Scenario 30] Load_map.sh加载语义地图时应具有数据完整性检查环节；同步各个CPU上的地图时具有数据完整性检查环节

Routing

[UCA-79 Scenario 3] Routing模块应检查禁止自行生成新路线的原因，防止逻辑错误锁止新路线生成

[UCA-79 Scenario 5] 通过对算法能力的理论分析，确认支持途径点的数量

[UCA-79 Scenario 6] 通过对算法能力的理论分析，确认支持的最大路线长度

[UCA-79 Scenario 7] 通过对算法能力的理论分析，确认不能支持的道路结构

[UCA-79 Scenario 29] Routing模块启动、加载语义地图时，应有格式校验环节，失败时发出ERR故障信息

[UCA-79 Scenario 30] Routing模块启动、加载语义地图时，应具有数据完整性检查环节，失败时发出ERR故障信息

 [UCA-79 Scenario 48] 设计选择：Routing模块、Planning模块在架构设计时，需要共同考虑当前车道处于限行车道+限行时间，且相邻车道可到达、可行驶的场景，是否应生成路线并立即变道后继续行程。——根据设计选择重新考虑UCA-79 Scenario 48的各项环节措施。

 [UCA-79 Scenario 49] 设计选择：Routing模块在架构设计时，需要考虑途径点、终点车道当前/未来处于限行车道+限行时间时，是否能按照预设时间完成路线的场景。——根据设计选择重新考虑UCA-79 Scenario 49-51的处理方法。

 [UCA-79 Scenario 52] 设计选择：Routing模块、Planning模块在架构设计时，需要共同考虑当前车道处于PCV Blacklist，且相邻车道可到达、可行驶的场景，是否应生成路线并立即变道后继续行程。——根据设计选择重新考虑本行UCA-79 Scenario 52的处理方法。

📐 Feature requirement

Engaging conditions

[UCA-79 Scenario 1] 进入自动驾驶的条件应当包括Routing模块工作正常；

Routing

[UCA-79 Scenario 3] Routing模块的自检覆盖应足够充分，防止Routing模块启动、处于OK状态，但内部存在未自我诊断的故障，不能生成任何新路线。

[UCA-79 Scenario 5] 当Routing收到的路线途径点数量超过算法阈值时，发出ERR提示

[UCA-79 Scenario 6] 当Routing收到的路线总长度超过算法阈值时，发出ERR提示

[UCA-79 Scenario 7] 当Routing需要使用的道路结构包含不支持的特定结构时，发出ERR提示

[UCA-79 Scenario 10] 如果Degreaded Operation有禁止Routing生成新路线的功能，Routing应能产生相应ERR故障代码，通知xView、xApp、TRGS；

[UCA-79 Scenario 11] 如果MRM有禁止Routing生成新路线的功能，Routing应能产生相应ERR故障代码，通知xView、xApp、TRGS；

[UCA-79 Scenario 13] 当Routing收到的路线途径点、终点数据格式不正常，而无法生成路线时，发出针对性的ERR提示

[UCA-79 Scenario 16] 当Routing计算得到的路线不连通时，发出ERR错误提示

[UCA-79 Scenario 17] 当Routing收到的途径点、终点超过HDMap已有范围时，发出ERR错误提示

[UCA-79 Scenario 18] 当Routing收到的途径点、终点超过未在已设置的图层支持范围时，发出ERR错误提示

[UCA-79 Scenario 32] 当Routing收到的起点超过HDMap已有范围时，发出ERR错误提示

[UCA-79 Scenario 34] 当Routing收到的起点未在已设置的图层支持范围时，发出ERR错误提示

[UCA-79 Scenario 34] 若高速公路的应急车道图层设置为Initial，Routing应增加ERR提示+处理应急停车区域的起步场景

[UCA-79 Scenario 48] 当Routing收到的起点处于HDMap提供/实时感知的限行车道+限行时间(含潮汐车道、可变车道、公交车道、高架等），发出ERR错误提示

[UCA-79 Scenario 49] 当Routing收到的途径点、终点处于HDMap提供/实时感知的限行车道+限行时间(含潮汐车道、可变车道、公交车道、高架等），且不可避开时，发出ERR错误提示

[UCA-79 Scenario 52] 当Routing收到的起点处于处于PCV Dynamic Map Blacklist区域，发出ERR错误提示

[UCA-79 Scenario 53] 当Routing收到的途径点、终点处于PCV Dynamic Map Blacklist区域，发出ERR错误提示

Planning

[UCA-79 Scenario 48] Planning中应增加车辆当前违规驶入限行车道的预防和处理措施，例如立即变道进入不限行的相邻车道，或请求Reroute，请求Teleguidance等。

xView

[UCA-79 Scenario 1] xView 应能收到Routing ERR故障代码，给出准确提示信息，不应产生连带故障

[UCA-79 Scenario 2] xView 应能收到Routing FATAL状态，给出正确报错信息，不应产生连带故障

[UCA-79 Scenario 5] xView 生成道路的途径点数量应小于Routing算法支持的最大数量-缓冲数量（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 6] xView 生成道路的总长度应小于Routing算法支持的最大长度-缓冲长度（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 7] xView 应支持Routing模块因道路结构不支持而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 12] xView图层设置可选项，应与Routing保持一致；

[UCA-79 Scenario 13] xView图层设置可选的第三方地图选项，应与Routing保持一致;

[UCA-79 Scenario 16] xView应支持Routing模块因计算路线不连通而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 17] xView应支持Routing模块因途径点、终点超过HDMap已有范围而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 17] xView应有防止用户输入的途径点、终点超过HDMap已有范围的功能。

[UCA-79 Scenario 18] xView应支持Routing模块因途径点、终点超过已设置的图层而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 48] xView应支持Routing模块因起点被限行而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 49] xView应支持Routing模块因途径点、终点被限行，且不可避开时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 53] xView应支持Routing模块因途径点、终点处于PCV Blacklist时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

xApp/xTaxi

[UCA-79 Scenario 1] xApp/xTaxi 应收到Routing ERR故障代码，给出准确提示信息，不应产生连带故障

[UCA-79 Scenario 2] xApp/xTaxi 应收到Routing FATAL状态，给出正确报错信息，不应产生连带故障

[UCA-79 Scenario 5] xApp生成道路的途径点数量应小于Routing算法支持的最大数量-缓冲数量（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 6] xApp生成道路的总长度应小于Routing算法支持的最大长度-缓冲长度（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 7] xApp应支持Routing模块因道路结构不支持而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 21] xTaxi应支持Routing模块因计算路线不连通而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 22] xTaxi应有防止用户输入的途径点、终点超过HDMap已有范围的功能

[UCA-79 Scenario 22] xTaxi应支持Routing模块因途径点、终点超过HDMap已有范围而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 23] xTaxi应有防止用户输入的途径点、终点超过HDMap已有范围的功能

[UCA-79 Scenario 23] xTaxi应支持Routing模块因途径点、终点超过已设置的图层而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 48] xTaxi应支持Routing模块因起点被限行而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 50] xTaxi应支持Routing模块因途径点、终点被限行，且不可避开时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 52] xTaxi应支持Routing模块因起点处于PCV Blacklist而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 53] xTaxi应支持Routing模块因途径点、终点处于PCV Blacklist时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

TRGS

[UCA-79 Scenario 1] TRGS 应收到Routing ERR故障代码，给出准确提示信息，不应产生连带故障

[UCA-79 Scenario 2] TRGS 应收到Routing FATAL状态，给出正确报错信息，不应产生连带故障

[UCA-79 Scenario 5] TRGS生成道路的途径点数量应小于Routing算法支持的最大数量-缓冲数量（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 6] TRGS生成道路的总长度应小于Routing算法支持的最大长度-缓冲长度（用于Reroute）；当用户输入不合法时，给出准确提示信息，不应产生连带故障。

[UCA-79 Scenario 7] TRGS应支持Routing模块因道路结构不支持而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 26] TRGS应支持Routing模块因计算路线不连通而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 27] TRGS应有防止根据用户需求生成的途径点、终点超过HDMap已有范围的功能

[UCA-79 Scenario 27] TRGS应支持Routing模块因途径点、终点超过HDMap已有范围而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 28] TRGS应有防止根据用户需求生成的途径点、终点超过HDMap图层设置范围的功能。

[UCA-79 Scenario 28] TRGS应支持Routing模块因途径点、终点超过已设置的图层而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 48] TRGS应支持Routing模块因起点被限行而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 51] TRGS应支持Routing模块因途径点、终点被限行，且不可避开时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 52] TRGS应支持Routing模块因起点处于PCV Blacklist而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 53] TRGS应支持Routing模块因途径点、终点处于PCV Blacklist时发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

xTeleguidance

[UCA-79 Scenario 1] Teleguidance通知条件中，应包含Routing模块ERR状态、原因

[UCA-79 Scenario 2] Teleguidance通知条件中，应包含Routing模块FATAL状态、原因

[UCA-79 Scenario 9] Teleguidance Forbidden Reroute应只限制Reroute重规划功能、不应限制接收新路线。

[UCA-79 Scenario 9] xTeleguidance需带有Forbidden Reroute功能的限时提醒、超时强提醒

[UCA-79 Scenario 48] Teleguidance通知中应增加车辆当前违规驶入限行车道+限行时段的紧急通知

Degrade

触发策略

[UCA-79 Scenario 1] Degrade降级运行的条件中，应包含Routing模块ERR状态、收到新途径点/终点的相应策略。

[UCA-81 Scenario 1] Degrade降级/MRM运行的条件中，应包含自车变道失败、停靠失败需绕路，且Routing模块ERR状态+无法生成新路线的相应策略

[UCA-82 Scenario 12] Planning发现前方施工区域占据原路线、需要绕路时，需发送新起点及必要的新途径点，向Routing发送的新起点、新途径点应处于HDMap范围内。若无法避开，呼叫Teleguidance并尽快沿原路停车，必要时触发Degrade/MRM。

[UCA-82 Scenario 13] Planning发现前方施工区域占据原路线、需要绕路时，需发送新起点及必要的新途径点，向Routing发送的新起点、新途径点应处于图层设置的范围内。若无法避开，呼叫Teleguidance并尽快沿原路停车，必要时触发Degrade/MRM。

[UCA-82 Scenario 14] Planning发现前方施工区域占据原路线、需要绕路时，需发送新起点及必要的新途径点，向Routing发送的新起点、新途径点应处于不限行时段。若无法避开，呼叫Teleguidance并尽快沿原路停车，必要时触发Degrade/MRM。

[UCA-82 Scenario 15] Planning发现前方施工区域占据原路线、需要绕路时，需发送新起点及必要的新途径点，向Routing发送的新起点、新途径点应处于PCV Blacklist范围外。若无法避开，呼叫Teleguidance并尽快沿原路停车，必要时触发Degrade/MRM。

[UCA-83 Scenario 1] Degrade触发条件中，应包含HDMap热加载触发，且Routing模块ERR状态+无法生成新路线的相应策略

[UCA-83 Scenario 25] Degrade触发条件中，应包含5G信号不好、云端地图服务器挂掉等HDMap热加载无法触发的相应策略

[UCA-85 Scenario 1] Degrade降级的条件中，应包含云端限行时间段变更+需重新规划路线，且Routing模块ERR状态+无法生成新路线的相应策略。（先沿旧路线行驶）

[UCA-85 Scenario 18] 当Routing模块发现自己因云端限行时段改变而无法生成新路线时，应计算原路线上的剩余可行驶距离、预计可行驶时间，并触发Degrade/MRM；Degrade/MRM运行的条件中，应包含云端限行时段占据原有路线剩余途径点/终点时，根据剩余可行驶距离/时间选择降级策略的功能。

[UCA-86 Scenario 1] Degrade降级的条件中，应包含本地限行时间段变更+需重新规划路线，且Routing模块ERR状态+无法生成新路线的相应策略。（先沿旧路线行驶）

[UCA-86 Scenario 18] 当Routing模块发现自己因本地限行时段改变而无法生成新路线时，应计算原路线上的剩余可行驶距离、预计可行驶时间，并触发Degrade/MRM；Degrade/MRM运行的条件中，应包含本地限行时段占据原有路线剩余途径点/终点时，根据剩余可行驶距离/时间选择降级策略的功能。

兼容性

[UCA-79 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与Routing新路线功能的兼容性。防止获得新终点时无法生成路线。

[UCA-80 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与Planning发现自车偏离原有路线时，Routing重新生成路线功能的兼容性。

[UCA-81 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与Planning发现自车变道失败、停靠失败需绕路时，Routing重新生成路线功能的兼容性。

[UCA-82 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与Planning发现前方施工区域占据原路线、需要绕路时时，Routing重新生成路线功能的兼容性。

[UCA-83 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与HDMap Hot Reload功能的兼容性。

[UCA-84 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与PCV Dynamic Map新增Blacklist Zone时，Routing重新生成路线功能的兼容性。

[UCA-85 Scenario 11] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与云端限行时间段变化、需绕路时，Routing重新生成路线功能的兼容性。

[UCA-86 Scenario 12] Degrade operation架构设计完成后，再对策略进行STPA分析，检查与本地标注的限行时间段变化、需绕路时，Routing重新生成路线功能的兼容性。

[UCA-87 Scenario 12] Degrade operation架构设计完成后，再对策略进行STPA分析，建议是触发Degrade之后不再请求第三方地图。

[UCA-88 Scenario 10] Degrade operation架构设计完成后，再对策略进行STPA分析。Teleguidance的控制能力应高于Degrade中的设置，防止当Teleguidance请求重新规划路由路径时，Routing未发送新的Road Level Waypoint。					

MRM

触发策略

[UCA-79 Scenario 2] MRM的触发条件应包含Routing模块FATAL，并设计相应策略处理收到的新途径点/终点的处理策略。

[UCA-79 Scenario 34] MRM(PullOver)+Routing+Planning+Teleguidance应针对高速公路停入应急车道、从应急车道恢复自动驾驶进行专门的设计和调试

[UCA-80 Scenario 1] MRM运行的条件中，应包含自车偏离原路径，且Routing模块ERR状态+无法生成新路线的相应策略

[UCA-80 Scenario 2] MRM运行的条件中，应包含自车偏离原路径，且Routing模块FATAL状态及相应策略

[UCA-81 Scenario 2] MRM运行的条件中，应包含自车变道失败、停靠失败需绕路，且Routing模块FATAL状态及相应策略

[UCA-81 Scenario 19] 当Planning发现自车变道失败、停靠失败时，向Routing发送的新起点、新途径点应处于当前不限行的范围内。若无法避开限行，应进入MRM、呼叫Teleguidance。

[UCA-81 Scenario 20] 当Planning发现自车变道失败、停靠失败时，向Routing发送的新起点、新途径点应处于PCV Blacklist的范围外。若无法避开Blacklist，应进入MRM、呼叫Teleguidance。

[UCA-82 Scenario 1] MRM触发条件中，应包含施工区占据原有路线，且Routing模块ERR状态+无法生成新路线的相应策略

[UCA-82 Scenario 2] MRM运行的条件中，应包含施工区占据原有路线，且Routing模块FATAL状态及相应策略

[UCA-84 Scenario 2] MRM运行的条件中，应包含PCV dynamic map新增Blacklist Zone占据原有路线，且Routing模块FATAL状态及相应策略（Park ASAP？)

[UCA-84 Scenario 7] 当Routing模块发现自己因Blacklist Zone无法生成新路线时，应计算原路线上的剩余可行驶距离、预计可行驶时间，并触发MRM（Park Prefered）；MRM运行的条件中，应包含PCV dynamic map新增Blacklist Zone占据原有路线，且Routing模块无法生成新路线时，根据剩余可行驶距离/时间选择降级策略的功能。

[UCA-85 Scenario 2] MRM的条件中，应包含云端限行时间段变更+需重新规划路线，且Routing模块FATAL状态+无法生成新路线的相应策略。（Park Prefered？ Park ASAP？）

[UCA-86 Scenario 2] MRM的条件中，应包含本地标注的限行时间段变更+需重新规划路线，且Routing模块FATAL状态+无法生成新路线的相应策略。（Park Prefered？Park ASAP？）

兼容性

[UCA-79 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析，检查与Routing新路线功能的兼容性。

[UCA-80 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析，检查与Planning发现自车偏离原有路线时，Routing重新生成路线功能的兼容性。

[UCA-81 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析，检查与Planning发现自车变道失败、停靠失败需绕路时，Routing重新生成路线功能的兼容性。

[UCA-82 Scenario 12] MRM架构设计完成后，再对策略进行STPA分析，检查与Planning发现前方施工区域占据原路线、需要绕路时，Routing重新生成路线功能的兼容性。

[UCA-83 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析，检查与HDMap Hot Reload功能的兼容性。

[UCA-84 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析，检查与PCV Dynamic Map新增Blacklist Zone时，Routing重新生成路线功能的兼容性。

[UCA-85 Scenario 12] MRM架构设计完成后，再对策略进行STPA分析，检查与云端限行时间段变化、需绕路时，Routing重新生成路线功能的兼容性。

[UCA-86 Scenario 13] MRM架构设计完成后，再对策略进行STPA分析，检查与本地标注的限行时间段变化、需绕路时，Routing重新生成路线功能的兼容性。

[UCA-87 Scenario 13] MRM架构设计完成后，再对策略进行STPA分析，建议是触发MRM之后不再请求第三方地图。

[UCA-88 Scenario 11] MRM架构设计完成后，再对策略进行STPA分析。Teleguidance的控制能力应高于MRM中的设置，防止当Teleguidance请求重新规划路由路径时，Routing未发送新的Road Level Waypoint。	

👁️‍🗨️ Performance monitor requirement

Performance Monitoring

[UCA-79 Scenario 1] 应监测路测中Routing ERR状态的频率和比例，QA推进修复相关问题

[UCA-79 Scenario 2] 监测路测中Routing FATAL状态的频率和比例，QA推进修复相关问题；设置Routing FATAL频率可接受标准

[UCA-79 Scenario 4] Planning性能监控面板中增加对Routing生成新路线失败的监测，定期查找路线生成失败原因

[UCA-79 Scenario 8] Planning性能监控面板中增加对Routing生成新路线耗时的监测，定期查找极端耗时，检查原因。

[UCA-79 Scenario 42] 对定位稳定性、定位误差、定位延迟在ODD范围内的分布进行监测

[UCA-79 Scenario 45] 需要监测xRT中间件性能，查找中间件性能超时原因

[UCA-79 Scenario 46] 需要增加对Planning丢失路线状态的监测，推动QA分类解决Routing正常生成了路线、发送到了xRT中间件，但Planning未获取到路线信息								的问题；

[UCA-79 Scenario 47] 对路测中的接管事件进行Triage：检查Routing正常生成了路线、发送到了xRT中间件，但Planning收到了错误的路线信息的问题。

Semantic Infra

[UCA-79 Scenario 7] 语义地图质检项中增加Routing无法支持的特定结构检测，减少Routing因不支持特定结构道路而无法生成路线的情况。

☑️ Validation requirement

CI Pipeline

[UCA-79 Scenario 3] 在代码合并时，或SIL阶段，增加对Routing自检场景的测试用例

SIL Replay Test

[UCA-79 Scenario 8] 在SIL/Road-test阶段增加测试用例，反复生成新路线若干次，检查路线生成耗时、路线生成成功率、模块内存占用，确认不存在随时间的劣化。

Fault Injection Test

[UCA-79 Scenario 2] 使用故障注入测试检查Routing FATAL后输入新途径点、终点时，MRM、Teleguidance通知的工作符合预期

[UCA-79 Scenario 15] Routing路测增加测试用例：使用故障注入使Routing发出途径点、终点数量超过Routing支持数量的ERR错误提示，检查xView的信息提示是否符合预期。

[UCA-79 Scenario 17] Routing路测增加测试用例：使用故障注入使Routing发出途径点、终点位置超过HDMap已有范围的ERR错误提示，检查xView的信息提示是否符合预期。

[UCA-79 Scenario 20] xTaxi测试增加测试用例：对于xTaxi发送的路线，使用故障注入使Routing发出途径点、终点数量超过Routing支持数量的ERR错误提示，检查xTaxi的信息提示是否符合预期。

[UCA-79 Scenario 22] Routing路测增加测试用例：对于xTaxi发送的路线，使用故障注入使Routing发出途径点、终点位置超过HDMap已有范围的ERR错误提示，检查xTaxi的信息提示是否符合预期。

[UCA-79 Scenario 23] Routing路测增加测试用例：对于xTaxi发送的路线，使用故障注入使Routing发出途径点、终点位置超过图层设置支持范围的ERR错误提示，检查xTaxi的信息提示是否符合预期。

[UCA-79 Scenario 25] Routing路测增加测试用例：对于xTaxi发送的路线，Routing路测增加测试用例：使用故障注入使Routing发出途径点、终点数量超过Routing支持数量的ERR错误提示，检查TRGS的信息提示是否符合预期。

[UCA-79 Scenario 26] Routing路测增加测试用例：对于TRGS发送的路线，使用故障注入使Routing发出途径点、终点不连通的ERR错误提示，检查TRGS的车端信息提示是否符合预期。

[UCA-79 Scenario 27] Routing路测增加测试用例：对于TRGS发送的路线，使用故障注入使Routing发出途径点、终点位置超过HDMap已有范围的ERR错误提示，检查TRGS车端的信息提示是否符合预期。

[UCA-79 Scenario 28]Routing路测增加测试用例：对于TRGS发送的路线，使用故障注入使Routing发出途径点、终点位置超过图层设置支持范围的ERR错误提示，检查TRGS车端的信息提示是否符合预期。

xView Feature Test

[UCA-79 Scenario 12] xView测试增加路测测试用例：逐个选取xView图层、发送终点，均应正常生成新路线。

[UCA-79 Scenario 13] xView测试增加路测测试用例：逐个选取第三方地图选项、发送终点，均应正常生成新路线。

[UCA-79 Scenario 15] xView测试增加路测测试用例：设置途径点、终点数量超过允许值的路线，xView应明确提示该设置不可正常生成路线。

[UCA-79 Scenario 17] xView测试增加路测测试用例：使用xView故意选取超过HDMap已有范围的途径点、终点，应无法实现。

[UCA-79 Scenario 48] 增加xView白盒测试用例，给Routing处于限行车道+限行时间的起点，xView应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 49] 增加xView白盒测试用例，给Routing处于限行车道+限行时间的途径点、终点，且限行无法避开的路线，xView应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 53] 增加xView白盒测试用例，给Routing处于Blacklist的途径点、终点的路线，xView应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 35] 对xView增加路测测试用例，设置地图图层、发送目的地；

[UCA-79 Scenario 36] 对xView增加路测测试用例，设置第三方地图设置、发送目的地；

[UCA-79 Scenario 37] 对xView增加路测测试用例，使用xView地图选点功能发送目的地；

[UCA-79 Scenario 39] 对xView增加路测测试用例，接收TRGS任务

xTaxi/xApp Feature Test

[UCA-79 Scenario 19] 增加白盒测试，确保xTaxi发送的途径点、终点数据格式合法

[UCA-79 Scenario 20] xTaxi测试增加路测测试用例：设置途径点、终点数量超过允许值的路线，xTaxi应明确提示该设置不可正常生成路线。

[UCA-79 Scenario 22] xTaxi测试增加路测测试用例：使用xTaxi故意选取超过HDMap已有范围的途径点、终点，应无法实现。

[UCA-79 Scenario 23] xTaxi测试增加路测测试用例：使用xTaxi故意选取超过图层设置的途径点、终点，应无法实现。

[UCA-79 Scenario 48] 增加xTaxi白盒测试用例，给Routing处于限行车道+限行时间的起点，xTaxi应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 50] 增加xTaxi黑盒测试用例，给Routing处于限行车道+限行时间的途径点、终点，且限行无法避开的路线，xTaxi应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 52] 增加白盒测试用例，xTaxi应支持Routing模块因起点处于PCV Blacklist而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 54] 增加xTaxi黑盒测试用例，给Routing处于Blacklist的途径点、终点的路线，TRGS应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 38] 对xTaxi增加路测测试用例，使用xTaxi发送单个终点的路线

[UCA-79 Scenario 38] 对xTaxi增加路测测试用例，使用xTaxi发送具有1个途径点、终点的路线

[UCA-79 Scenario 38] 对xTaxi增加路测测试用例，使用xTaxi发送3个途径点、终点的路线

TRGS Feature Test

[UCA-79 Scenario 24] 增加白盒测试，确保TRGS发送的途径点、终点数据格式合法

[UCA-79 Scenario 25] TRGS测试增加前端测试用例：设置途径点、终点数量超过允许值的路线，TRGS应明确提示该设置不可正常生成路线。

[UCA-79 Scenario 26] TRGS测试增加前端测试用例：设置起点、途径点、终点在地图上不连通的路线，TRGS应明确提示该设置未能正常生成路线。

[UCA-79 Scenario 27] TRGS测试增加路测测试用例：使用TRGS故意选取超过HDMap已有范围的途径点、终点，应无法实现。

[UCA-79 Scenario 28] TRGS测试增加路测测试用例：使用TRGS故意选取超过图层设置的途径点、终点，应无法实现。

[UCA-79 Scenario 48] 增加TRGS白盒测试用例，给Routing处于限行车道+限行时间的起点，TRGS应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 51] 增加TRGS黑盒测试用例，给Routing处于限行车道+限行时间的途径点、终点，且限行无法避开的路线，TRGS应能给出用户准确的错误提示，不产生连带故障。

[UCA-79 Scenario 52] 增加白盒测试用例，TRGS应支持Routing模块因起点处于Blacklist而发出的ERR信息，给出用户准确提示信息，不应产生连带故障。

[UCA-79 Scenario 55] 增加TRGS黑盒测试用例，给Routing处于Blacklist的途径点、终点的路线，TRGS应能给出用户准确的错误提示，不产生连带故障。

Routing Feature Test

[UCA-79 Scenario 4] 增加Routing路线生成能力测试，对每一幅地图起点、途径点、重点、图层进行大规模遍历。检查算法缺陷、地图连通性。

[UCA-79 Scenario 5] 根据算法分析的最大途径点数量，建立途径点最大数量测试用例；

[UCA-79 Scenario 6] 根据算法分析的最大路线长度，建立路线长度最大测试用例

[UCA-79 Scenario 7] 根据算法分析能够支持的道路结构，建立(特殊)道路结构测试用例

[UCA-79 Scenario 12] Routing路测增加测试用例：在xView中设置更严格的图层，如Driverless，在地图选点/xTaxi/TRGS上使用更宽泛的图层（如Stress/Pilot），发送终点时，Routing的响应和ERR报错信息应清晰明了、符合预期。

[UCA-79 Scenario 14] 增加白盒测试，确保xView发送的途径点、终点数据格式合法

[UCA-79 Scenario 14] 增加白盒测试，确保当Routing收到的路线途径点、终点数据格式不正常，而无法生成路线时，能够发出针对性的ERR提示

[UCA-79 Scenario 16] Routing路测增加测试用例：使用xView故意注入不连通的路线，检查Routing发出的ERR错误提示、xView的信息提示是否符合预期

[UCA-79 Scenario 18] Routing路测增加测试用例：使用xView故意注入超过图层设置的途径点、终点，检查Routing发出的ERR错误提示、xView的信息提示是否符合预期

[UCA-79 Scenario 29] Routing路测增加测试用例：使用具有部分故障数据格式的测试地图，检查Routing模块能否发现地图数据异常。

[UCA-79 Scenario 30] Routing路测增加测试用例：使用具有部分数据丢失的测试地图，检查Routing模块能否发现地图数据异常。

[UCA-79 Scenario 32] 增加Routing白盒测试用例，给Routing超过HDMap已有范围的起点，Routing应能发出恰当的错误提示。

[UCA-79 Scenario 34] 增加Routing白盒测试用例，给Routing超过图层设置范围的起点，Routing应能发出恰当的错误提示。

[UCA-79 Scenario 41] 对Routing增加路测测试用例，在车辆不具有互联网连接时发送需要请求第三方地图的路线请求，车辆应能正常生成路线

[UCA-79 Scenario 41] 对Routing增加路测测试用例，在车辆具有互联网连接，但互联网卡顿时发送需要请求第三方地图的路线请求，车辆应能正常生成路线

[UCA-79 Scenario 41] 对Routing增加仿真测试用例，在车辆具有互联网连接，但第三方接口持续报错时（可使用Mock Data），发送需要请求第三方地图的路线请求，车辆应能正常生成路线

[UCA-79 Scenario 41] 对Routing增加路测测试用例，在车辆具有互联网连接，且第三方服务正常时请求第三方地图的路线请求，车辆应能正常生成路线

[UCA-79 Scenario 44] 对Routing增加白盒测试用例，生成指定起终点路线后，在xRT应收到对应信息。

[UCA-79 Scenario 47] 对Routing增加路测测试用例，发送A、B、C三次不同的新路线，检查Planning是否响应A、B、C三条路线。出问题时，发送C之后，Planning可能仍沿B行驶。

[UCA-79 Scenario 48] 增加Routing白盒测试用例，给Routing处于限行车道+限行时间的起点，Routing应能发出恰当的错误提示。

[UCA-79 Scenario 49] 增加Routing白盒测试用例，给Routing处于人工判断不可避免的限行车道+限行时间的途径点、终点，Routing应能发出恰当的错误提示。

[UCA-79 Scenario 52] 增加Routing白盒测试用例，给Routing处于PCV Dynamic Map Blacklist区域，Routing应能发出恰当的错误提示。

[UCA-79 Scenario 53] 增加Routing白盒测试用例，给Routing处于PCV Dynamic Map Blacklist区域的途径点、终点，Routing应能发出恰当的错误提示。

xTeleguidance Feature Test

[UCA-79 Scenario 9] Teleguidance功能测试增加测试用例：开启Forbidden Reroute，使用xView, xApp, TRGS发送新路线，车辆应当正常相应新路线。

Fleet Road-test

[UCA-79 Scenario 42] 进行ODD遍历测试，确保ODD环境内部的车载定位处于正常状态

[UCA-83 Scenario 25] 采集各地信号，防止车辆进入低信号区域。

📙 Management and training

Remote Assistance (Teleguidance Operator)

[UCA-79 Scenario 1] Teleguidance培训手册中，应包含Routing模块ERR、FATAL的常见原因和处理流程

[UCA-79 Scenario 9] Teleguidance培训手册中，应包含Forbidden Reroute功能的使用条件、功能限制

[UCA-79 Scenario 34] Teleguidance培训手册中，应包含车辆停靠到高速公路应急车道之后，恢复正常自动驾驶功能的标准操作流程

[UCA-79 Scenario 48] Teleguidance培训手册中，应包含车辆(静止或移动中)起点处于限行车道+限行时段时，恢复正常自动驾驶功能的标准操作流程

[UCA-79 Scenario 52] Teleguidance培训手册中，应包含车辆(静止或移动中)起点处于PCV Blacklist路段时，恢复正常自动驾驶功能的标准操作流程

[UCA-87 Scenario 23] Teleguidance培训手册中，应包含Force Reroute功能是使用流程。培训手册中需要提示：使用该功能时，需确认xView界面已产生新的路线、新的规划轨迹，方可进行下一步操作（如释放MRM EStop、释放Hybrid Stop等）。

