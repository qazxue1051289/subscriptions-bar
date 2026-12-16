# Subscriptions · 订阅提醒

## 中文

菜单栏订阅提醒：把视频会员、云服务器、域名等续费记下来，菜单栏显示最近到期的一项，面板按到期分组、显示每项的剩余价值，并统计月均/年支出，提前 7、3、1 天和到期当天发本地通知。面板底部可选提醒检查间隔（手动 / 1 小时（默认）/ 6 小时 / 12 小时，存在本机，旧数据默认 1 小时）；选手动时只在点菜单栏「刷新」时检查，手动刷新不受间隔限制；跨过午夜后无论间隔多久都会检查一次并更新天数。不联网、无账号，数据只存本机。

**用法**：下载 `subscriptions.bar` 双击安装。面板里填名称、关联账号（选填，记这个会员绑的邮箱/手机号，同名订阅靠它区分）、渠道/网址（选填，官网/App Store/店名/续费网址/实体地址，网址在列表里点开直达）、开始日期（选填，多年期或提前续费时填上剩余价值才准）、到期日、价格、币种、周期、分类、类型和续费方式即可添加；开始日期和到期日都可直接手动输入（如 `2028-01-06`，也认 `2028/1/6`），或点旁边日历选，选几年后的日期不用一个月一个月翻。搜索可按名称、关联账号或渠道/网址搜，列表和到期通知都会显示账号与渠道/网址。行内 ··· 菜单可编辑、续费、删除；可导入/导出 CSV。自带示例数据，一键清空。

**v1.5.9**：新增选填「购买渠道」（官网/App Store/店名）和「网址/地址」（续费网址列表点开直达、实体地址只显示），列表显示、可搜索、CSV 导入导出带列、通知带渠道，旧数据自动补空值。

**v1.5.8**：图标改 48 全幅纯色红底（去掉渐变，任务栏不再空白）。

**v1.5.7**：窗口模式声明补齐（置顶/关闭按钮）。

**v1.5.6**：去掉代码注释中的品牌提及，无功能变化。

**v1.5.5**：新图标（圆角方形红蓝底、白日历带勾，标题旁同步显示）；顶部「收起 / + 添加订阅」按钮加大，行内按钮不变；提醒检查间隔可选手动 / 1 / 6 / 12 小时（默认 1 小时），手动刷新绕过间隔，跨午夜必查必更新。

**v1.5.4**：新增选填「开始日期」（手动输入 + 日历，编辑可改，CSV 带列、旧格式兼容，旧数据默认空）；剩余价值填了开始日期按真实周期算，没填且剩余超过一个周期时如实算、不再封顶成「已用免费」。

**v1.5.3**：每行 ··· 菜单都有「编辑」（含示例项，编辑保存后示例转为正式订阅）；详情/账号/金额完整换行显示，不再省略截断。

**v1.5.2**：日期简化为手动输入 + 日历按钮（去掉和输入框重复的年份/月份下拉与快捷按钮）；新增「关联账号」字段（邮箱/手机号，选填），列表显示、可搜索、CSV 导入导出带上、通知带账号，旧数据自动补空值。

**v1.5.1 修复**：到期日支持手动输入（此前日历只能逐月翻，选远期日期很麻烦）。

**v1.5.0 新增**：

- 周期补全：每周、每月、每季、每年、自定义天数、一次性
- 币种补全：人民币、美元、欧元、港币、日元、英镑、台币、韩元、澳元、加元、新加坡元
- 分类标签：会员 / VPS / 域名 / 软件 / 其他，可按分类筛选
- 剩余价值：每项显示剩余价值与已用价值（续费价 × 剩余天数 ÷ 周期天数）
- CSV 导入：可读回导出的文件（兼容旧版 6 列格式），格式不对的行跳过并报数
- 搜索排序：按名称搜索，按到期 / 价格 / 名称排序
- 试用期提醒：试用结束前单独通知「不想续费记得取消」，和续费提醒区分
- 自动续费标记：区分自动扣款与手动续费，通知里写明

旧版本存的数据升级后自动补默认值，不会丢。

## English

A menu-bar dashboard for subscription and renewal reminders — with no
network, no account, no key, and no data leaving your machine. The menu bar
shows the nearest renewal (e.g. "⏰ 3天 · 视频会员", trial endings as
"⏰ 试用 3天 · …", or a warning when something is due today or overdue).
The panel groups renewals by date — overdue, due today or within seven
days, and later — shows each item's remaining and used value
(from the real start-to-due period when a start date is set; otherwise
price × days left ÷ cycle days, uncapped beyond one cycle), and totals monthly and yearly spend
per currency. The reminder-check interval at the
bottom of the panel is selectable — manual, 1 hour (default), 6 or 12
hours — stored locally (old data defaults to 1 hour); manual checks only
on Refresh from the menu-bar menu, a manual refresh always bypasses the
interval, and crossing local midnight always triggers one check and
refreshes the day counts. Local notifications arrive 7, 3 and 1 days before a
renewal and on the due date; trial reminders say to cancel if you do
not want to pay, and auto-renew items say they charge automatically.

