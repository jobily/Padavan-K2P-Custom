# Padavan-K2P-Custom
Padavan-K2P-Custom（精简版）
基于 yer2018/Padavan-K2P（上游为 fightroad/Padavan-KVR）的 K2P 定制构建，通过 GitHub Actions 云端编译（工作流：.github/workflows/Build-Padavan-K2P-custom.yml）。
定制内容
1. 定时网络唤醒（WOL）：内嵌补丁在“系统管理 → 服务”增加“定时唤醒 (WOL)”开关、目标 MAC、Cron 表达式；保存后在 /etc/storage/cron/crontabs/<用户名> 写入带 #wol_sched 标记的 ether-wake -i br0 <MAC> 任务，重启/重载 cron 时自动重建。
2. 后台账号密码修改：保留原“系统管理 → 系统”中修改后台账号密码的 UI。
3. 精简裁剪（相对原项目1）：
  - 移除科学上网类：Shadowsocks、V2Ray、Xray、Trojan、SS-Obfs、SS-Server；
  - 移除 FRP 内网穿透：FRPC、FRPS、NPC；
  - 移除 AliDDNS（阿里云动态域名）；
  - 保留 ZeroTier（CONFIG_FIRMWARE_INCLUDE_ZEROTIER=y），并在编译前自动将内置版本由 1.10.2 升级为 1.10.6（上游仓库 trunk/user/zerotier/ 已自带 ZeroTierOne-1.10.6.tar.gz，原有 5 个补丁可全部直接应用）；
  - 保持 IPv6 开启（CONFIG_FIRMWARE_ENABLE_IPV6=y）。
4. IP-MAC 绑定：使用 Padavan 原生能力（无需额外补丁）——内部网络(LAN) → DHCP 服务器 中开启“手动指定 IP 的 DHCP 列表”填写 MAC/IP/主机名，再开启“启用静态 ARP 绑定”（dhcp_static_x=1 + dhcp_static_arp=1，由 rc/services_ex.c 生成静态 DHCP 与 arp -s 永久绑定）。
编译与发布
- GitHub 仓库 Actions 页面手动触发 Build-Padavan-K2P-Custom（workflow_dispatch）。
- 产物发布到 Release：K2P-custom_<日期>.trx。
- 防呆校验：工作流在生成 .config 后会检查 ZeroTier/IPv6 为 y、上述移除项均为 n，不满足则直接失败。
刷机与备份
- 当前路由器：192.168.6.1，Padavan 3.4.3.9（K2P）。
- 刷机前请通过“系统管理 → 设置备份”导出 Settings_<产品名>.CFG 与 Storage_<产品名>.TBZ；刷机后可在同一页面恢复配置（IPv6、ZeroTier、WOL、DHCP 绑定均在 nvram/自动生成，恢复后自动生效）。
