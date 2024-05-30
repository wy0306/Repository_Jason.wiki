<h1 data-pm-slice="1 4 []"><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content">概述</span></h1><p>在功能安全(ISO 26262)和预期功能安全(ISO/PAS 21448)分析中，对每个潜在的危险事件进行严重度 S(Severity)、暴露概率 E(Exposure)、可控性 C(Controllability)分析是一项基础工作。通过系统地分析每个危险的严重性、暴露度和可控性，有助于制定有针对性的优先级、安全目标(Safety Goal)、安全机制、验证和确认策略，最终将风险降低到可接受程度。</p><p>具体的工作包括：</p><ol><li><p><strong>风险评估和优先级排序</strong><br>通过分析每个危险的S、E、C属性，可以估算出该危险的风险的严重程度和优先级。这有助于项目团队合理分配资源,优先处理高风险的问题。</p></li><li><p><strong>安全目标的制定</strong><br>根据S、E、C分析的结果,可以为每个危险设定明确的安全目标(如Automotive Safety Integrity Level, ASIL)，从而确定必须达到的风险降低水平。例如，对于S3/E4/C3的高风险事件,安全目标可能是将其风险降低到ASIL-A以下；而对于S1/E1/C1的低风险事件,可以接受QM级别的风险。</p></li><li><p><strong>安全机制的设计</strong><br>针对不同S、E、C等级的危险，需要设计不同的安全机制。例如，对于S3/E4的高暴露风险,可能需要设计冗余或故障保护机制;而对于S1/E1的低暴露风险，可能只需要一些基本的异常处理。通过S、E、C分析，可以指导安全机制的选择和设计。</p></li><li><p><strong>验证和确认的策略</strong><br>S、E、C分析的结果也会影响后续的验证和确认(Verification and Validation, V&amp;V)策略。对于高风险的危险，需要进行更全面、更严格的V&amp;V活动，如形式化验证、故障注入测试等；而对于低风险的危险，可以相对简化V&amp;V的过程。</p></li><li><p><strong>安全论证和证据</strong><br>在安全论证(Safety Case)中,S、E、C分析是一个重要的论据,用于说明系统如何识别和控制潜在的危险。通过提供S、E、C分析的过程和结果,可以证明系统已经充分考虑了各种风险,并采取了适当的措施。 总之,S、E、C分析是功能安全和预期功能安全的基础,贯穿了整个安全生命周期。通过系统地分析每个危险的严重性、暴露度和可控性,可以更好地理解系统面临的风险,并制定有针对性的安全策略,最终达到降低风险、防止事故的目的。</p></li></ol><p><div class="image"><img src="/api/attachments.redirect?id=0ceba59b-263a-4460-9e52-6c764124b7c6" contenteditable="false"><p class="caption"></p></div></p><h1><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content">标准判别方法</span></h1><h2><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content">标准文档</span></h2><ul><li><p>SAE J2980:2023 《Considerations for ISO 26262 ASIL Hazard Classification》</p></li><li><p>ISO 26262-3:2018 - Road vehicles — Functional safety</p></li><li><p>GB/Z 42285-2022《道路车辆 电子电气系统ASIL等级确定方法指南》国家标准化指导文件 <a href="https://std.samr.gov.cn/gb/search/gbDetailedCNF?id=62ED71CFF31D8E8CE05397BE0A0A5658" class="use-hover-preview" rel="noopener noreferrer nofollow">链接</a> ——引用SAE J2980:2015</p></li><li><p>GB/T 34590-2022  《GB/T 34590.3-2022  道路车辆 功能安全 第3部分：概念阶段》</p></li><li><p>ISO 21448-2022  - Road vehicles — Safety of the intended functionality</p></li><li><p>GB/T 43267-2023  《道路车辆 预期功能安全》<a href="https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=178609&amp;action=view" class="use-hover-preview" rel="noopener noreferrer nofollow">内网LINK</a> ——引用ISO 21448-2022</p></li></ul><p>参考文档：</p><ul><li><p>OMNEX Guideline - S/E/C Determination for FuSa Hazards</p></li></ul><h2><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content">严重度 (Severity, S) 的判别</span></h2><p>严重度表示当故障发生时,可能对驾驶员或其他交通参与者造成的伤害程度。严重度可以根据潜在伤害的程度,用AIS(Abbreviated Injury Scale)等医学指标来量化，也可以用经济损失来衡量,如维修费用、医疗费用、法律赔偿等。严重性分为4个等级:</p><div class="scrollable-wrapper table-wrapper"><div class="scrollable">
严重度等级 | 定性描述 | 定量判断
-- | -- | --
S0 | 无伤害 | AIS0及AIS1-6可能性<10%；不能被归为安全相关的损害
S1 | 轻度和中度伤害 | AIS 1-6可能性>10%（不属于S2和S3）
S2 | 严重的和危及生命的伤害（有存活的可能） | AIS 3-6可能性>10%（不属于S3）
S3 | 危及生命的伤害（存活不确定），致命的伤害 | AIS 5-6可能性>10%

