# 期货基本面 + 技术面联合分析工作台

## 一、这是什么

一个自带缠论（chan.py 引擎）标注的期货行情研究工作台。主图是 K 线，可叠加：
- **笔 / 线段 / 中枢**（缠论结构）
- **买卖点**（一买/二买/三买/一卖/二卖/三卖）
- **实时行情推送**（新浪财经接口，盘中自动刷新）
- **期限结构曲线**（近远月价差与升贴水）
- **技术指标面板**、**多周期联动**、**基本面自动采集**

## 二、怎么打开（给非技术同事）

**在线版**：[点击这里打开在线工作台](https://finresearch-90334.app.workbuddy.host/?sharecode=FATH65XSWP)，浏览器打开就能用，不需要装任何东西。

> GitHub 仓库页只展示源码与说明，不会内嵌运行应用；点上面的链接会跳到浏览器打开在线版。
> 链接需带 `?sharecode=FATH65XSWP` 分享校验码，只输域名会返回 403。

**本地版**（若拿到源码包）：
1. 确认已安装 **Python 3.10 或更高版本**（在命令行敲 `python --version` 查看）
2. 双击 `启动工作台.bat`，或命令行执行：
   ```bash
   python app/server.py
   ```
3. 浏览器打开提示的地址（默认 `http://127.0.0.1:8765/`）

> 缠论引擎与 ECharts 均已随包内置。基本面自动采集走**纯标准库直连**
> （urllib + pandas），无需 akshare 也能工作；装了 akshare 会自动作为备选路径。

## 三、目录结构

```
app/
  server.py         HTTP 服务与全部 API（标准库 http.server）
  symbols.py        品种元数据（交易所/合约/板块）
  indicators.py     技术指标计算
  chan_analysis.py  缠论引擎封装（笔/线段/中枢/买卖点）
  fundamentals.py   基本面数据采集与评分
  direct_sources.py 数据源直连（库存/现货基差/会员持仓）
  source_names.py   跨数据源的品种名称映射（代码为唯一索引）
  realtime.py       实时行情快照
  ai_context.py     AI 诊断上下文组装
  netcheck.py       网络连通性诊断
  vendor/chanpy/    chan.py 缠论引擎（Vespa314/chan.py 开源版）
  static/           前端（index.html / app.js / style.css / echarts.min.js）
skills/             行情历史数据脚本（新浪财经接口）
```

## 四、依赖与说明

| 项 | 说明 |
|---|---|
| Python | **3.10+**（代码使用 `X \| None` 语法） |
| 第三方包 | **无必需依赖**。可选 `pip install -r requirements.txt` 装 akshare 作为备选数据源 |
| 行情数据源 | 新浪财经公开接口（`gu.sina.cn` / `hq.sinajs.cn`），免费、无需 API Key |
| 缠论引擎 | `app/vendor/chanpy/`，基于 Vespa314/chan.py 开源版，含其 LICENSE |
| 图表 | ECharts 5.6.0，本地内置 `static/echarts.min.js`，不连 CDN |

## 五、基本面数据覆盖情况

基本面面板有四块数据，**每块独立采集，互不拖累**（一块失败其余照常显示）：

| 数据块 | 数据源 | 覆盖 | 说明 |
|---|---|---|---|
| 交割仓单日报 | 上期所官网直连 / 郑商所 / 广期所 | SHFE INE GFEX | 上期能源中心（INE）归入上期所表；郑商所与大商所有反爬 |
| 期货库存序列 | 东方财富数据中心 | 43/44 品种 | 原油(SC) 用上期所注册仓单替代（交割口径） |
| 现货价与基差 | 生意社 100ppi | 39/44 品种 | 原油/氧化铝/玉米淀粉/苹果/红枣 源无现货报价 |
| 会员持仓排名 | 新浪财经 | 43/44 品种 | 原油(SC) 源未收录 |

**品种名称映射**：三个源各用各的中文名（生意社叫「热轧卷板」、东财叫「热卷」、
新浪吃的是品种代码），`source_names.py` 里以**品种代码为唯一索引**统一维护，
所以不会再出现「改了名字就查不到数据」的问题。

**AI 研判与面板数据严格一致**：AI 面板直接引用当前面板那一份数据（不会另采一次），
结果上会标出采集时间与数据指纹；若中途重新采集且数据变了，旧研判会被明确标记为
「数据已更新，基于旧数据」并置灰，不会再静默留着一份对不上的结论。若模型把缺失
臆写成 0 手、或给出与客观评分冲突的结论，结果顶部会出现红色警示条。

## 六、已知边界

- 数据源为公开行情接口，**仅供研究参考，不构成投资建议**；不保证 SLA，接口限流时会变慢
- 缠论结果受 K 线窗口影响：切换周期/数量会自动重算，窗口越大级别越高
- 「AI 诊断」面板需在 WorkBuddy 环境中打开才能调用云端大模型；其余功能不受影响
- **大商所（DCE）官网对程序访问启用了反爬验证（HTTP 412）**，其仓单日报取不到；
  该品种的仓单块会明确写出原因，其余三块正常
- **郑商所（CZCE）同样有反爬**，其仓单日报与持仓排名表取不到；
  该品种的库存与基差正常
- 云端沙箱与本机网络环境不同，个别源（东方财富 SSL、生意社限流）在线上可能比本地更慢；
  **本地版的数据完整度通常优于在线版**

## 七、部署上线

### 当前状态

**本项目已经上线**：WorkBuddy Sites 托管的在线版
https://finresearch-90334.app.workbuddy.host/?sharecode=FATH65XSWP
（应用 ID `wbapp_Bmg2gymNxbM5tyjmnNrbs1`，发布源目录为 `deploy/`）。
日常使用无需重新部署；改代码后按下面「更新线上版」操作即可。

### 为什么不能直接用 GitHub Pages

这是 **Python 后端 + 静态前端** 的应用：HTTP 服务由 `app/server.py` 的标准库
`http.server` 提供，含一整套 `/api/*` 接口与实时行情转发，不是纯静态站点。
GitHub Pages / 对象存储只能托管静态文件，接口会全部 404，因此必须跑一个
常驻 Python 进程。

### 三条可选路径

| 路径 | 适用场景 | 要点 |
|---|---|---|
| **A. WorkBuddy Sites（当前方案，推荐）** | 已在用 WorkBuddy、要快速给同事/领导看 | 平台注入 `PORT`、自动绑定 `0.0.0.0`、自带 `sharecode` 访问校验、免运维 |
| **B. 自有服务器 / 云主机** | 要长期稳定、自己掌控域名与数据 | 国内节点 + systemd 常驻 + Nginx 反代 + 自行加鉴权 |
| **C. PaaS（Render / Railway / Fly.io）** | 想用 GitHub 自动部署 | 需 Dockerfile；**境外节点访问国内数据源容易失败** |

### 关键前提（三条路径通用）

1. **监听平台端口**：`server.py` 已内置 —— 有 `PORT` 环境变量时用该端口并绑定
   `0.0.0.0`，没有时用 `8765` + `127.0.0.1`。所以启动命令写
   `python app/server.py` 即可，**不要**写死 `--port 8765`，也不要把 `$PORT`
   在命令里提前展开成空值。
2. **依赖版本**：`akshare==1.20.39` 是硬约束。云端 Python 3.11.1，
   1.20.40+ 要求 Python >= 3.11.5 会被 pip 拒绝；1.18.x 参数名不同会导致
   现货基差取不到数。其余无必需第三方依赖。
3. **数据源全在境内**：新浪财经、生意社 100ppi、上期所/郑商所/大商所、东方财富
   都是国内接口。部署到境外节点会出现超时、SSL 握手失败、412 反爬，
   **优先选国内节点**；这也是「在线版数据完整度通常不如本地版」的原因。
4. **AI 智策分析面板**依赖 WorkBuddy 云端大模型 SDK，脱离 WorkBuddy 环境
   （路径 B / C）时该面板不可用，其余功能正常。

### 路径 A：更新线上版（WorkBuddy Sites）

在 WorkBuddy 中执行部署，参数固定：

- 目录：`deploy/`
- 语言：`python`
- 启动命令：`python app/server.py`
- 应用 ID：`wbapp_Bmg2gymNxbM5tyjmnNrbs1`（**复用 = 分享链接不变**）
- 域名前缀：`finresearch-90334`

线上跑的是 `deploy/`，所以主项目 `app/` 改完后必须先同步再部署：

```bash
cp app/static/index.html deploy/app/static/index.html
cp app/static/app.js     deploy/app/static/app.js
```

部署后带 `?sharecode=FATH65XSWP` 校验：返回 200 正常，裸域名返回 403 是预期行为。
分享链接**不能丢后缀**，否则打不开。

### 路径 B：自有服务器 / 云主机

```bash
# 1. 上传代码，安装依赖
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

# 2. 试跑（服务读到 PORT 后会自动绑定 0.0.0.0）
PORT=8765 python app/server.py
curl -i http://127.0.0.1:8765/

# 3. 常驻：systemd 示例 /etc/systemd/system/finresearch.service
#    [Service]
#    WorkingDirectory=/opt/futures-workbench
#    Environment=PORT=8765
#    ExecStart=/opt/futures-workbench/.venv/bin/python app/server.py
#    Restart=always

# 4. Nginx 反代到 127.0.0.1:8765，再配 HTTPS
```

> ⚠️ 项目本身**没有登录鉴权**。路径 B / C 一旦暴露到公网，任何人都能访问，
> 务必在 Nginx 层加 `auth_basic`、IP 白名单，或只放内网。
> （WorkBuddy Sites 的 `sharecode` 是平台提供的访问控制，代码里并不包含。）

### 路径 C：PaaS

需自建 `Dockerfile`：`FROM python:3.11-slim` → 复制 `deploy/` →
`pip install -r requirements.txt` → `CMD ["python", "app/server.py"]`，
并在平台配置 `PORT` 环境变量。GitHub 仓库
`shimailin-pixel/futures-workbench` 已可直接连到平台做自动部署。
**仍建议选亚太 / 国内可直连区域**，否则基本面面板会大面积缺块。
