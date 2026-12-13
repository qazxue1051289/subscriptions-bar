# Subscriptions · 订阅提醒 for Metrix.Bar

A menu-bar dashboard for subscription and renewal reminders — with no
network, no account, no key, and no data leaving your machine. The menu bar
shows the nearest renewal (e.g. "⏰ 3天 · 视频会员", or a warning when
something is due today or overdue). The panel groups renewals by date — overdue,
due today or within seven days, and later — and shows monthly and yearly
totals per currency. Local notifications arrive 7, 3 and 1 days before a
renewal and on the due date.

To add a subscription, enter its name, renewal date, price, currency
(CNY or USD) and cycle (monthly, yearly or one-off). Collapse the form to
see more renewals. Open the ··· menu and choose 续费 to advance a monthly
or yearly renewal by one cycle (January 31 renews to February 28). To
remove a subscription, choose 删除 and then 确认删除.

Export CSV saves the current list as a UTF-8 CSV (with BOM, so Excel on Windows opens Chinese
correctly) to a location you pick in a save dialog — a one-off export, not
a sync.

## Privacy

This is the point of the board:

- Your data lives in the dashboard instance's own local storage on your
  machine. It is never written into the `.bar` file, never uploaded, never
  synced anywhere.
- The `.bar` ships with **sample data only** (generic names like 视频会员
  and 云服务器, clearly marked 示例）. One tap on 清空示例数据 removes all
  of it; what you add afterwards exists only on your machine.
- If this board is published to a registry, the registry copy contains the
  samples and nothing else. Your own list never leaves your device.
- Reminders are local desktop notifications. No bot, no cloud service, no
  network at all — the board declares no network permissions.

## Money

Each item has an amount, a currency and a cycle. Monthly total = monthly
items + yearly items / 12; yearly total = yearly items + monthly items ×
12. One-off items are listed with their amount but do not count into the
recurring totals. Amount 0 means free / no charge.

## Install

Download `subscriptions.bar` and double-click it, or install it from
[Awesome.Metrix.Bar](https://awesome.metrix.bar/dashboards/subscriptions)
once it is listed there. No key, no login, no setup.

## Previews

![Panel list](previews/preview-1.png)
![Add form](previews/preview-2.png)

## Version history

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