</div></div>概述

在功能安全(ISO 26262)和预期功能安全(ISO/PAS 21448)分析中，对每个潜在的危险事件进行严重度 S(Severity)、暴露概率 E(Exposure)、可控性 C(Controllability)分析是一项基础工作。通过系统地分析每个危险的严重性、暴露度和可控性，有助于制定有针对性的优先级、安全目标(Safety Goal)、安全机制、验证和确认策略，最终将风险降低到可接受程度。

具体的工作包括：

风险评估和优先级排序
通过分析每个危险的S、E、C属性，可以估算出该危险的风险的严重程度和优先级。这有助于项目团队合理分配资源,优先处理高风险的问题。

安全目标的制定
根据S、E、C分析的结果,可以为每个危险设定明确的安全目标(如Automotive Safety Integrity Level, ASIL)，从而确定必须达到的风险降低水平。例如，对于S3/E4/C3的高风险事件,安全目标可能是将其风险降低到ASIL-A以下；而对于S1/E1/C1的低风险事件,可以接受QM级别的风险。

安全机制的设计
针对不同S、E、C等级的危险，需要设计不同的安全机制。例如，对于S3/E4的高暴露风险,可能需要设计冗余或故障保护机制;而对于S1/E1的低暴露风险，可能只需要一些基本的异常处理。通过S、E、C分析，可以指导安全机制的选择和设计。

验证和确认的策略
S、E、C分析的结果也会影响后续的验证和确认(Verification and Validation, V&V)策略。对于高风险的危险，需要进行更全面、更严格的V&V活动，如形式化验证、故障注入测试等；而对于低风险的危险，可以相对简化V&V的过程。

安全论证和证据
在安全论证(Safety Case)中,S、E、C分析是一个重要的论据,用于说明系统如何识别和控制潜在的危险。通过提供S、E、C分析的过程和结果,可以证明系统已经充分考虑了各种风险,并采取了适当的措施。 总之,S、E、C分析是功能安全和预期功能安全的基础,贯穿了整个安全生命周期。通过系统地分析每个危险的严重性、暴露度和可控性,可以更好地理解系统面临的风险,并制定有针对性的安全策略,最终达到降低风险、防止事故的目的。

标准判别方法

标准文档

SAE J2980:2023 《Considerations for ISO 26262 ASIL Hazard Classification》

ISO 26262-3:2018 - Road vehicles — Functional safety

