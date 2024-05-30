<h1 data-pm-slice="1 3 []"><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content"><strong>事故受伤程度定义</strong></span></h1><p>根据UL 4600标准的要求，对于自动驾驶的评价必须分析不同严重程度的事故率（条款16.2.1）。根据ISO 26262标准的定义，车辆在道路的风险分为车辆发生事故的概率和事故的严重程度。事故的严重程度由Association for the Advancement of Automotive Medicine (AAAM) 发布的Abbreviated Injury Scale (AIS) 来确定。 AIS 一共有7个等级：</p><ul><li><p>AIS 0： 没有受伤；</p></li><li><p>AIS 1： 轻度受伤，例如皮肤割伤，肌肉疼痛，颈部过渡屈伸损伤；</p></li><li><p>AIS 2： 中度受伤，例如深度肌肉伤口，脑震荡伴有长达15分钟的失去意识，未并发的长骨骨折，未并发的肋骨骨折等；</p></li><li><p>AIS 3： 严重但不危及生命的伤势，例如颅骨骨折但无脑损伤，第四颈椎以下的脊椎脱位但无脊髓损伤，多处肋骨骨折但无逆向呼吸等；</p></li><li><p>AIS 4： 严重伤势（危及生命，存活可能性较大），例如脑震荡伴有或无颅骨骨折，长达12小时的失去意识，逆向呼吸；</p></li><li><p>AIS 5： 危重伤势（危及生命，存活前景不确定）例如第四颈椎以下的脊椎骨折伴有脊髓损伤，肠道撕裂，心脏撕裂，包括颅内出血在内长达12小时的失去意识；</p></li><li><p>AIS 6： 极度危急或致命的伤势，例如第三颈椎以上的颈椎骨折伴有脊髓损伤，极度危急的身体腔开放性伤口（胸腔和腹腔等）等。</p></li></ul><p>根据车辆在碰撞中的动力变化参数，事故参与者特征，和车辆特征计算得到AIS不同等级的概率 P(AIS)。事故中多方参与者中概率最大的代表事故的严重程度，即P(MAIS)。ISO 26262 根据概率定义了严重或者威胁生命的事故 （S2&amp;S3）： P(MAIS3+)&gt;=10% 。</p><div class="scrollable-wrapper table-wrapper"><div class="scrollable">
事故类型 | ES0 | ES1 | ES2
-- | -- | -- | --
V2P | 碰撞位置在车前或者车后时，相对速度<5kmh; or 碰撞位置在车其他位置，相对速度<10kmh; or adc 速度为0，被接触 | 碰撞位置在车前或者车后时，相对速度>=5kmh; or 碰撞位置在车其他位置，相对速度>=10kmh。 | P(Mais3+)>=10%
V2B | 碰撞位置在车前或者车后时，相对速度<5kmh; or 碰撞位置在车其他位置，相对速度<10kmh;。or adc 速度为0，被接触 | 碰撞位置在车前或者车后时，相对速度>=5kmh; or 碰撞位置在车其他位置，相对速度>=10kmh。 | P(Mais3+)>=10%
V2M | 碰撞位置在车前或者车后时，相对速度<5kmh, 碰撞位置在车其他位置，相对速度为10<10kmh; or adc 速度为0，被接触 | 碰撞位置在车前或者车后时，相对速度>=5kmh, 碰撞位置在车其他位置，相对速度为10>=10kmh。 | P(Mais3+)>=10%
SV | P(Mais3+)<0.4% | P(Mais3+)>=0.4% | P(Mais3+)>=10%
V2V | P(Mais3+)<0.4% | P(Mais3+)>=0.4% | P(Mais3+)>=10%

</div></div><p></p><h1><span contenteditable="false" class="heading-actions "><button type="button" class="heading-anchor">#</button><button type="button" class="heading-fold "><svg fill="currentColor" width="12" height="24" viewBox="6 0 12 24" xmlns="http://www.w3.org/2000/svg"><path d="M8.23823905,10.6097108 L11.207376,14.4695888 L11.207376,14.4695888 C11.54411,14.907343 12.1719566,14.989236 12.6097108,14.652502 C12.6783439,14.5997073 12.7398293,14.538222 12.792624,14.4695888 L15.761761,10.6097108 L15.761761,10.6097108 C16.0984949,10.1719566 16.0166019,9.54410997 15.5788477,9.20737601 C15.4040391,9.07290785 15.1896811,9 14.969137,9 L9.03086304,9 L9.03086304,9 C8.47857829,9 8.03086304,9.44771525 8.03086304,10 C8.03086304,10.2205442 8.10377089,10.4349022 8.23823905,10.6097108 Z"></path></svg></button></span><span class="heading-content">Future work:</span></h1><p>关于事故模型还需要的工作有：</p><ol><li><p>针对所有的碰撞情况，增加ES1的判断模型</p></li><li><p>针对VRU和SV，针对小孩单独开发模型</p></li></ol>事故受伤程度定义

