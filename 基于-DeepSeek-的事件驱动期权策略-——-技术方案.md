# 一、项目背景

在金融市场中，重大突发事件（如黑天鹅、灰犀牛）往往会引发剧烈波动，而期权作为高杠杆工具，其收益弹性极高，涨跌幅常远超标的股票，收益可达 20～30 倍，是极具吸引力的交易工具。

典型案例：

* 2020/1/23 武汉封城：疫情引发 A 股普跌，认沽期权暴涨，部分期权涨幅超 20 倍。

* 2024/9/24 新政落地：A 股大幅上涨，部分认购期权最高暴涨超 20 倍。

* 2025/4/3 美国关税升级：A 股开盘急跌，部分认沽期权暴涨超 20 倍。

* * 4/3: 特朗普的关税政策是当日发起，当天股价上涨0.15%

* * 4/4-5: 中国假期，美股连续两日暴跌5%+

* * 4/7: A股出现2800+股票跌停，上涨下跌5.5%
* * ![image](https://github.com/user-attachments/assets/578d5484-44c1-4090-b57d-eab888443553)
* * ![image](https://github.com/user-attachments/assets/547cdb88-7be6-4e9d-a336-65990cc02c2e)



然而，期权策略在提供高收益潜力的同时，也伴随着显著的回撤风险，尤其在判断失误、信号错误或市场情绪反转时更为明显。因此，如何在保持收益的同时降低波动与回撤，是策略设计的关键难题。
![image](https://github.com/user-attachments/assets/12e26722-48d8-4d60-9381-2227d1748775)
* 人工难以稳定追踪与识别事件；
* 市场反应窗口极短；
* 情绪干扰、误判导致策略失效。
* 高回撤风险

本方案通过构建“国债ETF + 期权策略” 的组合模型，引入稳健收益的低波动资产作为“风险锚”，从资产配置层面控制整体波动率。

# 二、技术方案概述

本系统基于 DeepSeek 大语言模型，结合量化交易逻辑，构建全自动化的事件驱动型期权策略系统，形成闭环：

新闻 → 事件识别 → 信号生成 → 自动交易 → 回测验证 → 投资组合控制

在交易逻辑基础之上，系统加入了资产配置策略：

90% 资金配置于中长期国债ETF，实现稳健收益、降低组合波动；

10% 资金用于事件驱动型期权交易，捕捉重大事件释放出的超额收益机会；

这一组合比例，来源于凯利公式的最优投注策略：

胜率 = 38%

盈亏比 = 4.2

凯利公式：f* = (bp - q)/b = (4.2 × 0.38 - 0.62)/4.2 ≈ 10%

# 三、核心模块设计

1️⃣ 爬虫模块

数据源：新浪财经头条

技术栈：Python (requests, BeautifulSoup, lxml)

存储：SQLite

更新频率：每分钟

2️⃣ 事件分析模块

接口：DeepSeek API

输入：新闻标题 + 摘要 + 全文

打分维度：

重要性（importance）

正负面判断（sentiment）

涉及范围（scope）

突发性（urgency）

连锁反应（impact）

模型置信度（confidence）

返回格式：JSON

方向映射：

正面 → 认购期权

负面 → 认沽期权

仓位管理：

单笔 ≤ 总资金 5%

最大并发仓位：3 笔

3️⃣ 信号决策模块

根据 DeepSeek 打分生成方向性、仓位、目标合约、挂单策略

风控：止盈、止损、仓位控制

4️⃣ 交易执行模块

平台：PythonGo

接口：申万宏源券商交易 API

功能：实时行情订阅、委托下单、撤单、仓位监控、止盈止损

# 四、历史回撤设计

历史新闻：新浪财经历史库

历史期权数据：Tushare（合约信息）、AkShare（K线/分钟线）

回撤流程：按历史时间线滚动加载新闻 → 调用 DeepSeek 打分 → 生成模拟信号 → 以当日开盘价挂单，收盘平仓或触发止盈止损

投资组合结构：债券基金100万 + 12万期权

总收益：60.6%，约年化收益率9.14%

最大回撤：2.82%

![image](https://github.com/user-attachments/assets/4fb7a41d-00c9-43f5-91d7-0ed066e76957)


# 五、技术架构
![image](https://github.com/user-attachments/assets/53858488-0c91-4cf9-81fd-3ce4707a176d)

编程语言：Python

数据存储：SQLite

模型对接：DeepSeek API（RESTful）

交易框架：PythonGo

# 六、性能与稳定性

实时新闻处理延迟 < 5 秒

DeepSeek API 响应 ~500 ms

下单延迟 < 100 ms（券商侧）

模块化、Docker 容器化部署

# 七、未来优化方向

引入多新闻源：微博热搜、知乎、X（推特）

多模态输入：图像、社交舆情

微调 DeepSeek，强化金融推理

多市场扩展：A 股、美股、港股、商品期权

To B：信号订阅 API / SaaS 平台

# 八、实盘验证

2025/5/12: DeepSeek API打分做多，购入50ETF虚一期权，单笔盈利30%，整体盈利0.3%

2025/5/20: DeepSeek API打分做多，购入300ETF虚一期权，盈利28%，整体盈利0.28%

# 九、风险管理体系

为了确保策略长期稳定运行，风险管理体系从事前控制、实时监控、事后归因三方面展开，并特别引入凯利公式进行资金分配管理，有效平衡收益与回撤。

✅ 事前控制：

新闻可信度验证机制

资金比例控制：

总策略资金中，90%配置国债ETF

10%资金投入事件驱动型期权策略（基于凯利公式：胜率38%，盈亏比4.2）

凯利公式验证投入比例合理性，得出最优投资比例 ≈ 10%

单笔仓位限制：≤总资金5%

最大并发仓位限制：最多3笔

每日最大亏损限制：若亏损超1.5%，暂停交易

🔄 实时监控：

实时行情监控、止盈止损

动态仓位调整与信号实时刷新

📊 事后归因分析：

每笔交易信号与模型评分记录
<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#FFFFFF;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:bottom;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	white-space:normal;}
.et3
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:none;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et4
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:.5pt solid #FFFFFF;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et5
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et6
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et7
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
.et8
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

date | open | close | pct_change | title | score
-- | -- | -- | -- | -- | --
2020-01-23 | 4.081 | 3.996 | -2.98616169 | 武汉机场火车站离汉通道关闭 | -86.25
2020-02-03 | 3.73 | 3.659 | -8.433433433 | 中央：所有紧缺物资实行国家统一调度 | 77.5
2020-02-04 | 3.65 | 3.77 | 3.033615742 | 中央政治局：研究下一步疫情防控工作 | 0
2020-02-06 | 3.823 | 3.897 | 2.364066194 | 习近平：要完善疫情防控相关立法 | 65
2020-02-17 | 3.986 | 4.064 | 2.187578577 | WHO:国际专家已抵达北京并与中方会晤 | 0
2020-02-20 | 4.055 | 4.131 | 2.252475248 | 发改委：复工复产取得积极进展 | 71.25
2020-02-28 | 4.01 | 3.933 | -3.389830508 | 央行表态：对达标银行择机定向降准 | 71.25
2020-03-02 | 3.948 | 4.076 | 3.635901348 | 七省市推出25万亿重点项目投资计划 | 71.25
2020-03-05 | 4.151 | 4.2 | 2.389078498 | 习近平:经济社会发展早日全面步入正轨 | 81.25
2020-03-09 | 4.068 | 3.99 | -3.178840087 | 史诗级崩盘 国际油价开盘暴跌30% | -86.25
2020-03-10 | 3.992 | 4.078 | 2.205513784 | 美股史上第2次跌熔断 油价恐慌袭击市场 | -86.25
2020-03-16 | 3.885 | 3.726 | -4.19130882 | 央行今日定向降准 释放长期资金5500亿 | 82.5
2020-03-23 | 3.54 | 3.526 | -3.23819978 | 多部门发声：目前断定金融危机为时尚早 | 71.25
2020-03-24 | 3.589 | 3.611 | 2.410663642 | 中央:部署外防输入内防反弹措施 | 0
2020-03-25 | 3.693 | 3.706 | 2.63085018 | 国常会:推动制造业流通业积极有序复工 | 65
2020-04-07 | 3.76 | 3.78 | 2.245063565 | 再迎4000亿活水 高频降准剑指降成本 | 77.5
2020-05-22 | 3.898 | 3.815 | -2.204562933 | 直播:十三届全国人大三次会议开幕会 | 0
2020-06-01 | 3.898 | 3.968 | 2.638385929 | 习近平：全面建成小康社会补短板问题 | 0
2020-07-01 | 4.187 | 4.272 | 2.249880326 | 习近平主持中央深改委第十四次会议 | 81.25
2020-07-02 | 4.27 | 4.37 | 2.294007491 | 保障中小企业款项支付条例草案通过 | 55
2020-07-06 | 4.527 | 4.784 | 7.336773615 | 专家预计二季度GDP增幅大概率转正 | 71.25
2020-07-13 | 4.782 | 4.885 | 2.089864159 | 习近平对做好防汛救灾作出重要指示 | 0
2020-07-16 | 4.79 | 4.556 | -4.765886288 | 华为在英遭封杀 | -71.25
2020-07-20 | 4.647 | 4.727 | 2.649294245 | 今起北京应急响应级别调至三级 | 55
2020-07-24 | 4.726 | 4.554 | -4.44817457 | 李克强：各级政府要坚决过紧日子 | 0
2020-07-29 | 4.605 | 4.749 | 2.85899935 | 31省份经济半年报：中西部地区亮眼 | 55
2020-08-17 | 4.798 | 4.877 | 2.071996651 | 中央和国家机关工委 带头制止餐饮浪费 | 0
2020-08-28 | 4.793 | 4.917 | 2.458845593 | 国务院批复首都功能核心区规划 | 0
2020-09-07 | 4.82 | 4.732 | -2.008697453 | 习近平:共同促进全球服务贸易发展繁荣 | 65
2020-09-09 | 4.7 | 4.645 | -2.333894029 | 2020年全国消费促进月活动在京启动 | 55
2020-09-18 | 4.695 | 4.811 | 2.579957356 | 国常会:为民企发展创造公平竞争环境 | 61.25
2020-10-09 | 4.721 | 4.739 | 2.001721911 | “黄金周”旅游热、消费旺、市场暖 | 55
2020-10-12 | 4.765 | 4.887 | 3.123021735 | 深圳建设社会主义先行示范区方案印发 | 71.25
2020-12-01 | 5.027 | 5.142 | 2.206320811 | 易纲：货币政策以币值稳定为首要目标 | 0
2020-12-31 | 5.188 | 5.287 | 2.105059869 | 中欧投资协定谈判完成 | 71.25
2021-01-07 | 5.49 | 5.599 | 2.13425757 | 新一轮农村改革 宅基地制度改革将突破 | 0
2021-01-12 | 5.496 | 5.668 | 2.90486565 | 2020年CPI上涨2.5% | 0
2021-01-26 | 5.607 | 5.511 | -2.131060202 | 习近平:多边主义要守正出新面向未来 | 0
2021-01-28 | 5.46 | 5.385 | -2.463321862 | 刘鹤主持召开国企改革领导小组会议 | 0
2021-02-09 | 5.575 | 5.692 | 2.484695715 | 重磅！2020十大经济年度人物揭晓 | 0
2021-02-10 | 5.706 | 5.807 | 2.02037948 | 习近平：愿同中东欧国家开展疫苗合作 | 55
2021-02-22 | 5.785 | 5.589 | -3.571428571 | 中央一号文件发布 | 71.25
2021-02-24 | 5.588 | 5.427 | -2.637244349 | 央企混改按下快进键 | 68.75
2021-02-26 | 5.389 | 5.329 | -2.719970792 | 国家乡村振兴局亮相 | 0
2021-03-04 | 5.4 | 5.287 | -3.061972864 | 推动"十四五"时期高质量发展 | 0
2021-03-08 | 5.3 | 5.08 | -3.53209267 | 未来五年数字中国建设路线图出炉 | 71.25
2021-03-11 | 5.024 | 5.129 | 2.58 | 国企混改重组将迎深层次突破 | 71.25
2021-03-19 | 5.072 | 4.997 | -2.706386293 | 聚焦中美高层战略对话 | 0
2021-03-26 | 4.95 | 5.033 | 2.109961453 | 央行强调信贷结构优化 | 0
2021-04-19 | 4.959 | 5.089 | 2.538787024 | 博鳌报告：亚洲经济增速有望超6.5% | 55
2021-05-14 | 5.02 | 5.127 | 2.519496101 | 节能形势严峻 | -68.75
2021-05-25 | 5.163 | 5.327 | 3.176447802 | 五部门约谈大宗商品企业 | -67.5
2021-07-02 | 5.22 | 5.113 | -2.683669585 | 习近平宣告中华大地全面建成小康社会 | 81.25
2021-07-26 | 5.137 | 4.982 | -3.393445802 | 教育双减政策落地 | -77.5
2021-07-27 | 4.979 | 4.809 | -3.472501004 | 王毅明确中方对中美关系的三条底线 | 0
2021-08-02 | 4.856 | 4.993 | 2.483579639 | 央行划重点: | 0
2021-08-17 | 5.01 | 4.904 | -2.232854864 | 央行缩量续作MLF | 0
2022-01-19 | 4.815 | 4.78 | -2.069248105 | 央行:货币政策的工具箱要开得再大一些 | 80
2022-01-25 | 4.762 | 4.68 | -2.214793147 | “十四五”节能减排综合工作方案出炉 | 61.25
2022-03-07 | 4.459 | 4.346 | -3.293279929 | 习近平：粮食安全是“国之大者” | 0
2022-03-14 | 4.25 | 4.172 | -3.246753247 | 15分钟出结果 新冠抗原自测最低7.9元? | 0
2022-03-15 | 4.135 | 3.973 | -4.769894535 | 杨洁篪同沙利文在罗马举行会晤 | 0
2022-03-16 | 4.035 | 4.146 | 4.354392147 | 一文读懂 | -65
2022-03-17 | 4.223 | 4.23 | 2.026049204 | 刘鹤主持国务院金融委会议研究当前形势 | 82.5
2022-03-30 | 4.154 | 4.249 | 2.981095492 | 中办国办发文:严格执行强制退市制度 | 0
2022-04-11 | 4.205 | 4.101 | -3.118355776 | 重磅文件发布 加快建设全国统一大市场 | 71.25
2022-04-25 | 3.945 | 3.813 | -4.81777334 | 23个省份一季度GDP实现正增长 | 0
2022-04-27 | 3.771 | 3.889 | 2.802008988 | 中央财经委：全面加强基础设施建设 | 81.25
2022-04-29 | 3.929 | 4.015 | 2.554278416 | 央行设2000亿再贷款 | 71.25
2022-05-06 | 3.925 | 3.903 | -2.425 | 国常会：部署进一步纾困中小微企业 | 71.25
2022-05-20 | 4.02 | 4.079 | 2.102628285 | 新能源车第三轮涨价潮 大众蔚来等涨价 | 0
2022-05-24 | 4.046 | 3.965 | -2.026192241 | 房贷利率全面下调！一线城市完成调降 | 65
2022-06-06 | 4.092 | 4.176 | 2.002931119 | 端午消费成绩单来了 恢复情况较好 | 56.25
2022-08-11 | 4.183 | 4.254 | 2.112337974 | 央行释放新信号 | 0
2022-09-16 | 4.077 | 4 | -2.200488998 | 时隔2年多离岸人民币汇率再"破7" | -77.5
2022-10-10 | 3.867 | 3.789 | -2.042399173 | PSL被重新激活 加大重点领域融资支持 | 67.5
2022-10-14 | 3.852 | 3.903 | 2.306684142 | 全国多地下调首套房公积金贷款利率 | 68.75
2022-10-24 | 3.799 | 3.704 | -2.577590742 | 首套房贷利率或将集中进入“3”时代 | 63.75
2022-10-28 | 3.677 | 3.604 | -2.330623306 | 国常会:促进消费恢复成为经济主拉动力 | 71.25
2022-11-01 | 3.585 | 3.703 | 3.870967742 | 央企专业化整合提速 国资委透露路线图 | 0
2022-11-04 | 3.705 | 3.834 | 3.425950904 | 我国进口贸易促进创新示范区增至43个 | 55
2022-11-11 | 3.842 | 3.848 | 2.613333333 | 金融数据出炉 | 71.25
2022-11-29 | 3.814 | 3.908 | 3.05907173 | 楼市“第三支箭”来了 证监会已发出 | 82.5
2023-02-20 | 4.034 | 4.134 | 2.606105733 | 全面注册制正式实施 | 0
2023-07-25 | 3.92 | 3.985 | 2.89181513 | 中央政治局定调 活跃资本市场 提振信心 | 81.25
2023-07-28 | 3.953 | 4.068 | 2.416918429 | [视频]李强在上海市调研自贸试验区建设 | 65
2023-08-11 | 4.045 | 3.95 | -2.348578492 | AI大模型论坛 吴晓求、胡锡进等齐聚 | 55
2023-09-22 | 3.736 | 3.817 | 2.004275788 | 广州放宽购房"第一枪" 京沪深会跟进吗 | 67.5
2023-10-19 | 3.66 | 3.6 | -2.09409845 | 上海楼市公积金也“认房不认贷”！ | 55
2023-12-28 | 3.401 | 3.489 | 2.466960352 | 监管再发强音！证监会"严打"这类行为 | -77.5
2024-01-17 | 3.357 | 3.292 | -2.227502228 | 习近平重要讲话深刻阐释金融强国内涵 | 81.25
2024-01-22 | 3.265 | 3.206 | -2.106870229 | A股破前低 | 0
2024-02-06 | 3.185 | 3.311 | 3.210723192 | 证监会重拳打击 严惩操纵市场恶意做空 | 82.5
2024-04-15 | 3.466 | 3.539 | 2.106174264 | 新“国九条”引领资本市场高质量发展 | 81.25
2024-07-31 | 3.431 | 3.508 | 2.244243661 | 十大机构解读中央政治局会议！ | 81.25
2024-09-24 | 3.314 | 3.427 | 4.386232105 | 聚焦\|潘功胜、李云泽、吴清将答记者问 | 0
2024-09-26 | 3.468 | 3.64 | 4.778353483 | 就业重磅文件!中央层面出台"二十四条" | 55
2024-09-27 | 3.7 | 3.869 | 6.291208791 | 中央政治局会议七大看点权威解读 | 82.5
2024-09-30 | 4.007 | 4.233 | 9.408115792 | 存量房贷利率如何调降？央行多箭齐发 | 72.5
2024-10-08 | 4.656 | 4.412 | 4.228679424 | 国新办上午10时开新闻发布会 | 70
2024-10-09 | 4.285 | 4.022 | -8.839528558 | 李强主持召开经济形势专家企业家座谈会 | 71.25
2024-10-11 | 4.057 | 3.977 | -2.667645619 | 民营经济促进法草案向社会公开征求意见 | 71.25
2024-10-15 | 4.014 | 3.931 | -2.698019802 | 最新！央行公布前三季度金融数据 | 0
2024-10-18 | 3.858 | 4.016 | 3.960652343 | ESG全球领导者大会 重磅嘉宾演讲 | 0
2024-11-05 | 4.024 | 4.137 | 2.604166667 | 大选倒计时！不确定性困扰市场神经 | 0
2024-11-07 | 4.08 | 4.248 | 3.332522501 | 10图揭示特朗普上个任期内资产表现 | 0
2024-11-22 | 4.071 | 3.953 | -2.946231279 | 国资委发声！要推动央企穿越经济周期 | 71.25
2024-12-13 | 4.092 | 4.02 | -2.356084528 | 中央定调货币政策:适度宽松 适时降准 | 72.5
2025-01-02 | 4.02 | 3.909 | -2.809547489 | 弹性退休， 往前往后如何“弹” | 0
2025-01-14 | 3.815 | 3.906 | 2.573529412 | 国办推18项措施：进一步繁荣文旅消费 | 63.75
2025-03-14 | 4.012 | 4.106 | 2.52184769 | 央行重磅发声！择机降准降息 | 82.5
2025-04-07 | 3.8 | 3.695 | -6.668350594 | 人民日报：集中精力办好自己的事 | 0


<!--EndFragment-->
</body>

</html>

假阳性、假阴性事件复盘
<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#FFFFFF;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:bottom;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	white-space:normal;}
.et3
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:none;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et4
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:.5pt solid #FFFFFF;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et5
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et6
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et7
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
.et8
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

date | open | close | pct_change | title | score
-- | -- | -- | -- | -- | --
2020-03-10 | 3.992 | 4.078 | 2.205513784 | 美股史上第2次跌熔断 油价恐慌袭击市场 | -86.25
2020-03-16 | 3.885 | 3.726 | -4.19130882 | 央行今日定向降准 释放长期资金5500亿 | 82.5
2021-07-02 | 5.22 | 5.113 | -2.683669585 | 习近平宣告中华大地全面建成小康社会 | 81.25
2024-01-17 | 3.357 | 3.292 | -2.227502228 | 习近平重要讲话深刻阐释金融强国内涵 | 81.25


<!--EndFragment-->
</body>

</html>

<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#FFFFFF;
	font-size:11.0pt;
	font-family:宋体;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:bottom;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	white-space:normal;}
.et3
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:none;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et4
	{color:#FFFFFF;
	font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:none;
	border-right:.5pt solid #FFFFFF;
	border-bottom:1.5pt solid #FFFFFF;
	border-left:.5pt solid #FFFFFF;
	background:#4F81BD;
	mso-pattern:#4F81BD none;
	white-space:normal;}
.et5
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et6
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#B8CCE4;
	mso-pattern:#B8CCE4 none;
	white-space:normal;}
.et7
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border-top:.5pt solid #FFFFFF;
	border-right:.5pt solid #FFFFFF;
	border-bottom:.5pt solid #FFFFFF;
	border-left:none;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
.et8
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #FFFFFF;
	background:#DCE6F1;
	mso-pattern:#DCE6F1 none;
	white-space:normal;}
-->
</style>
</head>
<body>
<!--StartFragment-->

date | open | close | pct_change | title | score
-- | -- | -- | -- | -- | --
2020-02-03 | 3.73 | 3.659 | -8.433433433 | 中央：所有紧缺物资实行国家统一调度 | 77.5
2020-02-28 | 4.01 | 3.933 | -3.389830508 | 央行表态：对达标银行择机定向降准 | 71.25
2020-03-10 | 3.992 | 4.078 | 2.205513784 | 美股史上第2次跌熔断 油价恐慌袭击市场 | -86.25
2020-03-16 | 3.885 | 3.726 | -4.19130882 | 央行今日定向降准 释放长期资金5500亿 | 82.5
2020-03-23 | 3.54 | 3.526 | -3.23819978 | 多部门发声：目前断定金融危机为时尚早 | 71.25
2020-09-07 | 4.82 | 4.732 | -2.008697453 | 习近平:共同促进全球服务贸易发展繁荣 | 65
2020-09-09 | 4.7 | 4.645 | -2.333894029 | 2020年全国消费促进月活动在京启动 | 55
2021-02-22 | 5.785 | 5.589 | -3.571428571 | 中央一号文件发布 | 71.25
2021-02-24 | 5.588 | 5.427 | -2.637244349 | 央企混改按下快进键 | 68.75
2021-03-08 | 5.3 | 5.08 | -3.53209267 | 未来五年数字中国建设路线图出炉 | 71.25
2021-05-14 | 5.02 | 5.127 | 2.519496101 | 节能形势严峻 | -68.75
2021-05-25 | 5.163 | 5.327 | 3.176447802 | 五部门约谈大宗商品企业 | -67.5
2021-07-02 | 5.22 | 5.113 | -2.683669585 | 习近平宣告中华大地全面建成小康社会 | 81.25
2022-01-19 | 4.815 | 4.78 | -2.069248105 | 央行:货币政策的工具箱要开得再大一些 | 80
2022-01-25 | 4.762 | 4.68 | -2.214793147 | “十四五”节能减排综合工作方案出炉 | 61.25
2022-03-16 | 4.035 | 4.146 | 4.354392147 | 一文读懂 | -65
2022-04-11 | 4.205 | 4.101 | -3.118355776 | 重磅文件发布 加快建设全国统一大市场 | 71.25
2022-05-06 | 3.925 | 3.903 | -2.425 | 国常会：部署进一步纾困中小微企业 | 71.25
2022-05-24 | 4.046 | 3.965 | -2.026192241 | 房贷利率全面下调！一线城市完成调降 | 65
2022-10-10 | 3.867 | 3.789 | -2.042399173 | PSL被重新激活 加大重点领域融资支持 | 67.5
2022-10-24 | 3.799 | 3.704 | -2.577590742 | 首套房贷利率或将集中进入“3”时代 | 63.75
2022-10-28 | 3.677 | 3.604 | -2.330623306 | 国常会:促进消费恢复成为经济主拉动力 | 71.25
2023-08-11 | 4.045 | 3.95 | -2.348578492 | AI大模型论坛 吴晓求、胡锡进等齐聚 | 55
2023-10-19 | 3.66 | 3.6 | -2.09409845 | 上海楼市公积金也“认房不认贷”！ | 55
2023-12-28 | 3.401 | 3.489 | 2.466960352 | 监管再发强音！证监会"严打"这类行为 | -77.5
2024-01-17 | 3.357 | 3.292 | -2.227502228 | 习近平重要讲话深刻阐释金融强国内涵 | 81.25
2024-10-09 | 4.285 | 4.022 | -8.839528558 | 李强主持召开经济形势专家企业家座谈会 | 71.25
2024-10-11 | 4.057 | 3.977 | -2.667645619 | 民营经济促进法草案向社会公开征求意见 | 71.25
2024-11-22 | 4.071 | 3.953 | -2.946231279 | 国资委发声！要推动央企穿越经济周期 | 71.25
2024-12-13 | 4.092 | 4.02 | -2.356084528 | 中央定调货币政策:适度宽松 适时降准 | 72.5


<!--EndFragment-->
</body>

</html>

资金曲线稳定性评估与参数校准
