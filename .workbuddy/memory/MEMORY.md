# 项目长期记忆（E:/cashfree/agent）

多 Agent 协同量化交易框架。闭环：选股→研究→建仓→持仓管理→复盘→经验回流。

## 目录边界（硬规则）
- `test/` = 彩排沙箱。彩排 orders **只能写 `test/state/orders.json`**——持仓管家工作日 23:20 执行 `state/orders.json` 的 planned 单，脏写=计划外建仓。
- 正式 automation 只写 `state/`、`data/`、`reports/`；生产脚本 `scripts/`，彩排脚本 `test/scripts/`。
- 彩排脚本读正式态须把 ROOT 指向沙箱，**禁用「改正式文件→渲染→还原」**（异常跳过还原会污染正式态，已发生）。
- 产出文档放 `D:\ClawOutputs`。

## 架构
- 混合模式：定时 automation 流水线 + TeamCreate 实时会商（critical / regime 切换 / 净值 ±3%）。
- 单一写者共享状态：`state/{pool,watchlist,regime,positions,orders}.json` + `trades.jsonl` + `reviews/` + `knowledge/`。
- 计划与执行分离：建仓经理只写 planned 买单；**持仓管家集卖出决策+执行**。
- 风控：单票≤15%、单行业≤30%；regime 仓位 bull80/neutral50/bear20；三级熔断（日亏-3/回撤-8/回撤-12）。实盘最高到 `awaiting_human_confirm`。

## 9 个 agent（事件触发 = 时间兜底 + 任务状态机）
- 工作日：数据员 23:00 → 分析师 23:10 → 持仓管家 23:20 → 总控 23:50；周六 21:30 选股师 → 23:30 研究员；周日 00:10 建仓经理；周日 22:00 复盘官 → 23:10 档案管理员。
- `state/tasks/<task>.json` status=undo/doing/done；**非交易日 = done + reason=non-trading-day**。
- 下游 `scripts/task_status.py wait --deps`（单次≤9min，重复到预算：选股师下游20次、其余4-7次），未就绪记 skip_log 退出，禁止用陈旧产物。
- DAG：data_officer→market_analyst→position_manager→inspector；stock_picker→researcher→position_builder；reviewer→archivist。

## 参数线（2026-10-28 起唯一真源 = knowledge/params_v3.0.json）
- **v3.0 只做收敛、不改策略**：`params_current.txt` → v3.0。v1.0~v2.3 全部归档只读；v2.4~v2.7（限价成交/熔断对齐/三档买点/R-022~R-025）原本混写在 v2.3 文件里，现全部并入 v3.0。指数线 `data/index_params.json` 也并入 `index_dca` 段，不再独立升版。
- 删除镜像：`regime_base_position_pct` 已删，唯一真源 `regime.base_position_pct`（bull 90 / neutral 70 / bear 60）。`check_pipeline.py` 的 `[params]` 段会拦住任何重建镜像、权重不归一、脚本回读废止字段的行为。
- 待拍板集中在 `params_v3.0.json → pending_decisions`（P1 质量分口径 / P2 veto 是否回滚 AND/5% / P3 regime 90-70-60 / P4 bull_rush / P5 buy_watch 门槛 / P6 熔断 / P7 行业上限 / P9 资金 / P10 通道），共 10 项，不再散落在各处。
- **最大盲区是 agent 提示语**，不是脚本：脚本早是新口径，建仓经理 prompt 还停在 v2.2（两档 50/50、ref×0.99/0.96、min(low20,ref) 止损），研究员 prompt 还是 AND/5% + 混合质量分。2026-10-28 已全部改为「必须跑脚本 + 只引用参数字段名」。改参数必须同步 script / params / rules / **提示语** 四处。