根据UL 4600标准的要求，对于自动驾驶的评价必须分析不同严重程度的事故率（条款16.2.1）。根据ISO 26262标准的定义，车辆在道路的风险分为车辆发生事故的概率和事故的严重程度。事故的严重程度由Association for the Advancement of Automotive Medicine (AAAM) 发布的Abbreviated Injury Scale (AIS) 来确定。 AIS 一共有7个等级：

AIS 0： 没有受伤；

AIS 1： 轻度受伤，例如皮肤割伤，肌肉疼痛，颈部过渡屈伸损伤；

AIS 2： 中度受伤，例如深度肌肉伤口，脑震荡伴有长达15分钟的失去意识，未并发的长骨骨折，未并发的肋骨骨折等；

AIS 3： 严重但不危及生命的伤势，例如颅骨骨折但无脑损伤，第四颈椎以下的脊椎脱位但无脊髓损伤，多处肋骨骨折但无逆向呼吸等；

AIS 4： 严重伤势（危及生命，存活可能性较大），例如脑震荡伴有或无颅骨骨折，长达12小时的失去意识，逆向呼吸；

AIS 5： 危重伤势（危及生命，存活前景不确定）例如第四颈椎以下的脊椎骨折伴有脊髓损伤，肠道撕裂，心脏撕裂，包括颅内出血在内长达12小时的失去意识；

AIS 6： 极度危急或致命的伤势，例如第三颈椎以上的颈椎骨折伴有脊髓损伤，极度危急的身体腔开放性伤口（胸腔和腹腔等）等。

根据车辆在碰撞中的动力变化参数，事故参与者特征，和车辆特征计算得到AIS不同等级的概率 P(AIS)。事故中多方参与者中概率最大的代表事故的严重程度，即P(MAIS)。ISO 26262 根据概率定义了严重或者威胁生命的事故 （S2&S3）： P(MAIS3+)>=10% 。

事故类型

ES0

ES1

ES2

V2P

碰撞位置在车前或者车后时，相对速度<5kmh; or 碰撞位置在车其他位置，相对速度<10kmh; or adc 速度为0，被接触

碰撞位置在车前或者车后时，相对速度>=5kmh; or 碰撞位置在车其他位置，相对速度>=10kmh。

P(Mais3+)>=10%

V2B

碰撞位置在车前或者车后时，相对速度<5kmh; or 碰撞位置在车其他位置，相对速度<10kmh;。or adc 速度为0，被接触

碰撞位置在车前或者车后时，相对速度>=5kmh; or 碰撞位置在车其他位置，相对速度>=10kmh。

P(Mais3+)>=10%

V2M

碰撞位置在车前或者车后时，相对速度<5kmh, 碰撞位置在车其他位置，相对速度为10<10kmh; or adc 速度为0，被接触

碰撞位置在车前或者车后时，相对速度>=5kmh, 碰撞位置在车其他位置，相对速度为10>=10kmh。

P(Mais3+)>=10%

SV

P(Mais3+)<0.4%

P(Mais3+)>=0.4%

P(Mais3+)>=10%

V2V

P(Mais3+)<0.4%

P(Mais3+)>=0.4%

P(Mais3+)>=10%

根据事故的参与者，我们把事故分为5个大类：

VRU-Pedestrian (PED) , 行人；

VRU-Bicycle (BC), 自行车, 目前把自行车和三轮车归为一类；

VRU-Motorcycle (MC), 摩托车，目前perception没有摩托车，后面根据perception会同步更新；

Single Vehicle (SV), 单个车辆；

Vehicle to Vehicle (V2V), 车与车。在仿真场景中，第一个碰撞过程为研究的事故，因此我们只考虑2辆车碰撞情况。

指标的运用

