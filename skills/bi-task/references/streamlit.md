# Streamlit 组件规范

## 主题

- **默认深色主题**：深色背景、KPI 指标条、图表卡片样式由模板全局 CSS 提供
- **切换浅色主题**：用户在 Streamlit 设置中切换主题时，文字颜色自动适配
- CSS 已内置 `[data-theme="light"]` 规则，无需手动处理主题切换逻辑
- 如需自定义主题，在 `bi_task_publish` 时传入 `theme_config` 参数

## 新增页面样式约束

新增分析页时必须遵守以下规则，避免样式与深空主题不兼容：

### 页面标题
- 页面标题用 `page_header("标题", "一行口径说明")`，禁止 `st.title()`、`st.header()`
- `page_header` 会在标题和内容之间保留间距，不要再手写分割线或占位元素
- 标题下方必须有一行 caption，说明数据范围、时间窗口、统计粒度或更新频率
- 一页只能有一个 H1；不要在每个图表上方重复页面标题

### 卡片标题
- 图表标题和说明放在卡片内部，由 `render_chart_row` 渲染
- 调用格式：`("标题", fig, "说明", "bar")`，第 4 项是图标类型或图标字符
- 没有明确语义图标时按图表类型回退：`bar` / `line` / `pie` / `treemap` / `funnel` / `gauge` / `table` / `sankey` 等；仍不知道则用 `◈`
- 也兼容旧的 `("标题", fig)` 和 `("标题", fig, "说明")`
- 不要先在卡片外写标题、再在卡片内写一遍标题

### 页面布局（render_bento）

页面内容用 `render_bento(blocks)` 按 12 栏布局，不要每个页面都写成“KPI + 两张一样大的图”。

```python
render_bento([
    {"kind": "kpi", "span": 12, "items": [...]},
    {"kind": "chart", "span": 8, "title": "...", "figure": hero_fig, "description": "...", "icon": "line"},
    {"kind": "chart", "span": 4, "title": "...", "figure": side_fig, "description": "...", "icon": "bar"},
    {"kind": "text", "span": 4, "title": "本期洞察", "body": "..."},
    {"kind": "table", "span": 12, "title": "明细", "data": df, "icon": "table"},
])
```

规则：
- 每页最多 1 个 `hero`（span 8 或 12）
- KPI 块使用 `span: 12`
- 支撑图使用 `span: 4` 或 `span: 6`
- 明细表使用 `span: 12`
- 没有图表数据时用 `text` / `table`，不要勉强画图
- 页面至少有一个主视觉、一个辅助分析、一个明细或洞察

### 背景与颜色
- 禁止硬编码浅色背景：不要写 `style="background: white"` 或 `style="background: #fff"`
- 禁止黑色/深灰文字：不要用 `color: #000`、`color: #333`
- 深色主题下文字自动为 `rgba(255,255,255,0.9)`，无需手动设色
- 如需高亮色，推荐 `#409eff`（蓝）`#00d4ff`（青）`#409eff80`（半透明蓝）

### 分割线
- 用 `st.markdown("<hr>", unsafe_allow_html=True)`，模板内置渐变分隔线
- 不要用 `st.divider()`（样式不统一）

### 图表布局
- 用模板内置的 `chart_cols(n_items)` + `render_chart_row(cols, charts)` 自动判定并排/独占
- 图表标题和说明放进 `charts` 元组，不要在外面单独写标题
- `st.plotly_chart(fig, use_container_width=True)` — 模板 Plotly 默认透明背景，不要手动设 `paper_bgcolor` 或 `plot_bgcolor`

### 组件
- `st.components.v2.component()` 返回可调用对象，调用时传 `data` 和 `key`
- 禁止传 `props`，每个实例需唯一 `key`

### KPI 卡片（kpi_row）

KPI 卡片必须用 `kpi_row` 一行渲染，**禁止连续直接调用 `kpi_card`**，否则每个卡片会独占一行。

