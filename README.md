# blackdice-AI-agent
AI交易机器人
1.支持切换模拟盘模式和实盘模式。
2.用户只需要创建交易策略，系统通过OPEN AI获得分析结果，决定买入/卖出。
3.其中创建交易策略包含以下字段:交易对、策略类型、风险等级、投资金额。
4.支持支持多种策略类型:网格交易、定投策略、趋势策略、区间策略、突破交易、反
转交易、移动平均策略、布林带策略等;当前版本只需要支持网格交易、趋势策略、区间策略这三种即可。
5.风险等级划分:保守、稳健、激进。
6.投资金额:不可超过当前账户可用余额(USDT)。
7.创建策略后，在合理时间执行任务并通过prompt 让open ai返回分析结果，其中
prompt 的示例下文中的“AI分析提示词"所描述。
8.通过AI分析结果，执行策略结果。(买入/卖出)。
9.展示策略执行记录，包括策略执行结果、AI分析结果(包含提示词、AI响应等信息)、。10.展示交易记录。
11.提供可视化图表:账户资产概览、交易趋势、最近交易、每日收益、累计收益、资产分布等信息
12.使用的“AI 分析提示词"如下:
作为一名资深的加密货币交易专家，请分析${symbol}的市场状况并提供交易建议。分析应包括市场趋势评估、支撑与阻力位的确认、风险评估，以及针对不同交易策略的具体建议。
一、总体架构（MVP）
分层与组件
•	Web 层：Django（模板渲染、表单、权限、后台管理）
•	实时通道：Django Channels（WebSocket 推送行情与账户变更）
•	任务调度：Celery + Celery Beat（定时抓取行情、执行策略、对账）
•	交易执行：Broker 适配层（PaperBroker / BinanceBroker 等）
•	策略引擎：策略插件（统一接口，参数化），支持回测与实盘/模拟复用
•	数据层：MySQL（交易/资金/行情/指标/策略配置），Redis（缓存&消息）
•	前端：Django Template + Chart.js（资产曲线、日收益、分布、交易表）
核心数据流
1.	行情采集（定时/流式）→ marketdata_kline/ticker
2.	策略引擎（按用户选定币种+策略+参数）→ 信号（BUY/SELL）
3.	风控/下单 → Order（状态机跟踪）→ Trade（成交）
4.	持仓/资金/PnL 计算（异步任务）→ Dashboard 汇总
5.	Channels 实时推送到前端 Chart.js 刷新图表与表格
________________________________________
二、数据库 & 模型设计（Django Models）
精简展示关键表；字段精度使用 Decimal，合理设置索引。
# apps/trading/models.py
from django.db import models
from django.conf import settings

class Exchange(models.Model):
    code = models.CharField(max_length=32, unique=True)  # e.g. BINANCE
    name = models.CharField(max_length=64)

class ExchangeAccount(models.Model):
    ACCOUNT_TYPES = (("PAPER","Paper"), ("REAL","Real"))
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    exchange = models.ForeignKey(Exchange, on_delete=models.PROTECT)
    account_type = models.CharField(max_length=8, choices=ACCOUNT_TYPES, default="PAPER")
    api_key_encrypted = models.TextField(blank=True)
    api_secret_encrypted = models.TextField(blank=True)
    passphrase_encrypted = models.TextField(blank=True)  # 某些交易所可能需要
    is_active = models.BooleanField(default=True)

class Symbol(models.Model):
    exchange = models.ForeignKey(Exchange, on_delete=models.CASCADE)
    symbol = models.CharField(max_length=32)  # e.g. BTC/USDT
    base = models.CharField(max_length=16)    # BTC
    quote = models.CharField(max_length=16)   # USDT
    price_tick = models.DecimalField(max_digits=18, decimal_places=8, default=0.01)
    qty_step = models.DecimalField(max_digits=18, decimal_places=8, default=0.0001)
    min_notional = models.DecimalField(max_digits=18, decimal_places=8, default=5)

    class Meta:
        unique_together = ("exchange","symbol")