Severity metric评价的是如果发生collision的严重程度，主要输出了两个值：（1）MAIS3+的概率；（2）是否为严重事故（S2+），表示为0/1。 因此对于单个collision，我们可以评价是否为严重事故，如果是给予最高的优先级要求RD解决。对于大规模regression，我们可以把结果集计为2个重要指标，即（1）严重事故的总数，反映了发生ISO 26262中要求的ES2+的事故数。在里程数较少的情况，ES2+可能比较难以观测到。因此我们可以用（2）P(MAIS3+）的总和，这是从医学角度给出的发生MAIS3+的事故总数。

事故受伤模型

事故受伤模型是考虑在事故发生是，不同AIS发生的概率来定义事故严重程度， 因此采用logit模型， 即：

p(class=1|X1, X2, …Xn)=1/(1+exp(-z)), 其中z由一系列参数计算得出。 

VRU和SV模型

VRU和SV的模型是根据文章 [Lubbe et al. (2022)](https://drive.google.com/file/d/1KCjFm6uzwZioafGBR-WpX77Q67Nd3L8d/view?usp=sharing) 开发的模型。该模型主要考虑了事故的影响速度impact speed （是事故参与者的相对速度）还有研究对象的年龄。具体模型为：

PED: z=-6.190+0.078*v+0.038*age

BC:  z=-7.467+0.079*v+0.047*age

MC:  z=-4.555+0.040*v+0.011*age

SV:  z=-7.654+0.041*v+0.021*age

其中，v 是 impact speed; age取35岁。

参考ES2+的定义需要P(MAIS3+）大于10%，对于PED,BC, MC, 和SV 的impact speed分别是:

ES2 impact speed (kmh)

Ped

35

Cyclist 

46

Motorcycle

50

Vehicle

116

V2V模型

在V2V模型中，车辆的碰撞后的delta-velocity (delta-v) 和 principle degree of force (PDOF) 是影响事故程度的最重要的两个因素。本项目中采用McMurry et al. (2021) 开发的车辆事故模型。该模型可以估计两辆车在平面任意角度碰撞的事故严重程度。其AIS3+ 的模型是：

 Z=-9.995+0.264*math.cos(rPDOF)-0.249*math.sin(rPDOF)+0.053*math.cos(2*rPDOF)+0.298*math.sin(2*rPDOF)+0.117*delta_v+0.138*hit_object_suv_truck_van+1.135*hit_object_large_object+1.550*hit_object_other-0.234)*self_car_type_suv_truck_van+1.579*unbelted+0.257*female+0.091*rear_seat+0.331*passenger_role+0.047*age-0.052*model_year_2010+0.008*math.cos(rPDOF)*delta_v-0.010*math.sin(rPDOF)*delta_v-0.033)*math.cos(2*rPDOF)*delta_v-0.009*math.sin(2*rPDOF)*delta_v)

其中，

rPDOF是车辆受力方向和乘客位置决定的，具体逻辑如图X所示;

delta-V 是车辆碰撞后和碰撞前的速度差， PDOF和delta-V的计算方法在下一部分解释。 ‘hit_object_suv_truck_van‘，’hit_object_large_obejct’, ‘hit_object_other’, ’self_car_type_suv_truck_van’ 是0/1 dummy 变量，代表车辆自身和其相撞车辆的类型，

’unbelted‘ 是是否系安全带，这里用默认值，0.1，就是说90%都会系安全带； 

‘Female’是驾驶员或者乘客的性别是否为女性，这里用0.5默认值;

‘rear_seat'是指分析对象是不是坐在后排，这里用’0.07‘ 代替;

’passenger_role’是指分析对象是否为乘客还是司机，这里如果是在车辆左侧，则为’0.07‘，如果在车辆右侧，则为’1‘;

’model_year_2010’ 是指车辆是否2010年后的车，这里默认为‘1’。 

图2表示了一个系了安全带的40岁司机在delta-v为40km/h，在不同rPDOF的情况下的P（AIS3+） 情况，其中可以看到司机在+/- 90 度的时候受伤最严重。从左边撞过来司机受AIS3+的伤概率比从右边撞过来更高。

对于V2V的情况，分别对两辆车的左右两边计算P(AIS3+), 其中数值最大的是本次碰撞事故的P(MAIS3+)。

delta-V 和PDOF是根据Kudlich-Impact，模型来计算，该模型可以考虑车辆平面相撞的不同情况。车辆碰撞过程如下图所示：

使用一个简单的模型来推导纵向速度 𝑣 的位移 𝑑:

d=1-e-(v_x/k)

其中，参数 𝑘 的值为 27.4。选择参数 𝑘 的目的是为了使得重叠位置大致对应于真实生活中的碰撞情况。

 

