<div align="center">

# ZhuaTech HIS · 知华医院运营协同平台

[简体中文](README.md) | [English](README.en.md)

面向门诊、住院、床位与护理协同的前后端分离社区源码项目

[官网](https://www.zhuatech.cn/) · [功能地图](#功能地图) · [快速启动](#快速启动) · [使用许可](#使用许可) · [定制咨询](#定制咨询)

</div>

> 版权所有 © 2026 上海如静知华信息科技有限公司。项目仅限个人非商业学习、研究与技术交流；商用、企业内部生产使用、SaaS、交付或二次开发服务均须取得书面授权。

## 试算单条修订对整批交接的影响

进入 /handover.html，载入脱敏数据并执行核对。可按编号或变化类型定位本期记录，再打开「修订试算」。本项目允许试算调整：床位编码、入床时间、腾床时间；原始编号不可改。

选择一条本期记录，调整字段后点击「预览影响」。核对会重算全部输入，列出本单与其他受影响编号，显示本次处理前后状态、判定依据、异常新增与恢复数量。此处的对照是本次编辑前后，不会改写已固定的基线。输入无效时原数据保持不变。继续修改会使预览失效。

可下载试算 CSV，留存变更前后值和受影响清单。勾选核对后才能应用到本期，并自动重算两期结果。直接点「撤销本次修订」恢复上一版，后续重新输入、重新核对、导入、清空或离开页面后不可撤销。全程只在本页内存处理，不回写源系统，不保存身份或审批签名。实现与用例：trialCorrection、test/handover.test.mjs。

## 床位占用时段冲突核查

在工作台打开「床位占用时段冲突核查」或访问部署后的 `/handover.html`。使用脱敏的床位占用行号和床位编码。按入床和腾床时间检查同床重叠，时间统一为院区本地时间。 先点击“载入示例”再“执行核对”，可复制输入格式，或导入最多 1 MiB、500 行的 UTF-8 JSON 数组。字段顺序不限：床位占用行号、床位编码、入床时间、腾床时间。可筛选异常并导出 CSV。

**床位冲突清单：** 同床重复占用按编号对列示，计算实际重叠分钟；首尾相接不计冲突。按编号及当前筛选导出本期数据，缺失记录不参与复算。任一端匹配即列出关联对，同一对仅一条。单次超过 10,000 对时拒绝导出，请缩小筛选范围。

**整改后复核：** 首次核对后点击「设为基线」，更新输入或导入同一范围的新批次，再执行核对。按床位占用行号匹配，区分转为异常、持续异常、已恢复、新增及本期缺失。两期均无异常时也会标明调整。缺失不代表已解决，需单独核实。可按编号、变化和本期异常联合筛选，CSV 仅导出筛选结果。基线只在当前页内存保留，移除基线可保留本期输入；清空两期或离开页面即清除。

本地浏览器只读工具，不自动读取后台数据、不回写、不代替审批。请使用经授权的脱敏数据；关闭前妥善保存报告。测试：`node --test test/handover.test.mjs`。

## 一眼了解项目

ZhuaTech HIS 是知华科技推出的医院运营协同系统社区源码版。首版以“运营态势—协同事项—移动执行—风险评估”为主线，把管理者的全局视角和一线人员的移动工作台放在同一套业务模型中。项目采用 Java 21、Spring Boot、Vue 3 与 MySQL，可作为前后端分离、权限控制、运营看板和移动适配的学习样例。

![HIS 管理端运营总览](docs/images/his-admin-dashboard.png)

<p align="center"><em>管理端：门诊、住院、床位和协同事项的统一运营视图</em></p>

![HIS 移动工作台](docs/images/his-mobile-workbench.png)

<p align="center"><em>用户端：面向运营人员与医务协同团队的移动工作台</em></p>

## 功能地图

| 使用角色 | 已实现能力 | 典型价值 |
| --- | --- | --- |
| 运营管理者 | 核心指标、流程进度、重点事项、健康度评估 | 快速发现资源与时效风险 |
| 医务协同人员 | 待办列表、优先级、责任团队、快捷工作入口 | 减少跨团队沟通遗漏 |
| 系统管理员 | 管理/操作员权限隔离、接口鉴权、数据初始化 | 提供可继续扩展的安全基线 |
| 移动用户 | 响应式 H5 工作台、事项查看、异常上报入口 | 支持院内移动协同场景 |

后端还提供运营风险评估接口，结合积压、延期、关键事项、容量利用率与数据完整度给出分级结果和行动建议。该结果仅用于软件学习演示，不构成医疗决策或诊疗建议。

## 新增：床位周转压力评估

住院运营端可输入出院床位、已完成清洁、隔离床位、预计入院人数、平均清洁时长和开放床位规模，得到可用床位、缺口、压力分数与 `READY / COORDINATE / SURGE` 状态，并生成保洁、入院中心和院感协同建议。

接口：`POST /api/admin/bed-turnover`。该规则仅用于软件学习演示，不构成医疗资源调度建议或临床决策。

## 技术结构

```text
zhuatech-his/
├── backend/       Spring Boot 4 / Java 21 / Spring Security / JPA
├── frontend/      Vue 3 / Vite / 响应式管理端与 H5
├── docs/          架构、接口与项目截图
├── compose.yaml   MySQL、后端、前端一键编排
└── LICENSE        知华科技个人非商业社区源码许可
```

## 快速启动

环境建议：JDK 21、Maven 3.9+、Node.js 22+、MySQL 8.4+；也可直接使用 Docker Compose。

```bash
cp .env.example .env
docker compose up --build
```

启动后访问 `http://localhost:8090`。本地演示管理账号为 `admin / admin123`，操作员账号为 `operator / operator123`。这些仅是开发默认值，任何联网或生产环境都必须通过环境变量替换，并增加企业级身份认证、审计与数据脱敏。

单独启动开发环境：

```bash
cd backend && mvn spring-boot:run
cd frontend && npm install && npm run dev
```

接口示例：

```bash
curl -u admin:admin123 http://localhost:8080/api/admin/dashboard
curl -u admin:admin123 -H 'Content-Type: application/json' \
  -d '{"backlog":18,"delayedItems":3,"criticalItems":1,"capacityUtilization":91,"dataCompleteness":86}' \
  http://localhost:8080/api/admin/risk-assessment
```

更多信息见 [接口说明](docs/API.md) 与 [架构说明](docs/ARCHITECTURE.md)。

## 使用许可

本项目采用 **ZhuaTech Community Source License 1.0（个人非商业版）**，不是 OSI 认可的开源许可证。

- 可以：个人学习、研究、技术交流、非商业修改。
- 不可以：企业内部生产使用、商业部署、SaaS、收费下载、外包交付、售卖、投标、品牌替换或任何直接/间接获利行为。
- 需要商业使用、生产部署或深度开发定制时，必须先取得上海如静知华信息科技有限公司书面授权。

详情以 [LICENSE](LICENSE) 为准。

## 定制咨询

知华科技（上海如静知华信息科技有限公司）提供企业数字化、软件项目外包、系统集成、私有化部署和深度定制服务。

- 官方网站：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)
- 商业授权与深度定制：可通过官网联系，也可扫描下方任一微信二维码咨询。

<p align="center">
  <img src="docs/images/zhuatech-wechat-consulting.png" alt="知华科技微信咨询二维码一" width="260" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/zhuatech-wechat-consulting-2.png" alt="知华科技微信咨询二维码二" width="260" />
</p>

## 安全与贡献

本仓库不包含真实患者数据、真实医疗接口凭据或生产配置。请勿提交个人健康信息、访问令牌、私钥或真实业务数据。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告；参与开发前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

关键词：知华科技 HIS、医院信息系统、医院运营管理、医疗协同平台、Java 医院系统、Spring Boot HIS、Vue 医疗管理系统、上海软件定制开发。

## 门诊候诊压力预测

新增 `POST /api/his/insights/outpatient-queue`，结合候诊人数、医生数、服务时长、短时到达和危急患者预测队列与等待时间，输出 `NORMAL`、`REBALANCE` 或 `SURGE`。

## 企业级患者出院准备

新增 `POST /api/enterprise/his/patient-discharge-readiness`，覆盖医师批准、用药、随访、危急结果、宣教、结算和床位周转，返回 `DISCHARGE / COORDINATE / BLOCKED`。详见 [出院准备说明](docs/ENTERPRISE_DISCHARGE_READINESS.md)。