### 历史参数线（v2.3 及以前，仅供理解回测数字）
- v1.0 4因子 → v1.2 17因子 → v1.3 universe收紧 → v1.4 持仓8-12 → v1.5 两档买点 → v1.7 regime分层 → v1.8 财务迁研究员 → v1.9 关换仓 → **v2.0 排除器+目标区间**（target_zone: roe[0,20]/net_margin[0,20]/bp,sp[60,80]/turnover_trend[40,60]，六年+78.7%）→ v2.1 止损锚成交成本+veto(ROE<0 且 净利率<5%) → v2.2 拥挤度 → v2.3 veto 改 OR+净利率2%。
- **v2.0 是"故意选财务平庸"**（困境反转）：低 ROE 入选不是 bug。
- **六年回测（2019-12~2026-10，1671日，上证+28.33%）**：**v2.4 限价成交口径为准**（low≤挂单价即成交，成交价=min(open,挂单价)）——基线 AND/5%/池50 = **+57.93%**（回撤-16.12，胜率67.0，334笔，熔断0）；v2.3 OR/2%/池50/拥挤 = +46.44%（-33.19，熔断210）；v2.3 OR/2%/池150/拥挤 = +53.94%（-34.95，熔断215）；**基线+池150 与基线逐分相同**（veto 宽松时扩池无效）。
- **旧口径（收盘价判定+收盘价成交）不可实现**：基线虚高到 +84.84%（虚高26.9pp），但 v2.3 只虚高1.7pp —— 旧口径不仅抬收益，还放大两者差距（36.67pp→真实11.49pp）。旧口径下其余对照：OR/5% = +7.74%（仓位13.5%，120笔）、AND/2% = +39.89%、OR/2%无拥挤 = +41.26%、基线+拥挤 = +30.31%。
- **结论：净利率阈值是主开关（5%→2% 单改掉45pp），OR 是次因；拥挤度覆盖层不稳健**（基线-54pp / OR+7pp）；v2.3 真实问题是候选枯竭→持仓6-7只→单票权重翻倍→回撤翻倍→熔断反复（210笔）、avg_win 70.6%→37.7%。**最优 = 基线参数 + v2.4 口径 = +57.93%**。
- 铁证：被 OR/2% 否决的神剑股份买入时 ROE 1.57%/净利率 1.13%，后涨 387%、301%；航天科技 269%。
- **v2.4 成交口径（2026-10-27 落地）**：买入 `low ≤ 挂单价` 即成交，成交价 `min(open, 挂单价)`；`open < guard` 全天不买；**禁止用 close 判定、禁止用 low 当成交价**（前视）。持仓管家 prompt、回测脚本、check_pipeline 6 条断言已统一；10-26 实测旧口径成 1 只 vs 新口径成 5 只。

## 市场拥挤度（v2.2）
- 定义：成交额前5%个股 ÷ 全市场，**MTD 口径**（单日偏高3.5pp，禁用于阈值）。
- 覆盖层不进方向总分（45%+ 双向：抱团瓦解 or 低位反向集中）。
- 阈值 <20低迷/20-35正常/35-45升温/45-50警戒/≥50恶化；解除=回落<45%且连续2月环比下行。
- `scripts/compute_crowding.py` → `data/warehouse/crowding/`；regime.json 输出 `position_cap_pct`，建仓经理优先读。

## 数据仓库 data/warehouse/（.gitignore 排除）
- daily/（1692 交易日全市场）、weekly/、daily_basic/、fina/（history.csv 含 pub_date 可做 PIT 回测）、meta/、research/、crowding/。
- 四脚本 MCP 直连 JSON-RPC，落盘不进上下文，限速 0.45s/批。
- 生产跑批：① `compute_full_market.py`→pool.json ② `research_check_mcp.py`（排雷，150次≈2min）③ `build_watchlist.py` ④ `build_orders_live.py` ⑤ `check_pipeline.py`。
- **`build_orders_live.py` 破坏性写盘已于 2026-11-28 修复**（旧版 5 次复现，备份 `.bak_pb20261128`）：①新增新鲜度闸门 `watchlist.date < warehouse 最新交易日 → exit 3` 且不动 orders.json（旧版会拿陈价照建）；②所有写盘分支保留 `side!=buy` 与 `status=expired`（旧版主路径 28→15 丢 11 卖单+7 expired、bear 28→9、满仓分支只留 buy/filled）；③计数按 side 分开。沙箱复核：新鲜 watchlist 28→33 全保留。**改 orders 写盘逻辑后必须同时跑沙箱三场景（主路径/bear/满仓）+ check_pipeline**。
- **【硬约束】`*_20d` 因子与流动性门槛必须切 `rows[-20:]`**（曾对 450 日全历史取值致 universe 虚增 1810→2100）。
- 必须全市场选股（市值 top300 口径与全量 Top50 仅重合 2%）。

## 数据陷阱
- **orders.json 档位 day_\* 只刷 pending/cancelled，filled 档是成交日快照**：check_pipeline 校验 `fill_price == min(day_open, limit)`，误刷成当日行情会报「v2.4 成交价口径错误」；已覆盖则按 `fill_date` 对应 CSV 回填。orders 头部 `stop_loss/take_profit` 也是预览值，成交后必须按 actual_cost 重算（与 positions 对齐）。
- **龙虎榜单位**：Tushare `top_list.net_amount` 原始单位是**元**。脚本曾 /1e4 后仍标 `net_amount_yi`（亿元），差 10000 倍（泸州老窖 4.61 亿被写成 46096.31 亿）。2026-10-31 已修正脚本：`net_amount_yi`=元/1e8，`net_amount_wan`=元/1e4，并新增 `unit` 字段；历史 20261026~20261030 六个目录已重取回填。下游引用一律看 `unit` 字段。
- 双创排除须含 301/689（否则漏 476 只）；ST 名称含 *ST。
- 财务缺失 = 股票出局，不是剔除因子。
- tushare daily amount 单位千元：5000万门槛=50000。
- fina_indicator 必带 ts_code；daily/weekly/fina 支持 25 只批量；balancesheet/stk_holdertrade/fina_audit 只能逐只。
- 无权限（40203）：stk_factor、tushare news → 快讯走 westock。

