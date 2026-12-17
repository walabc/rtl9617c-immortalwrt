# pon-aio-hp 变体（PT1500-H10 / RTL9617C + homeproxy 修复版）

## 组成

- 主树：`crysister/rtl9617c-immortalwrt`（ImmortalWrt，Linux 6.18.64，已内置 rtl9617c feed）
- 设备：`youhua_pt1500_h10_2p5g`（1×2.5G + 3×GE，无 WiFi，FXS 不启用）
- 代理：`luci-app-homeproxy` + `sing-box`，对它施加 `patches/homeproxy/001-walabc-homeproxy-fixes.patch`
- 协处理器：`rtl9617c-pe-offload` + `luci-app-rtl9617c-pe`（替代高通 NSS）
- 其余：easytier、lucky、fullcone、BBR、IPv6

## homeproxy 修复版来源

`walabc/homeproxy` 的三个修复分支（base = immortalwrt/homeproxy master）：

| 分支 | commit | 内容 |
|---|---|---|
| `fix/dns-hijack-order` | `8bc1fce2b57c4b08a08fc470f1934a8f0d93dc4e` | DNS 劫持等 sing-box 端口就绪后再接管；新增 `dns_hijack_wait.sh` |
| `fix/hy2-mport` | `84c30427b33399a9a0ccb128a176d76bc42392f0` | hysteria2 `mport` → `server_ports` |
| `fix/subscription-allow-insecure` | `2314c4da8311320256e69fbbde0c20fdaaa2b317` | 订阅拉取尊重 `allow_insecure` |

三个分支合并无冲突；生成补丁时把 `root/` 前缀改写为
`applications/luci-app-homeproxy/root/`，以便直接打在 `feeds/luci` 上。
已验证可干净应用于 `immortalwrt/luci` 的 `master` 与 `6839c87`（构建树 pin 的 commit）。

补丁应用位置（在 `openwrt` 目录下）：

```sh
git -C feeds/luci apply ../../patches/homeproxy/001-walabc-homeproxy-fixes.patch
```

断言（缺失即失败）：

```sh
grep -q 'dns_hijack_wait.sh' feeds/luci/applications/luci-app-homeproxy/root/etc/init.d/homeproxy
grep -q 'wGET(url, user_agent, allow_insecure)' feeds/luci/applications/luci-app-homeproxy/root/etc/homeproxy/scripts/homeproxy.uc
grep -q 'server_ports' feeds/luci/applications/luci-app-homeproxy/root/etc/homeproxy/scripts/update_subscriptions.uc
```

## 文件

| 路径 | 作用 |
|---|---|
| `packages.append` | target 与软件包选择 |
| `files/etc/homeproxy/ruleset/*.srs` | 本地规则集（homeproxy 修复版读本地 srs） |
| `files/etc/sysctl.d/13-default-qdisc.conf` | BBR 配套 `fq` |
| `files/etc/uci-defaults/99-pon-aio-hp` | 主机名/时区/qdisc 首启设置 |

## 默认网络与 IPTV（当前版本）

- `lan1 lan2 lan3` 在 `br-lan`（普通上网 + WiFi 接入）
- `lan4` 为 IPTV 专用口，与 `pon0.3300`、`pon0.4075` 一起桥接到 `br-iptv`（dedicated / L2 HW）
- `pon.iptv.mode=dedicated`，`upstream_pcp=5`，两个 VLAN 的 `egress_qos_mapping` 均为 `0:5…7:5`
- `br-iptv` 关闭 IGMP snooping；`pon0.3300` isolate + multicast_router=2；`pon0.4075` isolate + learning=0 + unicast/broadcast flood=0 + multicast_router=0
- `udpxy`、`luci-app-udpxy`、`luci-i18n-udpxy-zh-cn` 已安装；因为当前为 L2 专用口模式，udpxy 默认 `disabled=1`，可在 LuCI 手动启用（切回 L3 时用）
- Lucky、EasyTier 默认停用（`enabled=0`），保留安装与配置
- homeproxy IPv6 支持等用户配置由用户自行在 LuCI 设置，固件默认不写入
