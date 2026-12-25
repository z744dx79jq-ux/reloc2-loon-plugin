# Reloc2 Loon 插件

Apple 网络定位改写（Reloc2 / CVE-2026-114015）的 Loon 分流插件。

## 前置
1. 服务端运行 reloc-revived（见 https://github.com/Reukix/Reloc2），仅绑 Tailscale 地址，勿暴露公网。
2. Loon 添加节点：`RELOC-HTTP = http, <服务端Tailscale IP>, 8463`
3. Loon 添加代理链：`RELOC-Revived = <Tailscale节点名>, RELOC-HTTP`
4. MITM hostname 不要包含插件里的 5 个域名。

## 使用
安装 Reloc2.plugin，策略选 RELOC-Revived。Safari 打开 `http://<服务端Tailscale IP>:8464/` 选点保存，
然后关定位服务 → 飞行模式（Wi-Fi/蓝牙全关）10 秒 → 关飞行模式 → 开定位服务。
仅改 Wi-Fi/基站网络定位，非 GPS；已修复 CVE 的系统（iOS 27.3.1+）不可用。
