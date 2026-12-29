# 当前固件配置

本文件只记录当前固件配置基准，不含历史变更记录。

## 当前配置

- 上游：fxfall/ZWRT `next` 分支（每次构建实时拉取，整轮统一 commit）
- 代理：仅 OpenClash（LuCI「服务 → OpenClash」），内置 Mihomo(Meta) 内核；`vernesong/OpenClash` core 分支 `master/meta/clash-linux-arm64.tar.gz` 预编译内核随固件内置到 `/etc/openclash/core/clash_meta`，刷机后离线可直接启动
- 主题：Lusion（默认，玻璃拟态风格；每次编译同步 `cheneylaw/luci-theme-lusion` `main` 最新，build-info.txt 记录 `LUSION_SHA`；不可用时自动降级系统默认 bootstrap/argon）
- 中文界面与基础工具：`luci`、`luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn`、`luci-app-ttyd`、`curl`、`ca-bundle`
- IPTV / 媒体：`xupnpd` + `luci-app-xupnpd`、`luci-app-udpxy`、`luci-app-zte-iptv`
- ZTE 功能：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-fwupdate`、`luci-app-zte-oc`（NPU / CCI / NPPT 频率调节，LuCI「系统 → NPU / CCI 频率调节」，默认关闭带 20 秒回滚；full 与 lite 均编入）
- SQM 应用规则库：`files/etc/sqm-npu/oaf.db` 随固件内置到 `/etc/sqm-npu/oaf.db`（M-OS 26.12.08 ZOAF v2，887 应用 / 1466 条域名规则 / 16 分类，由上游 `compile-oaf-db.py` 逐字节可复现），启用七层应用识别与 Q0–Q7 队列划分；SHA256 记入 `build-info-*.txt` 的 `OAF_DB_SHA`
- 去广告：`adguardhome` + `luci-app-adguardhome`（AdGuard Home 官方 v1.0.3 arm64 预编译二进制 + LuCI「服务 → AdGuard Home」界面；UCI 默认 `enabled=0`，启用时接管 DNS 53 端口）
- 运维：`luci-app-lumen`
- 流量监控 / 家庭网络 / 运维：`luci-app-nlbwmon`（流量图表）、`luci-app-arpbind`（IP/MAC 绑定）、`luci-app-autoreboot`（定时重启）、`luci-app-filemanager`（网页文件管理）
- Mesh 主控（仅 full）：`zmeshd` + `luci-app-zmesh`（LuCI「网络 → Mesh Network」，`TARGET_zte` 下默认编入 RoomPON + `zte_oem`，可纳管原厂 ZTE FTTR 从机；首次启动由 `91_zmesh_default_off` 默认关闭，需时手动启用）；**lite 精简版不含 zmeshd / luci-app-zmesh**
- Mesh 替代：`plugins.conf` 用 `-prplmesh`、`-prplmesh-helper` 强制关闭上游板级 `DEVICE_PACKAGES` 默认包，由 zmeshd 替代，并在 `make defconfig` 后反向校验
- 机型专属：G7615V2 与 G7615 的 **full 全插件版** 加 `luci-app-zte-fttr`（FTTR 下行与光拓扑管理，依赖 `zte-fttrd`）；F7005TV3 不加，lite 精简版均剔除 `luci-app-zte-fttr` + `zte-fttrd`（上游 G7615V2 板级默认带这两个包，lite 显式 `not set` 关闭）
- 双变体编译：每机型每次同时产出 **full 全插件版** 与 **lite 精简版** 两套固件；lite 按 `plugins-lite.exclude.conf` 从 full 中剔除 `xupnpd`、`luci-app-xupnpd`、`luci-app-udpxy`、`luci-app-lumen`、`luci-app-zte-fttr`、`zte-fttrd`、`zmeshd`、`luci-app-zmesh` 共 8 项（workflow 对剔除项显式写 `# CONFIG_PACKAGE_xxx is not set`，覆盖板级默认 y）
- 编译顺序（长久有效）：先 lite 后 full，机型按 **G7615 → G7615V2 → F7005TV3**（由 workflow `prepare` 固定矩阵顺序）
- 本地补丁：`zte_g7615v2` 电信版 DTS 灯位修正（#414，电源 `gpio1.6` / 无线 `gpio1.13` / WPS `gpio0.6`）
