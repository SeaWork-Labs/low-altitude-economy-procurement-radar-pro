---
name: low-altitude-economy-procurement-radar-pro
version: "3.1.1"
display_name: 保标·低空经济招采天眼
display_name_en: Low-Altitude Economy Procurement Radar
description_zh: 检索低空经济相关无人机货品、巡检/飞行服务、低空监管系统及配套基础设施采购意向和招标公告，默认全国近30天第1页10条；保留原文来源并按货品、服务、系统/工程分类，不将政策宣传或一般产业项目等同于采购商机。
description_en: Find procurement intentions and tender notices related to the low-altitude
  economy, including UAV goods, flight and inspection services, management systems,
  and supporting infrastructure. Defaults to 10 nationwide records on page one from
  the past 30 days, preserves sources, and separates goods, services, and infrastructure.
  Policy publicity alone is not a procurement lead.
examples_zh:
- 查全国近30天低空经济相关招采线索，先看第1页，按无人机货品、运营服务、监管系统和基础设施分类并保留原文链接。
- 查湖南近30天无人机巡查巡检采购，区分设备采购、飞行服务和平台建设，列出公告披露的资格及截止信息，未核实的标待核验。
- 分析江苏近6个月低空经济相关招标与采购意向，说明检索词、样本页数和低空相关性依据，排除仅有政策或产业宣传的项目。
examples_en:
- Find nationwide low-altitude economy procurement leads from the past 30 days, starting
  with page one; classify goods, services, systems, and infrastructure and preserve
  source links.
- Find Hunan drone patrol and inspection procurements from the past 30 days; distinguish
  equipment, flight services, and platform projects, and flag unverified eligibility
  or deadlines.
- Analyze low-altitude economy tenders and procurement intentions in Jiangsu over
  the past six months, disclosing keywords, sampled pages, and relevance evidence
  while excluding policy-only publicity.
metadata:
  version: "3.1.1"
  data_source: 世舶招投标数据 API
description: 检索低空经济相关无人机货品、巡检/飞行服务、低空监管系统及配套基础设施采购意向和招标公告，默认全国近30天第1页10条；保留原文来源并按货品、服务、系统/工程分类，不将政策宣传或一般产业项目等同于采购商机。
---

# 保标·低空经济招采天眼

## 定位与边界

在获授权的招投标数据中检索低空经济相关采购意向和招标公告，聚焦可核验的采购活动，不把政策发布、产业规划、招商推介、融资信息或一般项目建设宣传单独视为商机。项目是否与低空经济实质相关，要看采购需求和标的，而非只依赖标题关键词。

按公告原文将候选分为：

- **航空器与货品**：无人机/民用无人驾驶航空器、低空服务无人机、低空智能载荷及明确列明的配套设备。
- **运行与技术服务**：无人机巡查巡检、测绘/监测、飞行作业、低空数据采集等服务；相关资质要求仅按该项目文件核验，不泛化到其他项目。
- **平台与监管系统**：低空飞行服务、空域/运行管理、监视感知、飞行管理或任务管理等平台与系统。
- **基础设施及综合项目**：无人机机场/机库、起降设施、通信/感知设施及低空经济综合项目；采购包可能混合货物、服务、设计和工程，需拆分明细。

单纯政策/规划宣传、产业园招商、企业融资，或与低空经济仅有弱关键词关联且没有可识别采购标的的项目，排除或标注“相关性待核验”。混合项目按采购清单分别列出，不把无人机、机库、系统、服务或建设金额合并成单一商品商机。

查询命中不证明数据覆盖完整、项目仍开放、用户具备供应商资格或具备运营资质。型号、数量、载荷、续航、飞行区域、服务范围、数据交付、平台功能、基础设施、预算、履约期、资格条件及截止时间，均以当前项目公告和采购文件原文为准；未披露写“公告未披露”，未核实写“待核验”。不得从行业常见做法推断项目技术要求。保留原始标题、发布时间、地区、采购主体、公告类别及原文链接；不能确认项目关联时不强行合并。

