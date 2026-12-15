# 基于SpringBoot+Vue的校企合作实习管理与过程考核系统

**项目编号** `NEW-015`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-015，基于SpringBoot+Vue的校企合作实习管理与过程考核系统」。具体材料以回复为准。

## 项目简介

以三方协议为起点，管理岗位发布、学生投递、企业录用、在岗打卡、周报批阅、企业评价与学分认定，让实习过程可监控、材料可归档。

学生外出实习后，学校很难掌握真实在岗情况。周报靠 QQ 传、企业评价靠纸质表，实习结束算学分时材料东拼西凑，三方协议也常缺失。

#### 适用角色

- **学生**　投递岗位、签订协议、每日打卡、提交周报。
- **企业导师**　发布岗位、录用、批阅周报、期末评价。
- **校内指导教师**　审核协议、批阅周报、走访记录、学分认定。
- **院系管理员**　企业库、实习计划、统计报表。

#### 核心功能

**岗位与协议**

- **岗位发布**　企业填写岗位、人数、要求与补贴。
- **投递与录用**　学生投递，企业筛选并录用。
- **三方协议**　在线生成协议，三方电子确认。

**过程管理**

- **定位打卡**　每日一次，超距标记异常。
- **周报提交**　每周一份，逾期提醒。
- **走访记录**　校内教师实地走访留痕。

**考核与归档**

- **双导师评分**　企业 60% + 校内 40% 加权。
- **材料归档**　协议、周报、评价一键打包。

#### 业务流程与规则

**核心业务流程**

院系发布实习计划与学分要求，企业入驻并发布岗位。学生投递简历，企业筛选录用，生成三方协议。学生、企业、学校三方在线确认协议。实习期间每日打卡（定位），每周提交周报。企业导师与校内教师分别批阅周报并打分。实习结束企业评价 + 校内答辩，认定学分并归档。

**关键业务规则**

三方协议未全部签署，实习不计入有效时长。打卡距离企业超过 500 米标记异常，需说明。周报缺交 2 次以上，实习成绩降一档。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **合作企业**　相关记录包括企业名称、行业、联系人、电话、地址、是否通过资质审核。
- **实习岗位**　相关记录包括企业、岗位名称、招聘人数、岗位要求、实习补贴、开始日期、招聘中、已关闭。
- **实习记录**　相关记录包括学生、岗位、企业、企业导师、校内教师、开始、结束。
- **在岗打卡**　相关记录包括实习、日期、打卡时间、定位坐标、距企业距离、是否有效。
- **周报**　相关记录包括实习、第几周、工作内容、收获与问题、提交时间、企业导师评分、校内教师评分。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用合作企业、实习岗位、实习记录定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-015/10.jpg)

### 功能要点

- 岗位与协议

- 过程管理

- 考核与归档

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-015」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