GB/Z 42285-2022《道路车辆 电子电气系统ASIL等级确定方法指南》国家标准化指导文件 [链接](https://std.samr.gov.cn/gb/search/gbDetailedCNF?id=62ED71CFF31D8E8CE05397BE0A0A5658) ——引用SAE J2980:2015

GB/T 34590-2022  《GB/T 34590.3-2022  道路车辆 功能安全 第3部分：概念阶段》

ISO 21448-2022  - Road vehicles — Safety of the intended functionality

GB/T 43267-2023  《道路车辆 预期功能安全》[内网LINK](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=178609&action=view) ——引用ISO 21448-2022

参考文档：

OMNEX Guideline - S/E/C Determination for FuSa Hazards

严重度 (Severity, S) 的判别

严重度表示当故障发生时,可能对驾驶员或其他交通参与者造成的伤害程度。严重度可以根据潜在伤害的程度,用AIS(Abbreviated Injury Scale)等医学指标来量化，也可以用经济损失来衡量,如维修费用、医疗费用、法律赔偿等。严重性分为4个等级:

严重度等级

定性描述

定量判断

S0

无伤害

AIS0及AIS1-6可能性<10%；不能被归为安全相关的损害

S1

轻度和中度伤害

AIS 1-6可能性>10%（不属于S2和S3）

S2

严重的和危及生命的伤害（有存活的可能）

AIS 3-6可能性>10%（不属于S3）

S3

危及生命的伤害（存活不确定），致命的伤害

AIS 5-6可能性>10%

对于AIS的介绍，见Wiki文档 [Collision Severity Model](https://github.com/doc/collision-severity-model-q7JviFwqQw) 

暴露概率 (Exposure, E) 的判别

暴露概率表示车辆在正常使用条件下,处于可能导致危险事件的运行状态的频率和概率。暴露概率可以用故障或危险场景的发生频率来量化，单位为每小时、每公里、每次使用等，也可以用累积的暴露时间或里程来衡量，如全生命周期内的总工作时间或总行驶里程。严重性分为5个等级:

暴露概率等级

定性描述

定量判断1 基于运行场景频率

定量判断2 基于运行场景持续时间

E0

不可能

无定义

无定义

E1

非常低的概率

对于绝大多数驾驶员小于一年发生一次

无定义

E2

低概率

对于绝大多数驾驶员一年发生几次

<1% 平均运行时间

E3

中等概率

对于一般的驾驶员一个月发生一次或多次

1%～10% 平均运行时间

E4

高概率

平均几乎发生在每次驾驶中

>10% 平均运行时间

可控性 (Controllability, C)判别

可控性表示驾驶员或其他交通参与者在危险情况发生时避免伤害的难易程度。可控性等级可以通过使用现有的数据、通过在模拟器或车辆进行测试、或通过咨询跨学科专家团队（例如，人为因素）来确定。可控性可以用驾驶员成功避免伤害的概率来量化，也可以用驾驶员反应时间、制动时间等指标量化。分为4个等级:

可控性等级

定性描述

定量判断

C0

可控

如果针对特定危害存在专用法规，当它在考虑控制的充分性上与现有的经验保持一致，可控性可以评C0

C1

简单可控

超过99％的普通驾驶员或交通参与者能够避免伤害

C2

通常可控

90％到99％普通驾驶员或交通参与者能够避免伤害

C3

难以控制或不可控

不到90％普通驾驶员或交通参与者能够避免伤害

使用S、E、C导出ASIL目标

确定参数S/E/C之后，引入汽车安全完整性等级（ASIL）的概念以衡量风险类别。ASIL有四个等级，用于指定项目或元素的必要功能安全（FuSa）措施，以避免不合理的风险，见下表。

严重性 Severity 

暴露度 Exposure

可控性 Controllablity C1

可控性 Controllablity C2

可控性 Controllablity C3

S1

E1

QM

QM

QM

S1

E2

QM

QM

QM

S1

E3

QM

QM

A

S1

E4

QM

A

B

S2

E1

QM

QM

QM

S2

E2

QM

QM

A

S2

E3

QM

A

B

S2

E4

A

B

C

S3

E1

QM

QM

A

S3

E2

QM

A

B

S3

E3

A

B

C

S3

E4

B

C

D

使用S/E/C方法评价无人驾驶车队的问题

1. ASIL等级与安全措施

对于汽车软件系统,ASIL等级会直接影响软件的开发和测试验证过程。根据ISO 26262-6和ISO 26262-8的要求,不同ASIL等级需要采取不同严格程度的措施。

尽管SOTIF 6.3 危害识别中指出：在分析SOTIF相关的危害时，不会为危害事件确定汽车安全完整性等级（ASIL）。然而，严重度（S）、暴露概率（E）和可控性（C）参数可用于调整确认工作所需的工作量。因此，考虑S、E、C对于HARA得到的结果仍具有参考意义。

本段内容由Claude-3-Opus生成

软件安全需求 

ASIL-QM/A: 按照常规的软件需求规范进行定义,重点关注功能性需求 

ASIL-B: 需要明确定义软件安全需求,并与系统级安全需求进行追踪 

ASIL-C/D: 安全需求需要经过正式的评审和验证,并采用形式化方法进行描述

软件架构设计 

ASIL-QM/A: 遵循常规的软件架构设计原则,模块化、可测试性等 

ASIL-B: 需要进行软件安全架构设计,识别并隔离安全相关的模块 

ASIL-C/D: 采用防御性编程、安全通信协议等方法,实现高可靠性和容错性

软件单元设计和实现 

ASIL-QM/A: 按照常规的编码规范和最佳实践进行开发 

ASIL-B: 需要采用安全编码标准(如MISRA C),避免常见的编程错误和漏洞 

ASIL-C/D: 除了B级的要求外,还需要采用形式化开发方法,如模型驱动开发、静态分析等

软件验证和测试 

ASIL-QM/A: 执行常规的软件测试,如功能测试、集成测试等 

ASIL-B: 需要制定详细的测试计划和测试用例,提高测试覆盖率(如语句覆盖、分支覆盖) 

ASIL-C/D: 除了B级的要求外,还需要进行严格的安全验证,如故障注入测试、形式化验证等

配置管理和变更控制 

ASIL-QM/A: 遵循基本的配置管理原则,记录和跟踪重要的变更 

ASIL-B: 需要建立完善的配置管理体系,对安全相关的变更进行评审和批准 

ASIL-C/D: 采用最严格的变更控制流程,确保变更不会引入新的安全风险

文档和追踪 

ASIL-QM/A: 按照常规的文档管理要求,维护关键的开发文档 

ASIL-B: 需要建立完善的文档体系,覆盖安全需求、设计、测试等各个环节 

ASIL-C/D: 采用安全论证(Safety Case)的方法,系统性地论证软件满足安全目标

2. 用于无人驾驶车队、远程监控和远程协助时的可控性

SOTIF规定 对于危害的可控性，除自车的可控能力外，还需要考虑其他交通参与者避免伤害的能力。

因此，当非预期制动/加速/转向幅度较大时，即便有远程监控操作员在数秒内接入并处理，危险对于社会交通参与者的可控性并不会降低。

因此初步考虑：无人驾驶，只有远程协助时，几乎所有的危险都不可控，按C3处理。

OMNEX Guidance:  Another situation is in a higher ADS, such as L3, there are driving tasks that drivers are not in the control loop. In this case, there is no one to control the vehicle if hazardous event occurs, and controllability of concerned hazardous event should be marked directly as C3. At the same time, there is also a possibility that driver is in the control loop, e.g. driver is performing a fallback while hazardous event happens during fallback for a L3 ADS system, then the controllability of this hazardous event should be determined according to normal way. 

3. 预期功能安全关注的范围

预期功能安全 不关心暴露概率。

SOTIF中也观察后方车辆的其他受影响车辆的可控性。

SOTIF 6.3 危害识别 

注1 ：与GB/T 34590.3不同，在分析SOTIF相关的危害时，不会为危害事件确定汽车安全完整性等级（ASIL）。然而，严重度（S）暴露概率（E）和可控性（C）参数可用于调整确认工作所需的工作量。

可控性参数C可用于评估SOTIF相关危害是否可控。关于道路参与者反应的研究或假设可用于支持可控性评级。

SOTIF 6.4 风险评估

可以使用GB/T 34590.3—2022中第6章的描述的方法来评估伤害的严重度和危害事件的可控性。尽管共享分析方法，但SOTIF分析中观察到的结果和特定危害的评估参数可以是不同的。

注2：……暴露概率不适本章风险评估的决定参数。……

如果在功能修改后，危害事件被判断为S=0或C=0，则该危害已得到充分解决。

4. 只用严重性：

如果这样简化，那么安全措施简化成下表（由GPT-4-Omni生成）：

严重度

参考ASIL等级

开发阶段

测试验证

S1

ASIL-B

- 详细的安全需求和功能需求文档
- 详细的系统设计和软件架构设计
- 遵循严格的编码标准和指南（如MISRA C/C++）

- 单元测试，确保每个模块的功能正确
- 集成测试，确保模块之间的接口和交互正确
- 功能安全验证和确认，确保系统满足安全需求

S2

ASIL-C

- 更详细和严格的安全需求文档
- 更详细的系统设计和软件架构设计，增加冗余和故障检测机制
- 更严格的编码标准和指南，可能需要使用形式化方法进行验证

- 更高覆盖率的单元测试，可能需要使用静态分析工具
- 更详细的集成测试，确保所有安全机制的正确实现
- 更严格的功能安全验证和确认，可能需要进行故障注入测试

S3

ASIL-D

- 最详细和严格的安全需求文档，可能需要进行形式化验证
- 最详细的系统设计和软件架构设计，增加多层次的冗余和故障检测机制
- 最严格的编码标准和指南，可能需要使用形式化方法进行验证和证明

- 最高覆盖率的单元测试，必须使用静态分析和动态分析工具
- 最详细的集成测试，确保所有安全机制的正确实现和冗余机制的有效性
- 最严格的功能安全验证和确认，必须进行故障注入测试和形式化验证