碰撞平面的方向与通过两个交点的直线对齐（图中的虚线）。然后，通过碰撞点 p 进行平行平移，该点由两辆车重叠区域的重心表示（图中的实线）。在碰撞点处，放置了一个以切向-法向-纵向 (t-n-z) 的坐标系，其中原点位于碰撞点，并且 t 轴与碰撞平面平行。

 

从重心的速度 𝑣 （图1）计算出碰撞点 𝑣 在 t、n、z 坐标系中的速度，计算方法如下：

vp1t=vc1t+ω1z*n1,

vp1n=vc1n+ω1z*t1,

vp2t=vc2t+ω2z*n2,

vp2n=vc2n+ω2z*t2,

其中，vpit 和 vpin 分别是车辆 𝑖 的碰撞点在 t 轴和 n 轴上的速度。然后，车辆1和车辆2在点p处的速度被定义为：

vpt=vp1t-vp2t

vpn=vp1n-vp2n

为了简化切向（𝑇）和法向（𝑁）方向上的动量变化方程，引入了以下定义：

c1=1/m1+1/m2+n12/I1z+n22/I2z

c2=1/m1+1/m2+t12/I1z+t22/I2z

c3=t1*n1/I1z+t2*n2/I2z

T和N 的计算公式为：

T=((vpn*c3+vpt*c2)/(c32-c1*c2))*(1+ε)

N=((vpn*c1+vpt*c3)/(c32-c1*c2))*(1+ε)

其中 𝜀 是从 0 到 1 范围内的恢复系数，根据车辆的相对速度进行定义：

𝜀 =min (1,2.5/|v1-v2|)

车辆之间的摩擦系数被设置为 𝜇 = 0.8，因为在模型验证中它给出了最佳的结果。

如果 𝑇 ≤ 𝜇 ∙ 𝑁，则在碰撞过程中车辆耦合在一起。

如果 𝑇 > 𝜇 ∙ 𝑁，则车辆会相互滑动。则T和N 改用以下公式：

N=(vpn/(μ*c3+c2))*(1+ε)

T=μ*N

每辆车的动量变化 𝑃 如下：

P=m1,2*DV1,2=sqrt(T2+N2)

其中 𝐷𝑉₁ 和 𝐷𝑉₂ 是碰撞期间速度的变化（ΔV），𝑚₁ 和 𝑚₂ 分别是车辆1和2的质量。

那PDOF可以计算为：PDOFtnz=-atan(T/N)

由于 PDOF 值是在 t、n、z 坐标系中计算的，需要进行转换以在相应的车辆特定坐标系中显示它们。

 

根据碰撞运动模型和P(MAIS3+)的计算模型，不同碰撞角度的情况的结果示例如下：

Collision type and vehicle status

Collision illustration (left: before and after collision; right: n-t coordinate for the analysis)

Collision dynamic and mais3

Head on

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[8,0]

speed_v2=[-50,0]

r-PDOF1：0

r-PDOF2： 0

Delta_v1: 44.5

Delta_V2: 44.5

Mais3: 0.04

Mais_v: v1，v2

Right side from front

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[8,-5]

speed_v2=[-50,30]

r-PDOF1：51

r-PDOF2： 20

Delta_v1:14.4

Delta_V2: 14.4

Mais3: 0.004

Mais_v: v1

Right side from behind

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[-4,-8]

speed_v2=[60,70]

r-PDOF1：114

r-PDOF2： -16

Delta_v1: 41.5

Delta_V2: 41.5

Mais3: 0.18

Mais_v: v1

Rear end

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[-10,0]

speed_v2=[50,0]

r-PDOF1：-180

r-PDOF2： 0

Delta_v1: 14.5

Delta_V2: 14.5

Mais3: 0.003

Mais_v: v2

Left side from behind

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[-4,8]

speed_v2=[60,-70]

r-PDOF1：-104

r-PDOF2： 26

Delta_v1: 35.8

Delta_V2: 35.8

Mais3: 0.09

Mais_v: v1

Left side from the front

center_v1=[0,0]

speed_v1=[30,0]

center_v2=[8,5]

speed_v2=[-50,-30]

r-PDOF1：-51

r-PDOF2： -20

Delta_v1: 14.4

Delta_V2: 14.4

Mais3: 0.003

Mais_v: v1

Future work:

关于事故模型还需要的工作有：

针对所有的碰撞情况，增加ES1的判断模型

针对VRU和SV，针对小孩单独开发模型