To add a subscription, enter its name, linked account (optional — the
email or phone the membership is bound to, so same-name items stay
distinguishable), purchase channel (optional — official site / App
Store / shop name, so you know where to renew), link/address
(optional — a renewal-page URL opens from the list; a physical shop
can be plain address text), start date (optional; set it for multi-year or
prepaid-early items so remaining value is exact), renewal date (both
dates type directly, e.g. `2028-01-06` or `2028/1/6`, or pick from the
calendar beside them — no more paging month by month for far-off
dates), price, currency
(CNY, USD, EUR, HKD, JPY, GBP, TWD, KRW, AUD, CAD, SGD), cycle
(weekly, monthly, quarterly, yearly, custom days, or one-off), category
（会员 / VPS / 域名 / 软件 / 其他）, type (renewal or trial) and renewal mode
(manual or auto-renew). Search by name, linked account or purchase channel, filter by category, and sort by
due date, price or name from the toolbar. Open the ··· menu to edit,
renew (advance one cycle; renewing a trial converts it to paid) or
delete an item.

Export CSV saves the full list as UTF-8 with BOM (Excel on Windows opens
the Chinese correctly). Import CSV reads that file back — older
6-column exports too — skipping and counting malformed rows, so moving
to a new machine does not mean re-typing everything. Both are one-off
local file dialogs, not a sync. Data stored by older versions is
upgraded in place with defaults; nothing is lost.

## Privacy

This is the point of the board:

- Your data lives in the dashboard instance's own local storage on your
  machine. It is never written into the `.bar` file, never uploaded, never
  synced anywhere.
- The `.bar` ships with **sample data only** (generic names like 视频会员
  and 云服务器， clearly marked 示例）. One tap on 清空示例数据 removes all
  of it; what you add afterwards exists only on your machine.
- If this board is published to a registry, the registry copy contains the
  samples and nothing else. Your own list never leaves your device.
- Reminders are local desktop notifications. No bot, no cloud service, no
  network at all — the board declares no network permissions. The only
  shell use is opening a renewal URL you typed yourself, when you tap it.

## Money

Each item has an amount, a currency and a cycle. Monthly totals convert
every cycle: weekly × 52/12, monthly × 1, quarterly ÷ 3, yearly ÷ 12,
custom days by length. Yearly total = monthly × 12. One-off items are
listed with their amount but do not count into the recurring totals.
Amount 0 means free / no charge. Remaining value uses the real
start-to-due period when a start date is set; otherwise price × days
left ÷ cycle days, measured against the actual period ending on the
due date and uncapped when more than one cycle remains (used value is
then unknown and shown as such, never as free).

## Install

Download `subscriptions.bar` and double-click it, or install it from
[Awesome.Metrix.Bar](https://awesome.metrix.bar/dashboards/subscriptions).
No key, no login, no setup.

## Previews

![Panel list, light](previews/preview-light.png)
![Panel list, dark](previews/preview-dark.png)

## Version history

- **1.5.9** — Optional purchase channel (official site / App Store /
  shop name) and link/address (renewal URL opens from the list,
  plain address text just shows); shown in the list, searchable, in
  CSV import/export and in notifications. Old data defaults to empty.

- **1.5.6** — Removed a brand mention from a code comment; no
  functional change.
- **1.5.5** — New icon (rounded red/blue square, white calendar with a
  check, also beside the panel title); larger top-row buttons
  （收起 / + 添加订阅； inline row buttons unchanged); selectable
  reminder-check interval (manual/1h/6h/12h, default 1h), manual Refresh
  bypasses it, and crossing midnight always checks and updates.
- **1.5.4** — Optional start date (typed or calendar, editable, in CSV
  with old-format import compatibility, empty by default on old data);
  remaining value uses the real start-to-due period when set, and no
  longer caps at one cycle (multi-year items showed "used: free").
- **1.5.3** — Edit on every row menu (samples too; saving an edited
  sample turns it into a real item); detail/account/amount wrap in full
  instead of truncating.
- **1.5.2** — Date entry simplified to type-it + calendar button
  (year/month dropdowns and jump buttons removed as duplicates); new
  optional linked-account field (email/phone) shown in the list,
  searchable, in CSV import/export and in notifications. Old data
  upgrades in place.
- **1.5.1** — Date can be typed manually (2028-01-06); the calendar
  alone only paged one month at a time.
- **1.5.0** — Weekly/quarterly/custom cycles; 11 currencies; categories
  with filter; remaining value per item; CSV import (reads back exports,
  old format too); search and sort; trial-end reminders; auto-renew flag.
  Old stored data upgrades in place.
- **1.4.1** — Bilingual title and description, Chinese first.
- **1.2.1** — Panel material changed from glass to solid, so it looks the
  same everywhere (glass is translucent and the desktop wallpaper showed
  through).
- **1.2.0** — Compact layout: row and toolbar actions are small tappable
  text instead of large native buttons (the platform's Button has no size
  option), so more subscriptions fit on screen.
- **1.1.0** — Collapsible add form; two-line rows (the fixed-width column
  used to clip the renew/delete buttons); CSV export via save dialog;
  cycle dropdown and default date fixed.
- **1.0.0** — First release.

## License

MIT. See [LICENSE](LICENSE).

- **1.5.7**：面板图标改图片渲染不再黑方块，窗口图标补尺寸

**v1.5.10**：购买渠道与网址/地址合并为一个「渠道/网址」选填字段（旧数据自动合并，CSV 兼容旧双列）；图标改命名图标 ri:calendar-check-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

- **1.5.10** — Purchase channel and link/address merged into one channel/link field (old data auto-merged, CSV still reads old two columns); named ri:calendar-check-line icon and frameless window (hover pin/close, like Speedtest).

**v1.5.11**：列表高度 320→560，最远到期的订阅不再被折叠在下方看着像漏项（「全部」里其实有，只是要滚动）。

- **1.5.11** — List height 320→560 so furthest-due items no longer hide below the fold looking missing in All.