class Strategy(models.Model):
    code = models.CharField(max_length=64, unique=True)  # e.g. SMA_CROSS
    name = models.CharField(max_length=128)
    desc = models.TextField(blank=True)

class StrategyConfig(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    exchange_account = models.ForeignKey(ExchangeAccount, on_delete=models.CASCADE)
    symbol = models.ForeignKey(Symbol, on_delete=models.PROTECT)
    strategy = models.ForeignKey(Strategy, on_delete=models.PROTECT)
    params_json = models.JSONField(default=dict)  # {"fast":20,"slow":60,"risk_pct":0.01}
    is_enabled = models.BooleanField(default=True)

class Order(models.Model):
    SIDES = (("BUY","BUY"), ("SELL","SELL"))
    TYPES = (("MARKET","MARKET"), ("LIMIT","LIMIT"))
    STATUSES = (
        ("NEW","NEW"), ("PLACED","PLACED"),
        ("PARTIALLY_FILLED","PARTIALLY_FILLED"),
        ("FILLED","FILLED"), ("CANCELED","CANCELED"),
        ("REJECTED","REJECTED"),
    )
    strategy_config = models.ForeignKey(StrategyConfig, on_delete=models.CASCADE)
    client_order_id = models.CharField(max_length=64, unique=True)
    exchange_order_id = models.CharField(max_length=64, blank=True)
    side = models.CharField(max_length=4, choices=SIDES)
    type = models.CharField(max_length=6, choices=TYPES, default="MARKET")
    price = models.DecimalField(max_digits=28, decimal_places=10, null=True, blank=True)
    qty = models.DecimalField(max_digits=28, decimal_places=10)
    status = models.CharField(max_length=18, choices=STATUSES, default="NEW")
    created_at = models.DateTimeField(auto_now_add=True)
    placed_at = models.DateTimeField(null=True, blank=True)
    updated_at = models.DateTimeField(auto_now=True)

class Trade(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name="trades")
    price = models.DecimalField(max_digits=28, decimal_places=10)
    qty = models.DecimalField(max_digits=28, decimal_places=10)
    fee = models.DecimalField(max_digits=28, decimal_places=10, default=0)
    side = models.CharField(max_length=4)  # 冗余加速查询
    ts = models.DateTimeField()

class Position(models.Model):
    strategy_config = models.OneToOneField(StrategyConfig, on_delete=models.CASCADE)
    qty = models.DecimalField(max_digits=28, decimal_places=10, default=0)
    avg_price = models.DecimalField(max_digits=28, decimal_places=10, default=0)
    unrealized_pnl = models.DecimalField(max_digits=28, decimal_places=10, default=0)
    updated_at = models.DateTimeField(auto_now=True)

class BalanceSnapshot(models.Model):
    exchange_account = models.ForeignKey(ExchangeAccount, on_delete=models.CASCADE)
    ts = models.DateTimeField(db_index=True)
    total_value_quote = models.DecimalField(max_digits=28, decimal_places=10)
    breakdown_json = models.JSONField(default=dict)  # {"BTC": value, "ETH": value, "USDT": value}

class DailyPnL(models.Model):
    exchange_account = models.ForeignKey(ExchangeAccount, on_delete=models.CASCADE)
    date = models.DateField(db_index=True)
    realized_pnl = models.DecimalField(max_digits=28, decimal_places=10, default=0)
    unrealized_pnl = models.DecimalField(max_digits=28, decimal_places=10, default=0)

class Kline(models.Model):
    symbol = models.ForeignKey(Symbol, on_delete=models.CASCADE)
    interval = models.CharField(max_length=8)  # e.g. 1m, 5m, 1h
    open_time = models.DateTimeField(db_index=True)
    open = models.DecimalField(max_digits=28, decimal_places=10)
    high = models.DecimalField(max_digits=28, decimal_places=10)
    low = models.DecimalField(max_digits=28, decimal_places=10)
    close = models.DecimalField(max_digits=28, decimal_places=10)
    volume = models.DecimalField(max_digits=28, decimal_places=10)

    class Meta:
        unique_together = ("symbol","interval","open_time")
索引建议
•	Order(status, created_at), Trade(ts), BalanceSnapshot(ts), DailyPnL(date), Kline(symbol, interval, open_time)
•	StrategyConfig(user, is_enabled)，Symbol(exchange, symbol) 唯一键已覆盖
________________________________________
三、Broker 适配（模拟 / 真实）
# apps/trading/brokers/base.py
from decimal import Decimal
class BrokerBase:
    def place_order(self, symbol:str, side:str, type:str, qty:Decimal, price:Decimal|None, client_order_id:str)->dict:
        raise NotImplementedError
    def cancel_order(self, exchange_order_id:str)->dict: ...
    def fetch_order(self, exchange_order_id:str)->dict: ...
    def fetch_balances(self)->dict: ...
    def stream_ticker(self, symbol:str):  # 可选：返回生成器或由 Channels 统一接入
        yield

# apps/trading/brokers/paper.py
class PaperBroker(BrokerBase):
    # 基于最新 kline close 撮合，支持滑点 & 手续费模拟
    ...

# apps/trading/brokers/binance.py
# 可使用 ccxt 简化（实盘需KYC风控与错误处理/限频/签名）
class BinanceBroker(BrokerBase):
    ...
ExchangeAccount.account_type 决定使用 PaperBroker 还是真实交易所 *Broker。撮合、最小成交额、步长控制都在 Broker 层做统一量化与验参。
________________________________________
四、策略插件接口
# apps/strategies/base.py
from decimal import Decimal
from dataclasses import dataclass
@dataclass
class Signal:  # 简化：只做开/平反向
    side: str   # "BUY" / "SELL" / "FLAT"
    price: Decimal|None
    qty: Decimal|None
    reason: str

class StrategyBase:
    code = "BASE"
    def __init__(self, params:dict):
        self.params = params
    def warmup_klines(self) -> int:  # 需要的历史K线长度
        return 200
    def on_bar(self, klines:list[dict]) -> Signal|None:
        """返回交易信号；klines 为按时间升序的OHLCV 列表"""
        raise NotImplementedError

# apps/strategies/sma_cross.py
from .base import StrategyBase, Signal
from decimal import Decimal
class SmaCross(StrategyBase):
    code = "SMA_CROSS"
    def on_bar(self, klines):
        fast = self.params.get("fast", 20)
        slow = self.params.get("slow", 60)
        closes = [Decimal(k["close"]) for k in klines]
        if len(closes) < slow + 2: return None
        def sma(n): return sum(closes[-n:])/Decimal(n)
        sma_f_prev, sma_s_prev = sum(closes[-fast-1:-1])/Decimal(fast), sum(closes[-slow-1:-1])/Decimal(slow)
        sma_f, sma_s = sma(fast), sma(slow)
        if sma_f_prev <= sma_s_prev and sma_f > sma_s:
            return Signal(side="BUY", price=None, qty=None, reason="golden_cross")
        if sma_f_prev >= sma_s_prev and sma_f < sma_s:
            return Signal(side="SELL", price=None, qty=None, reason="death_cross")
        return None
统一参数：risk_pct（每次下单占用净值比例）、max_pos、sl_pct/tp_pct 等在执行层处理。
________________________________________
五、执行引擎 & 风控
# apps/trading/services/executor.py
from decimal import Decimal
from django.utils import timezone
from .models import StrategyConfig, Order, Trade, Position
from .brokers import get_broker  # 根据 account_type 返回具体 broker
from strategies import get_strategy # 根据 code 实例化

def run_strategy_cycle(config_id:int):
    cfg = StrategyConfig.objects.select_related("exchange_account","symbol","strategy").get(id=config_id)
    if not cfg.is_enabled: return
    strat = get_strategy(cfg.strategy.code, cfg.params_json)

    klines = load_recent_klines(cfg.symbol, interval="1m", limit=strat.warmup_klines())
    sig = strat.on_bar(klines)
    if not sig: return

    # 风控 & 仓位 sizing
    equity = current_equity(cfg.exchange_account)           # quote 货币净值
    risk_pct = Decimal(cfg.params_json.get("risk_pct", "0.01"))
    order_notional = (equity * risk_pct)
    price = Decimal(klines[-1]["close"]) if sig.price is None else sig.price
    qty = (order_notional / price)  # 再按 step/最小名义值量化
    qty = quantize_qty(cfg.symbol, qty)

    broker = get_broker(cfg.exchange_account)
    coid = generate_client_order_id(cfg)  # 可含策略/时间戳
    res = broker.place_order(cfg.symbol.symbol, sig.side, "MARKET", qty, None, coid)
    # 保存 Order/Trade；推送 Channels 更新
订单状态机
•	NEW → PLACED → PARTIALLY_FILLED → FILLED
•	可中途 CANCELED / REJECTED
•	支持对账任务（轮询交易所/撮合引擎回放）修正状态差异
止盈止损
•	下单后生成 OCO/条件单（真实交易）或在引擎中用价位触发（模拟）
________________________________________
六、异步任务（Celery）
•	行情抓取：每 1m 拉取 K 线（或使用交易所流数据写入）
•	策略循环：对每个启用的 StrategyConfig 周期性执行 run_strategy_cycle
•	账户快照：每 N 分钟持仓/资金估值，写 BalanceSnapshot
•	日结：UTC 00:00/本地 00:00 计算 DailyPnL
# apps/trading/tasks.py
from celery import shared_task
@shared_task
def task_run_enabled_strategies():
    for cfg_id in enabled_strategy_ids():
        run_strategy_cycle(cfg_id)

@shared_task
def task_snapshot_balances():
    for acc in active_exchange_accounts():
        snapshot_balance(acc)

@shared_task
def task_fetch_klines():
    for sym in enabled_symbols():
        fetch_and_store_klines(sym, interval="1m", limit=500)
celery beat 定时：*/1 * * * * task_fetch_klines，*/1 * * * * task_run_enabled_strategies，*/5 * * * * task_snapshot_balances
________________________________________
七、实时更新（Django Channels）
关键点
•	用户登录后加入 user_{id} group
•	下单/成交/快照计算后，向该 group 推送 {trades, pnl, equity_curve, pie_breakdown} 增量数据
•	前端使用 WebSocket 消息更新 Chart.js 与交易表
# apps/realtime/consumers.py
from channels.generic.websocket import AsyncJsonWebsocketConsumer

class DashboardConsumer(AsyncJsonWebsocketConsumer):
    async def connect(self):
        if self.scope["user"].is_anonymous:
            await self.close()
            return
        self.group = f"user_{self.scope['user'].id}"
        await self.channel_layer.group_add(self.group, self.channel_name)
        await self.accept()

    async def disconnect(self, code):
        await self.channel_layer.group_discard(self.group, self.channel_name)

    async def push_update(self, event):
        await self.send_json(event["payload"])
服务器端在写入 Trade/BalanceSnapshot/DailyPnL 后，调用 channel_layer.group_send(group, {"type":"push_update","payload":...})
________________________________________
八、视图 & 页面（Django Template + Chart.js）
URL 结构
•	/dashboard/：总览（累计收益、日收益、资产曲线、资产分布、最近交易）
•	/configs/：策略实例列表（币种/策略/参数/模拟或实盘）
•	/configs/new/：创建或编辑
•	/orders/ /trades/：订单/成交明细
•	/backtest/（可放 V1.1）
表单（选择币种/策略/模拟或实盘）
# apps/trading/forms.py
from django import forms
class StrategyConfigForm(forms.Form):
    exchange_account = forms.ModelChoiceField(queryset=ExchangeAccount.objects.all())
    symbol = forms.ModelChoiceField(queryset=Symbol.objects.all())
    strategy = forms.ModelChoiceField(queryset=Strategy.objects.all())
    risk_pct = forms.DecimalField(min_value=0, max_value=1, initial=0.01, decimal_places=4)
    fast = forms.IntegerField(initial=20)
    slow = forms.IntegerField(initial=60)
    is_enabled = forms.BooleanField(required=False, initial=True)
Dashboard 模板片段（Chart.js + WebSocket）
<!-- templates/dashboard.html -->
{% extends "base.html" %}{% block content %}
<h2>总览</h2>

<canvas id="equityChart"></canvas>
<canvas id="dailyPnlChart" class="mt-4"></canvas>
<canvas id="assetPie" class="mt-4"></canvas>

<table class="table mt-4" id="tradeTable">
  <thead><tr><th>时间</th><th>方向</th><th>价格</th><th>数量</th><th>手续费</th></tr></thead>
  <tbody>
    {% for t in recent_trades %}
    <tr><td>{{ t.ts }}</td><td>{{ t.side }}</td><td>{{ t.price }}</td><td>{{ t.qty }}</td><td>{{ t.fee }}</td></tr>
    {% endfor %}
  </tbody>
</table>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
const equityCtx = document.getElementById('equityChart').getContext('2d');
const equityChart = new Chart(equityCtx, { type:'line', data:{ labels: {{ equity.labels|safe }},
  datasets:[{ label:'资产曲线', data: {{ equity.values|safe }} }] } });

const dailyCtx = document.getElementById('dailyPnlChart').getContext('2d');
const dailyChart = new Chart(dailyCtx, { type:'bar', data:{ labels: {{ daily.labels|safe }},
  datasets:[{ label:'每日收益', data: {{ daily.values|safe }} }] } });

const pieCtx = document.getElementById('assetPie').getContext('2d');
const pieChart = new Chart(pieCtx, { type:'pie', data:{ labels: {{ pie.labels|safe }},
  datasets:[{ data: {{ pie.values|safe }} }] } });

const ws = new WebSocket("{{ ws_url }}"); // e.g. wss://domain/ws/dashboard/
ws.onmessage = (e)=>{
  const msg = JSON.parse(e.data);
  if (msg.type === "equity_update"){ equityChart.data.labels = msg.labels; equityChart.data.datasets[0].data = msg.values; equityChart.update(); }
  if (msg.type === "daily_pnl_update"){ dailyChart.data.labels = msg.labels; dailyChart.data.datasets[0].data = msg.values; dailyChart.update(); }
  if (msg.type === "asset_breakdown"){ pieChart.data.labels = msg.labels; pieChart.data.datasets[0].data = msg.values; pieChart.update(); }
  if (msg.type === "new_trade"){
     const tb = document.querySelector("#tradeTable tbody");
     const tr = document.createElement("tr");
     tr.innerHTML = `<td>${msg.ts}</td><td>${msg.side}</td><td>${msg.price}</td><td>${msg.qty}</td><td>${msg.fee}</td>`;
     tb.prepend(tr);
  }
};
</script>
{% endblock %}
________________________________________
九、Settings & 基础配置
MySQL
# settings.py
DATABASES = {
  "default": {
    "ENGINE": "django.db.backends.mysql",
    "NAME": "tradebot",
    "USER": "tradebot",
    "PASSWORD": "********",
    "HOST": "127.0.0.1",
    "PORT": "3306",
    "OPTIONS": {"charset":"utf8mb4","init_command":"SET sql_mode='STRICT_TRANS_TABLES'"},
  }
}
Channels
ASGI_APPLICATION = "proj.asgi.application"
CHANNEL_LAYERS = { "default": { "BACKEND": "channels_redis.core.RedisChannelLayer", "CONFIG": {"hosts":[("127.0.0.1",6379)]} } }
Celery
CELERY_BROKER_URL = "redis://127.0.0.1:6379/1"
CELERY_RESULT_BACKEND = "redis://127.0.0.1:6379/2"
安全
•	API Key 加密：使用 Fernet 或 KMS；密钥放环境变量，不入库/代码库
•	价格/数量严格用 Decimal
•	设置交易所限频器、签名、错误重试（指数退避）
•	权限：仅允许用户访问自己的账户/数据
________________________________________
十、最小可用页面（建议路由）
•	/dashboard/（GET）—— 汇总数据、实时更新
•	/configs/（GET/POST）—— 新建/列表策略实例（币种、策略、模拟/实盘、参数）
•	/orders/（GET, 过滤状态/时间）
•	/trades/（GET, 过滤策略/时间）
视图示例
# apps/trading/views.py
from django.shortcuts import render
from django.contrib.auth.decorators import login_required
from .models import Trade, BalanceSnapshot, DailyPnL
@login_required
def dashboard(request):
    recent = Trade.objects.filter(order__strategy_config__exchange_account__user=request.user).order_by('-ts')[:50]
    equity = make_equity_series(request.user)  # 返回 labels, values
    daily = make_daily_pnl_series(request.user)
    pie = make_asset_breakdown(request.user)
    return render(request, "dashboard.html", {
        "recent_trades": recent,
        "equity": equity, "daily": daily, "pie": pie,
        "ws_url": f"wss://{request.get_host()}/ws/dashboard/",
    })
________________________________________
十一、开发目录结构
proj/
  proj/settings.py, asgi.py, urls.py, routing.py
  apps/
    trading/ (models, views, forms, tasks, services, brokers/)
    strategies/ (base.py, sma_cross.py, registry.py)
    realtime/ (consumers.py)
  templates/ (base.html, dashboard.html, configs/*.html, orders.html, trades.html)
  static/ (css/js)
proj/routing.py 注册 Channels 路由：websocket_urlpatterns = [path("ws/dashboard/", DashboardConsumer.as_asgi())]
________________________________________
十二、迭代建议（按优先级）
1.	MVP：SMA 金叉/死叉；单交易所；Paper 模式；1m K 线；Dashboard 实时；下单&成交表
2.	实盘：接入 Binance（现货）；API Key 加密；最小名义校验；手续费&滑点
3.	更多策略：突破、均值回归、动量；参数化
4.	风控：单笔风险、最大回撤、熔断、黑名单时段
5.	回测：统一策略接口跑历史数据，生成指标报告
6.	告警：异常订单/断连/大额浮亏推送（邮件/企业微信/Slack）
________________________________________
十三、快速运行步骤（本地）
python -m venv venv && source venv/bin/activate
pip install django channels["daphne"] channels-redis celery mysqlclient python-dotenv chartjs # ccxt 可选
django-admin startproject proj .
python manage.py startapp trading && python manage.py startapp strategies && python manage.py startapp realtime
python manage.py migrate && python manage.py createsuperuser
# 运行
daphne -b 0.0.0.0 -p 8000 proj.asgi:application   # 或 python manage.py runserver（开发）
celery -A proj worker -l info
celery -A proj beat -l info
________________________________________
十四、测试要点
•	用固定价差的 PaperBroker 单元测试下单、撮合、手续费、状态机流转
•	回放一段 BTC/USDT 历史 K 线，验证策略信号数量 & PnL
•	边界：最小名义限制、步长量化、断网/限频、部分成交、撤单失败重试
________________________________________
十五、风险提示
•	数字资产波动与交易所风险较高，默认开启 Paper（模拟）。
•	实盘前先小额资金、设置风控参数与熔断，留足缓冲与日志。