```python
def kpi_row(cards: list):
    """Render up to 6 KPI cards in one row."""
    cards = [card for card in (cards or []) if card][:6]
    if not cards:
        return
    cols = st.columns(len(cards))
    for index, (col, card) in enumerate(zip(cols, cards)):
        with col:
            if index == 0:
                st.markdown(
                    '<div class="bi-kpi-row-marker"></div>',
                    unsafe_allow_html=True,
                )
            kpi_card(**card)
```

```python
# 所有 value / delta / hint / trend 必须来自真实查询结果，禁止写死示例数字
kpi_row([
    {
        "label": "销售额",
        "value": f"{sales_total:,.0f}",
        "delta": f"较上月 {sales_mom:+.1f}%",
        "hint": f"目标完成 {target_rate:.0f}%",
        "trend": sales_trend,
        "key": "kpi_sales",
    },
    {
        "label": "订单数",
        "value": f"{order_count:,.0f}",
        "delta": f"较上月 {order_mom:+.1f}%",
        "delta_positive": bool(order_mom >= 0),
        "trend": order_trend,
        "key": "kpi_orders",
    },
])
```

参数：
- `label`：指标名（如“销售额”）
- `value`：指标值（字符串，如 `"1,234,567"` 或 `"¥98.5万"`）
- `delta`：变化量（可选，**必须带对比基准**，如 `"较上月 +12.5%"`、`"vs 上周 -0.4%"`）
- `hint`：数字下方的描述小字（可选，如 `"vs 上月"`、`"目标完成 86%"`、`"TOP 渠道"`）
- `trend`：趋势数据（可选，数字列表，如 `[820, 910, 880, 1040]`），卡片底部自动画折线
- `color`：保留兼容参数，可忽略
- `key`：唯一标识，每个卡片必须不同，也用于稳定生成不同的强调色

**关键约束**：
- KPI 使用一整行指标卡：数字在上，标题和 `delta` 在下一行，`hint` 在最下方，白字，字号随卡片宽度自适应
- 卡片为透明底、无圆角、无边框；鼠标移到哪张卡片，哪张单独向上浮起，卡片内带跟随光，全部由模板 CSS 处理，不要手写
- 强调色按卡片 key 稳定变化，无需手写颜色
- 最多 6 个 KPI 卡片，必须用 `kpi_row` 一行展示
- `delta` 必须写清对比基准，禁止只写 `-0.4%`；没有对比数据时用 `hint` 说明口径
- 趋势按卡片独立判断：哪张 KPI 有真实序列就给哪张传 `trend=[...]`，其余可以省略，不需要每张都传
- 只有数字 delta 时可以传 `[上一期, 当前]`；模板也会从带涨跌语义的数字 delta 推导两点趋势，`累计`、`人均 15 单` 这类描述不会推导
- 所有 KPI 的 `value` / `delta` / `hint` / `trend` 必须来自真实查询结果，禁止写死示例数字
- `value` 是显示字符串，数字较大的先用 `format()` 或手动加千分位/单位，不要直接传原始数字
- 每个卡片 `key` 必须唯一（如 `kpi_sales`、`kpi_orders`）
- **`delta_positive` 必须是原生 `bool`，禁止传 `numpy.bool_`**（`numpy` 类型序列化 JSON 会丢数据）。计算得到的 `numpy` 数值必须转原生类型：`float(pct)`、`bool(pct >= 0)`
- 每个 KPI 独立判空，无数据时该卡片不加入 `kpi_row` 列表（禁止显示 `"--"` 占位）

```python
cards = []
df = kpis["sales"]
if not df.empty and df.iloc[0]["v"] is not None:
    cards.append({
        "label": "销售额",
        "value": f"{df.iloc[0]['v']:,.0f}",
        "color": "blue",
        "key": "kpi_sales",
    })
kpi_row(cards)
```

### 消息横幅
- 成功用 `st.success(...)`，警告用 `st.warning(...)`，错误用 `st.error(...)`，信息用 `st.info(...)`
- 空表 / 无数据用 `st.caption("暂无数据")`，不使用带底色的提示框
- 这些组件自动适配主题，禁止用 `st.markdown` 代替