## 工程地基
- git：E:/cashfree/agent → github.com/MmaoM0225/workbuddy-trade-agent.git（main）。
- **git push 代理坑（2026-12-08 实证）**：`git config http.proxy` = `http://127.0.0.1:7897`（本机 Clash/VPN，非 WorkBuddy 的 58971）。代理未启动时报 `Failed to connect to github.com:443 over proxy 127.0.0.1`，清 env 变量无效（代理写在 git config 里）。解决：`git -c http.proxy= -c https.proxy= push origin main` 直连，成功。勿在代理报错后反复重试或改用 58971。
- **装 PyPI 包必踩坑**：WorkBuddy 给子进程注入 `HTTP_PROXY=127.0.0.1:58971`（MCP 透明代理，白名单外一律 403，`env -u`/`NO_PROXY` 都无效）。正确姿势：`python investor/_shared/fetch_wheels.py <pkg>`（curl --noproxy 下 wheel）→ `.venv/Scripts/python.exe -m pip install --no-index --find-links tmp/wheels <pkg>`。项目已有 `.venv`（py3.13 + playwright 1.64.1），浏览器用 `channel="chrome"` 复用本机 Chrome。
- `investor/` = UP 主内容采集与蒸馏子系统（与交易框架解耦）。`_shared/` 放通用基座，`<slug>/{knowledge,resource}` 每位 UP 主一套；素材只进 `resource/`，结论只进 `knowledge/`。
- `check_pipeline.py`：schema+完整性+业务规则+tasks，退出码 0/1，总控每日调用。
- 非交易日只追加 `data/skip_log.jsonl` 退出；告警走 agent-mail → ikdp5836@agent.qq.com（日限1封）。
- 回测器：`test/scripts/replay_6y_v23.py`（环境变量 VETO_LOGIC/NM_VETO/POOL_N/CROWD_ON/TAG），汇总 `compare_replays.py`，报告生成 `make_backtest_report.py`。
- **MCP 连接器故障排查顺序（2026-11-02 实证）**：脚本报 `KeyError: 'tushare'` = 连接器没注入 `CODEBUDDY_MCP_CONFIG`，**不是脚本 bug**。先 `list_installed_plugins` 看状态，任一金融连接器 auth-required 会连带把另一个健康连接器一起挡在配置外 → `reconnect_plugin` 修认证 → 原命令重跑。切勿改脚本、勿用 `~/.workbuddy/mcp.json` 的 `tushareMcp` 直连兜底（那会绕开官方代理链路且 westock 必然拿不到）。
- **westock 401 的两种情形（2026-11-09 补）**：脚本报 `HTTP 401 需要用户重新授权` = 连接器已在配置里但 token 失效；**无人值守 automation 里 `reconnect_plugin` 会被判 refused/timeout，无法自愈**，只能降级采集并在 meta 记 `[connector]` 待人工补跑。`fetch_daily_mcp.py` 已支持 westock 不可用时 tushare-only 降级（缺失文件标 missing，degraded=true），不再整轮崩溃。
- **降级必须双向（2026-11-20 补）**：两个金融连接器会**交替**掉线（11-09~11-19 是 westock 挂、tushare 正常；11-20 反转成 tushare 未注入、westock 恢复）。`fetch_daily_mcp.py` 现两个方向都能降级：tushare 缺失时 indices 走 `westock/data_quote`（amount 元→千元）、dragon_tiger 走 `westock/data_lhb`（netBuyAmount/1e8=亿元，过滤转债，转 ts_code）、交易日校验走 `westock/data_trade_calendar`；northbound 无等价口径，显式 missing。**降级数据可信度校验法：用 `pre_close` 与前一交易日 tushare 收盘逐项比对**（11-20 五指数全一致）。`tool_ranking` 虽报 totalStocks≈5580 但 date 滞后且无 OHLC/amount，**不能**替代 warehouse 全市场日线。
- **成交额口径**：warehouse 全A（含北交所）比 westock 总评口径系统性高约 0.7-0.8%（11-06 16716.02 vs 16577.94 亿）。环比必须同口径，否则会被误读成 3-4pp 的额外放缩量。

## 待拍板
1. 初始模拟资金规模（暂 100 万）2. Tushare 积分级别 3. 实盘通道（推荐框架出指令+人工下单）4. **veto 是否回滚到 AND/5% 并保留扩池150**
