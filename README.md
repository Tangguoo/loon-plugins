# Loon Loopback Plugin / Loon 回環插件

Local loopback (10.7.0.1 reflect) for Loon, used for sideload app refreshing (SideStore / LiveContainer) without a computer.

Loon 本機回環插件（10.7.0.1 reflect），用於免電腦側載續簽（SideStore / LiveContainer）。

---

## ⚠️ Read this first / 先看警告

- **Only works on Loon versions that still support IP Rewrite**, such as **TestFlight 3.5.4 (1027) or earlier**.
- **Loon 3.5.4 stable and newer removed IP Rewrite.** Importing this plugin there does nothing — loopback will not work, and there is no config workaround in new versions.
- Do not update Loon if you rely on loopback. TestFlight builds expire; plan ahead before yours does.
- This plugin only reflects 10.7.0.1 traffic back to the device itself. It does not provide any proxy node or unlock anything.

- **只適用於仍支援 IP Rewrite 的 Loon 版本**，例如 **TestFlight 3.5.4 (1027) 或更早**。
- **Loon 正式版 3.5.4 起已刪除 IP Rewrite。** 在新版導入這個插件沒有任何作用，回環不會生效，配置層面也沒有繞法。
- 依賴回環就不要更新 Loon。TestFlight 版有有效期，到期前要先想好替代方案。
- 這個插件只是把 10.7.0.1 的流量反射回本機，不提供任何節點，也不解鎖任何東西。

## 📋 Subscription link / 訂閱連結

Copy this link (tap the copy button at the top-right of the code block):

複製下面這條連結（點代碼塊右上角的複製按鈕）：

```
https://raw.githubusercontent.com/Tangguoo/loon-plugins/main/loopback.plugin
```

## 📥 How to import / 導入方法

1. Copy the subscription link above.
2. Open **Loon** → **Config** → **Plugin**.
3. Tap **+** in the top right and paste the link.
4. Enable **本機回環 10.7.0.1** in the plugin list.
5. Keep Loon connected and the phone on Wi-Fi / local network, then refresh your sideloaded apps (for example SideStore → My Apps → Refresh All). Success means the remaining days go back to 7.

<!-- -->

1. 複製上面的訂閱連結。
2. 打開 **Loon** → **配置** → **插件**。
3. 點右上角 **+**，貼上連結。
4. 在插件列表裡啟用 **本機回環 10.7.0.1**。
5. 保持 Loon 連接、手機連著 Wi-Fi／局域網，再刷新側載 app（例如 SideStore → My Apps → Refresh All）。天數回到 7 天就是成功。

## 🔧 What it does / 原理

```ini
[General]
include-tun = 10.7.0.1/32
ipv6-vif = off

[IP Rewrite]
10.7.0.1 = reflect
```

- `include-tun` pulls 10.7.0.1 traffic into Loon's TUN (the opposite of `bypass-tun`).
- `reflect` sends that traffic back to the device's own network stack, which is what SideStore / LiveContainer needs to talk to the local pairing service.
- `ipv6-vif = off` avoids IPv6 bypassing the loopback.

- `include-tun` 把 10.7.0.1 的流量拉進 Loon 的 TUN（與 `bypass-tun` 相反）。
- `reflect` 把流量反射回本機網路堆疊，SideStore / LiveContainer 就是靠這個和本機配對服務通信。
- `ipv6-vif = off` 避免 IPv6 繞過回環。

## ❓ Troubleshooting / 疑難排解

- **Imported but loopback does not work** — check your Loon version first. Stable 3.5.4+ and newer TestFlight builds (1031+) have no IP Rewrite; only TestFlight 1027 or earlier works.
- **Plugin shows a green letter icon instead of an avatar** — update the plugin subscription in Loon; the icon is loaded from the plugin metadata.
- **Refresh still fails** — confirm the plugin is enabled, Loon is connected, the phone is on Wi-Fi / local network, and manual Refresh All works before blaming the plugin.
- **Link returns 404** — make sure you copied the raw link above, not the GitHub page link.

- **導入了但回環沒作用** —— 先查 Loon 版本。正式版 3.5.4+ 和較新的 TestFlight（1031+）都沒有 IP Rewrite，只有 TestFlight 1027 或更早可用。
- **插件圖示是綠色字母不是頭像** —— 在 Loon 裡更新一下插件訂閱，圖示是從插件資訊載入的。
- **還是刷新失敗** —— 確認插件已啟用、Loon 已連接、手機連著 Wi-Fi／局域網，並先確認手動 Refresh All 本身能成功。
- **連結 404** —— 確認複製的是上面的 raw 連結，不是 GitHub 頁面連結。

## 🔗 Related / 相關項目

- [shortcut-auto-refresh](https://github.com/Tangguoo/shortcut-auto-refresh) — iOS Shortcut that refreshes LiveContainer + SideStore automatically every 2 days at 5:00 AM (iOS 27 built-in automation).
- [shortcut-auto-refresh](https://github.com/Tangguoo/shortcut-auto-refresh) —— 每 2 天早上 5 點自動刷新 LiveContainer + SideStore 的捷徑（iOS 27 內建自動化）。
