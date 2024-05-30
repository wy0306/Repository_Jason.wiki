The position

Position - Systems Safety Engineer

Main responsibility

A leading role in ensuring the Autonomous Driving System is able to preserve key functionality and continue meeting safety goals in the presence of faults, failures and functional limitations

Collaborate with software teams to identify potential hazards and insufficiencies, specify countermeasures and ensure the AutoX Driver is able to achieve safety goals.

Define and develop test, verification, and validation plans for complex software product capabilities to ensure overall system safety. 

Provide safety readiness report for leadership team to assess the overall safety risk.

Useful info/reference

Office Team Folder

https://office.autox.clu/Products/Files/#12108

Safety Case overview [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50199)

Public info

Aurora’s safety case framework [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50151) 

Exploring the Relationship Between_ Positive Risk Balance_ and_ Absence of [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50166&action=view)

Waymo-Safety-Methodologies-and-Readiness-Determinations 2020 [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50161&action=view)

Waymo Safety Case Approach 2023 [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50159&action=view)

AVSC_Best_Practices_12_2023. (Useful when doing HARA for ops related work)

AVSC-I-04-2023-Best-Pactice-for-Teleoperations [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=172789&action=view) 

缺少及时进入MRC的功能和分析

Teleguidance功能已有、提醒已有；

即时接入功能     在开发；

操作员培训手册 待完善

AVSC00003202006-AVSC Best Practice for Passenger-Initiated Emergency Trip Interruption [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=134500&action=view)

乘客要求停车。这一部分公司的软件尚未充分考虑，后续成为TO-DO。

AVSC00005202012-Best Practice for First Responder Interactions with Fleet-Managed  Automated Driving System-Dedicated Vehicles (ADS-DVs) [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=134498&action=view)

这一部分公司有一个RADS救援系统，但我不熟悉。相关的信息沟通和功能设计量很大。

First Responder指的是交警、火警、急救车，而非公司的运营应急响应队伍；

直接接触方式有 防止车辆移动、进入车内、下电、移出路面；

间接接触方式：与ADC沟通信息（手势、语言、哨、闪灯等，可能需要远程运营专员）、接近ADC。

用例(Table4)：事故响应、封锁现场、指挥交通、拦车检查、清理违章停车、锁止车辆并解救伤员、维护保养；

开发项目：First Responder Interaction Plan 

Waymo文档 Emergency response guide and law enforcement interaction protocol；Cruise也有一份，写的复杂。

Others good to read later.

Standard_paper_books/Safety

ISO21448 [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50131&action=view)

SAE J3187-2022 System Theoretic Process Analysis (STPA) Recommended Practices for Evaluations of Automotive Related Safety-Criti [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=95199&action=view)

UL4600 - 2023 [link](https://office.autox.clu/Products/Files/DocEditor.aspx?fileid=50144&action=view) (Good to get an idea about what’s needed. No detailed reading at the moment)

Wiki collection

https://wiki.autox.clu/doc/system-safety-eIIYJmAYTQ

Handover doc https://wiki.autox.clu/doc/systems-safety-hand-over-S4iTOjcSAh

OpenProject

1.2 UL4600 - https://project.autox.clu/projects/ul4600/ 

Autonomy Reequirements - https://project.autox.clu/projects/requirements/

Autonomy V&V - https://project.autox.clu/projects/v-and-v/

Autonomy Tasks - https://project.autox.clu/projects/5-autonomy-tasks/

Meetings

北京时间每周五早上9-10点，SysEng 与李博例会，可以从2月份开始参加

Ramp up project

From handover doc

2.1 Hazard and Risk Analysis (HARA) for the Behavioral Layers [P0]

Relation to safety case: Section 1.2 HARA for the behavioral layer by systematic analysis 

Goal: Identify a sufficiently exhaustive list of hazards and risk scenarios for the behavioral and operational layers by using STPA. 

Status: 

completed the 3 of 4 steps of STPA for the behavioral layer under nominal condition, including loss/hazard definition, system architecture, unsafe control action identification. 对应文档: https://wiki.autox.clu/doc/system-safety-analysis-QBbXJE1vWu

Next steps:

derive the safety requirements corresponding to the hazards or unsafe control actions. @Ziqi ZhuZiqi Zhu 

continue the 4th step to identify the loss scenario in our ODD. QA team (Chengyu Liu)

track the derived safety requirements and conduct validation of identified scenarios in LSL and CAT. @Ziqi ZhuZiqi Zhu  QA team (Chengyu Liu)

Tasks:

Review first 3 steps of the STPA, [https://wiki.autox.clu/doc/system-safety-analysis-QBbXJE1vW](https://wiki.autox.clu/doc/system-safety-analysis-QBbXJE1vWu)

Update the step 3 deliverables if needed by 2/15 3/1

Continue step 4 for Loss events by 4/30, including some latency related analysis [DELAY]

For the loss events, identify safety requirements or needs with Ziqi by 5/15 [DELAY]

Draft the safety requirements by 5/30 [DELAY]

Correction: The above three items completed for Routing→Planning by 6/15

Estimation: The above three items completed for Planning→Control by 7/30

Estimation: The above three items completed for Planning→Canbus by 8/15

Estimation: Finish first round of STPA for AI in Q3

Continue the REQ approval with stakeholders starting 6/1

Establish the test scenario for the safety requirements starting 6/1

Establish the V&V in LSL and/or CAT in Q3

Start the operation HARA analysis in Q3 and finish first round in in 2024

2.3 On road test logsim of disengagement for hazard identification [P0]

Tasks

Q2-Q3

develop the hazard mitigation and MR track pipeline @Ziqi ZhuZiqi Zhu  QA team (Chengyu Liu; Juntao Pan)

Qing: collect a set of scenarios and logsim to check if the hazard has been mitigated or addressed. 

Longterm goal

2024

PnC HARA，including latency impact analysis

Preliminary safety requirements from AI architecture HARA

V&V framework for HARA

Operation in service HARA analysis for Next Gen operations.

UL4600 for operation and software requirements

2025

Hazard analysis contribution to final risk assessment

Fault management report in driverless readiness review

2nd round of software HARA with deep dive in critical AI modules

UL4600 overall