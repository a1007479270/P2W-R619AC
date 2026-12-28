# P2W-R619AC ImmortalWrt 自用固件编译

本项目用于通过 GitHub Actions 自动化编译 **竞斗云2.0 R619AC (P2W-R619AC)** 路由器的 ImmortalWrt 固件。这是一个为自用量身打造的优化项目，并同步支持最新的 ImmortalWrt 25.12 稳定分支与 Master 滚动开发主干。

![image-20260425222841540](assets/image-20260425222841540.png)



## 🏮 固件默认配置

刷入固件后，请参考以下默认配置进行路由器的初始化设置：

- **后台地址**: [192.168.2.1](http://192.168.2.1)
- **管理账号**: `root`
- **管理密码**: 无密码 *(为了安全，请在初次直接登入后自行设定密码)*
- **Wi-Fi 名称**: `ImmortalWrt` 或 `OpenWrt`
- **Wi-Fi 密码**: 无密码



## 🌟 特色集成与优化

在原版 ImmortalWrt 基础上，固件额外包含了以下自用优化与定制调整：

- 🎨 **默认主题优化**：将默认相对基础的 Bootstrap 主题直接替换为更现代、美观的 **Argon** 主题。

- 🛡️ **DNS 增强机制**：集成 [SmartDNS](https://github.com/pymumu/smartdns)（`smartdns` + `luci-app-smartdns`）与增强版 `dnsmasq-full`，支持多上游 DNS 并行查询与测速优选，解决 DNS 污染并兼顾国内直连解析速度。

- 🌐 **本地化与小优化**：拉取最新的中文化默认设定包，固件名称编译时自动打上时间戳前缀，方便版本控制。

- 🔗 **frpc（内网穿透）**：集成了 frp 客户端，支持自定义配置，实现内网设备的远程访问。

- ⬆️ **固件在线更新检测（ghfu）**：内置 [luci-app-ghfu](https://github.com/smallprogram/openwrt-ghfu)，已预置检测本仓库 Releases，在网页端即可一键检查新版本、下载并升级（默认保留配置），无需手动刷机。

- 🔐 **WireGuard（VPN）**：集成 WireGuard 内核模块、`wg` 命令行工具及 LuCI 管理界面，可快速搭建高性能加密隧道。

- 🧣 **Tailscale（异地组网）**：内置 Tailscale 客户端及 LuCI 管理界面，基于 WireGuard 的零配置组网，登录账号即可实现异地设备互联与 ACL 访问控制。

- ⚡ **EasyTier（异地组网）**：集成 EasyTier 官方客户端及 LuCI 界面，支持去中心化 P2P 组网、内网穿透与多链路自动择优。

- 🌍 **ddnsgo（动态 DNS）**：内置 ddnsgo，实现公网 IP 变化时自动更新域名解析。

- 🖨️ **910nd（打印机）**：添加了 910nd 打印机插件，支持通过 USB/网络打印机直接打印。

- 🧩 **自用LuCI 插件**：集成了 Lucky、网络设置向导、高级设置、计划任务，以及上网时间控制等。

  

## 📦 插件占用空间排序（瘦身参考）

> 数据口径：ImmortalWrt 25.12.2 官方 apk 仓库中对应包的 **压缩后大小**，写入 squashfs 后实际占用约为该值的 1.8～2 倍。
> 当前固件（Release `R619AC-IMM25.12-2026.12.28-1857`）：`sysupgrade.bin` 96.48 MB、`factory.ubi` 100.0 MB；128 MiB UBI 分区，overlay 余量约 20 MB。

### 按单包体积排序

| 排名 | 包名 | apk 大小 | 用途 / 归属 | 瘦身建议 |
| --- | --- | --- | --- | --- |
| 1 | `sing-box` | 14.7 MB | PassWall 代理内核 | 与 OpenClash 功能重叠，不用 PassWall 可删 |
| 2 | `xray-core` | 10.9 MB | PassWall 代理内核 | 同上 |
| 3 | `tailscale` | 10.8 MB | Tailscale 组网本体 | 与 EasyTier/WireGuard 按需二选一 |
| 4 | `luci-app-openclash` | 8.0 MB | OpenClash 面板（含内核与脚本） | 与 PassWall 二选一即可 |
| 5 | `v2ray-plugin` | 5.9 MB | PassWall 依赖 | 随 PassWall 一起精简 |
| 6 | `frpc` | 5.7 MB | 内网穿透客户端 | 不用可删；未配置时会每 5 秒重连报错 |
| 7 | `ddns-go` | 4.2 MB | 动态 DNS | 不用可删 |
| 8 | `geoview` | 2.8 MB | GeoIP / GeoSite 数据（PassWall 依赖） | 随 PassWall 一起精简 |
| 9 | `haproxy` | 1.6 MB | 负载均衡（PassWall 可选依赖） | 随 PassWall 一起精简 |
| 10 | `libruby3.4` + `ruby-*` | 合计约 1.6 MB | PassWall 面板依赖（10 个小包） | 随 PassWall 一起精简 |
| — | `lucky` / `easytier` 等第三方二进制 | 约 3～6 MB 量级 | 来自 sirpdboy / EasyTier 仓库 | 按需取舍 |

**按套件合并看**：PassWall 整套（`sing-box` + `xray-core` + `v2ray-plugin` + `geoview` + `haproxy` + `ruby-*`）约 **36 MB 安装包**，是固件中最大的可瘦身项；与 OpenClash 功能高度重叠，二者保留其一即可省出 30 MB 以上。

系统必需部分（`kernel` + 约 100 个 `kmod-*` + 无线固件 + `wpad-openssl`）约 10～15 MB，不建议改动。

### 如何增删插件

- 官方源插件：修改 `R619AC-25.12.config` 中对应的 `CONFIG_PACKAGE_<包名>=y`，删掉或改为 `# CONFIG_PACKAGE_<包名> is not set`。
- 第三方插件：修改 `diy-part2.sh` 中的 `git clone` 接入段落，并同步删除 `R619AC-25.12.config` 中的对应 `CONFIG_PACKAGE_*` 与校验循环里的目录项。
- 改完推送后手动触发 `Build R619AC-IMM25.12-IM` 重新编译即可。

### 在路由器上精确查看占用

```sh
# 按实际安装字节数列出前 30 个包
grep -E '^(P|I):' /lib/apk/db/installed | paste - - | sort -k2 -nr | head -30

# 查看 overlay 剩余空间与大文件
df -h /overlay
du -ah /usr/bin /usr/sbin /usr/lib | sort -rh | head -20
```

## 🛣️ 国内外分流（PBR + WireGuard）

固件已集成官方源 `pbr` + `luci-app-pbr`（含中文界面），并预置了：

- `/etc/config/pbr`：已启用；两条策略依次为「国内 IP → `wan`」「其余流量 → `wg0`」；`strict_enforcement='0'`（WG 未连上时国外流量不会断网）。
- `/etc/pbr/china_ipv4.txt`：预置 4302 条中国大陆 IPv4 网段，开机即用，不依赖联网拉取。

### 使用步骤

1. 在「网络 → 接口」建好 WireGuard 客户端接口，`AllowedIPs` 填 `0.0.0.0/0`，但**务必取消勾选「Route Allowed IPs」**（高级设置里）——否则 WG 会往主表写入默认路由，抢走全部流量，分流失效。
2. 「防火墙 → 区域 → `wan` → 覆盖的网络」勾选你的 WG 接口（如 `wg0`），否则国外流量无法转发。
3. 如果你的 WG 接口名不是 `wg0`，在「服务 → Policy Based Routing」把 `Other traffic via WG` 策略的接口改为实际名称，或编辑 `/etc/config/pbr` 后执行 `/etc/init.d/pbr restart`。
4. DNS 建议配合分流：国内域名用国内 DNS、国外域名用 WG 对端 DNS（可用已集成的 SmartDNS / chinadns-ng 配置双上游），否则「国外域名解析到国内 CDN IP」会导致分流不准。

### 更新国内 IP 表与验证

```sh
# 更新国内 IPv4 网段列表并重载 pbr
curl -fsSL https://ispip.clang.cn/all_cn.txt -o /etc/pbr/china_ipv4.txt
/etc/init.d/pbr restart

# 查看策略路由与 nft 规则
ip rule
nft list ruleset | grep -i pbr

# 分别测试国内/国外出口 IP
curl -4 https://myip.ipip.net
curl -4 https://ipinfo.io/ip
```

如需防止 WG 断开时国外流量泄漏到国内出口，把 `/etc/config/pbr` 中 `strict_enforcement` 改为 `'1'` 即可（kill switch）。

## 🚀 自动编译策略

系统设置了十分灵活的自动化编译机制：

1. **版本支持**:
   - 提供了基于 `ImmortalWrt 25.12` 稳定分支的工作流。
   - 提供了基于 `ImmortalWrt Master` 分支的滚动更新工作流。
2. **触发方式**:
   - 📅 **定时构建**: `25.12` 工作流默认每月的 28 日自动执行构建并发布。
   - 🖱️ **手动触发**: `Master` 与 `25.12` 工作流都支持在 `Actions` 页面手动运行，且支持勾选 tmate 进入 SSH debug 模式。



## 📥 获取与下载固件

所有编译成功的固件都会自动打包发布至本仓库的 **[Releases](../../releases)** 页面中。
为节省空间资源并保持清爽，系统每次发布时都会自动清理旧历史遗留，仅保留最近的 **6 个最新 Release 版本**。

---

> **致谢 & 声明**:
> 大量编译脚本逻辑源自于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 项目。
> 源码底包基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) 团队的贡献。



## 📚 资源链接

- 最新 opboot: [opboot-p2w-r619ac-nor-v1.1.2-3d5736d.img](https://github.com/vbskycn/immortalwrt-src/releases/download/P2W-R619AC/opboot-p2w-r619ac-nor-v1.1.2-3d5736d.img)
- 128M 底包: [openwrt-ipq40xx-p2w_r619ac-128m-squashfs-nand-factory.ubi](https://github.com/vbskycn/immortalwrt-src/releases/download/P2W-R619AC/openwrt-ipq40xx-p2w_r619ac-128m-squashfs-nand-factory.ubi)