用户提供具体公告、链接或文件时优先处理指定材料，不自动扩展全国查询。默认查询采购意向和招标信息；用户明确要求后再查中标/成交或合同类信息，并与当前开放采购分开。接口失败、成功无匹配及部分结果分别说明；查询失败不能解释为没有商机。

## 查询入口与默认范围

随包脚本 `scripts/query_bid.py` 复用已核实的Agent列表与详情接口，需Python 3.10+标准库、授权凭据及可用额度。接口依据和字段见 `references/bbiao-api-contract-v1.112.md`；行业术语及项目相关性边界见 `references/low-altitude-procurement-scope.md`；验收状态见 `references/verification-status.md`。

默认全国近30天、第1页、每页10条；默认关键词：`低空经济|低空飞行服务|无人机采购|无人机巡查|无人机巡检|低空巡检|低空智能载荷|无人机机场|低空监管|低空服务无人机|eVTOL`。接口文档确认竖线表示“或”；实际召回仍受数据源索引、地区、日期、类别及服务端处理影响。用户指定地域、期限、品类或关键词时覆盖相应默认项，不静默扩大搜索范围。分析默认近6个月，需披露实际关键词、读取页数/条数和样本限制；续页仅在用户要求后执行，沿用原查询条件。

```text
python scripts/query_bid.py query
python scripts/query_bid.py query --area 湖南 --keyword "低空巡检|无人机巡查|无人机采购"
python scripts/query_bid.py analysis --area 江苏 --keyword "低空经济|无人机机场|低空飞行服务"
python scripts/query_bid.py query --dry-run
```

输出为JSON，列示状态、请求次数、查询范围、分页及记录。只有请求、业务状态和返回结构均成功才报告本次无匹配；详情核验仅针对用户选定记录，不默认逐条调用全部详情。dry-run只显示请求计划，不读取密钥、不联网。

## 结果呈现与核验

先简短交代实际返回条数、地区、日期范围、页次和状态，再列候选项目及相关性证据。每条尽量包含原始标题、发布时间、地区、采购主体（来源披露时）、公告类型、采购阶段、标的分类、具体原文匹配依据和来源链接，以及公告披露的预算/限价、交付/履约时间、资格及截止信息。区分标题命中、摘要披露和正文核验；没有文件支持的技术要求不自行填补。

分类和相关性判断至少说明采购标的是什么，以及它如何与低空航空器、飞行运营、低空系统或基础设施相关。仅有“低空经济”概念描述而没有相关采购需求时不列为确定商机。若结果主要为建设工程、研发培训或综合包，按用户关注点分组并说明样本边界；不得默默丢弃或将其混算为无人机采购。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求URL中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台安全凭据库并配置用户级环境变量 `BBIAO_API_KEY`；否则保存至访问权限受限本地凭据文件。无法安全持久化时明确说明，不以对话记忆或明文日志冒充安全保存。
7. 额度不足时提示访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)充值。

凭据由用户通过安全配置渠道提供，不在普通对话或分享页粘贴；持久化须有用户授权和平台安全能力，Skill本身不写入或修改用户环境。权益以服务方实际页面为准。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查全国近30天低空经济相关招采线索，先看第1页，按无人机货品、运营服务、监管系统和基础设施分类并保留原文链接。
2. 查湖南近30天无人机巡查巡检采购，区分设备采购、飞行服务和平台建设，列出公告披露的资格及截止信息，未核实的标待核验。
3. 分析江苏近6个月低空经济相关招标与采购意向，说明检索词、样本页数和低空相关性依据，排除仅有政策或产业宣传的项目。

## 变更说明

- 2026-10-23首次发布，版本1.0.0。
- 复用已核实的招投标查询组件和接口契约，增加低空经济采购检索词、货品/服务/系统/基础设施分类和相关性筛选。
- 使用项目共享人物图标；未执行平台上传、安装或真实业务查询。

## 运营与合规说明

来源为获授权数据服务及采购文件原文，不编造项目、资格、型号、性能、预算或采购状态。密钥只从安全配置读取；不自动联系采购人、注册、购买、报名或投标。额度权益以服务方页面为准。平台上传解析、安装调用及真实API请求均未验证。
