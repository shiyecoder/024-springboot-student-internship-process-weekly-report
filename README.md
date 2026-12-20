# 大学生实习过程与周报管理系统

**项目编号** `024`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 024，大学生实习过程与周报管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向高校集中实习和自主实习过程管理，覆盖企业与岗位备案、学生申请、协议材料、周报、月度考核、异常上报、双导师评价和实习结项。不与招聘系统重复，重点是实习开始后的过程留痕。

#### 适用角色

- **学生**　提交实习申请、周报、变更、请假、异常和结项材料。
- **校内指导教师**　审核申请、批阅周报、记录走访和完成校内评价。
- **企业导师**　确认到岗、工作内容、考勤和企业评价。
- **实习管理员**　维护批次、企业库、导师、规则、风险企业和统计。

#### 核心功能

- **实习批次**　维护学期、院系、开始结束日期、周报截止时间、评分构成和必交材料。
- **企业库**　企业资质、地址、联系人、往年接收情况、学生评价和风险状态。
- **到岗确认**　企业导师或管理员确认实际到岗日、岗位和联系信息。
- **周报管理**　学生填写本周任务、学习收获、问题、下周计划和附件，教师批阅或退修。
- **变更管理**　更换企业、岗位、导师或中止实习需提交原因，经教师与管理员审批。
- **走访记录**　教师记录电话/现场走访、参与人、学生表现、企业意见和照片。
- **结项评价**　企业导师、校内教师分别评分，系统结合周报完成度计算总评。

周报与评价记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统把岗位计划拆成阶段里程碑，周报提交时检查任务、成果、问题、下周计划和附件是否覆盖当前里程碑，给出缺项提示和完成趋势。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **导师批阅页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **里程碑进度页**　单独呈现“周报里程碑完整度检查”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **实习档案**　待审核→待到岗→实习中→待结项→已完成，可转已中止。
- 变更生效前原档案仍有效，生效后保留变更前后信息。
- 周报、考勤、双导师评价或结项材料缺失时不得完成结项。

- **主流程**　实习备案→协议审核→过程周报→阶段检查→企业评价→学校归档。

#### 系统设计

**技术要求**

企业证明、保险、协议、周报附件、走访照片和结项报告使用上传组件。周报富文本限制字数与图片数，定时计算未交、退修和逾期。

#### 可演示的业务场景

**统计与验收**

统计实习行业、地区、岗位、周报及时率、企业评价、异常类型、变更率和成绩分布。验收覆盖企业备案、材料校验、周报退修、考勤确认、变更、异常处置、双导师评价和结项锁定。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/024/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 024」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
