# Shizuku 无线调试启动排查

适用：Android 11+ 无 root，用 Shizuku「通过无线调试启动」，即日常不依赖电脑
（实测机型 Android 13 / realme GT Neo2 / Shizuku 13.6.0.r1086）。

## 症状对照

| 现象 | 含义 |
| --- | --- |
| 点「启动」后无反应 / 提示连接失败 | 多为配对失效，看 `logcat` 是否有下面的证书错误 |
| `SSLV3_ALERT_CERTIFICATE_UNKNOWN` | adbd 不信任 Shizuku 当前证书，**配对已失效** |
| 一直停在「正在搜索无线调试服务」 | mDNS 没发现 `_adb-tls-connect._tcp`，见「搜索不到」一节 |
| 显示「Starting with wireless adb in port …」后卡住 | starter 已连上 adb，但 `shizuku_server` 没起来或以 shell 身份被杀 |

关键日志（Shizuku 进程，`System.err` 标签）：

```text
javax.net.ssl.SSLProtocolException: Read error: ...
error:10000416:SSL routines:OPENSSL_internal:SSLV3_ALERT_CERTIFICATE_UNKNOWN
	at rikka.shizuku.U0.b(SourceFile:33)
	at rikka.shizuku.Qs.j(SourceFile:33)
	at rikka.shizuku.Q4.h(SourceFile:6)
```

同时 adbd 侧会有 `host-xx: offline` / `destroying transport`。这不是 Wi-Fi、版本、
权限或 Shizuku 自身的问题，重装 Shizuku 也不一定有用，**重做配对即可**。

## 首次配对（关键：配对码在通知栏输入）

Shizuku 13.x 的配对码**不在 App 内输入**，而在 Shizuku 的通知里输入。主界面
「配对」和「启动」是两个按钮，只点「启动」永远配不上。

1. 打开 Shizuku，点 **「配对」**（不要点「启动」）；允许 Shizuku 通知。
   此时通知栏会出现 Shizuku 通知：「已找到配对服务」+「输入配对码」按钮。
2. 进入 开发者选项 → 无线调试，点 **「使用配对码配对设备」**，记下 6 位码
   （弹窗同时给出 IP 和端口）。
3. 拉下通知栏，点 Shizuku 通知里的 **「输入配对码」**，填入 6 位码后点发送。
   成功标志：`I/AdbPairingService: Pair succeed`。
4. 回到 Shizuku 点「启动」，等显示「Shizuku 服务正在运行」。
5. 系统「无线调试 → 已配对设备」里应出现一条 `shizuku`（另有电脑的调试密钥）。

> 若第 1 步通知里没有「输入配对码」按钮，先确认通知权限已授予，并展开通知。
> 若配对码已过期，重新点「使用配对码配对设备」取新码。

## 搜索不到无线调试服务

`logcat` 里只有 `onDiscoveryStarted: _adb-tls-connect._tcp`、没有 `onServiceFound`：

1. 把无线调试**关掉再打开**（会重新注册 mDNS，端口也会变），再点「启动」。
   实测：重新打开后 1 秒内出现 `onServiceFound`。
2. 仍搜不到时**暂时关闭 VPN / 代理**再试。原因：开启 VPN 后无线调试会以虚拟网卡
   地址广播（实测 `10.255.0.2`，而非 Wi-Fi 的 `192.168.1.114`），mDNS 发现更易失败；
   realme/ColorOS 还会刷 `OplusPacketMonitor: ClassCastException: VpnTransportInfo
   cannot be cast to WifiInfo`（系统把 VPN 当 Wi-Fi 统计的 OEM 缺陷，不致命）。
3. VPN 不是硬阻断：实测 VPN 开启时配对、TLS 连接、启动服务都能成功，只是更容易卡在搜索。

## 配对失效的常见触发

撤销 USB 调试授权、关闭再打开无线调试后重新配对、在「已配对设备」里删除 Shizuku、
清除凭据 / 安全中心清理、刷机或恢复出厂。恢复方式都是重做上面的配对流程。

仍不行时：清除 Shizuku 应用数据（会丢失已授权应用，需要重新给本 App 授权）或重装 Shizuku，
再重新配对。

## 启动成功的判据

```text
ps -A | grep shizuku
# shell  13570  ...  shizuku_server        <- 必须有，shell 用户
# u0_a599 ...      moe.shizuku.privileged.api
```

映射 App 侧：

```text
dumpsys activity services com.guodaxia.blem3mapper | grep -E 'ServiceRecord|isForeground'
# MappingForegroundService, isForeground=true
logcat 中应有：I/BleMapper: 手机端映射已启动
```

## 日常使用与限制

- 日常：保持「无线调试」开启 → Shizuku 点「启动」（一次点击，不需要电脑）。
- 手机重启后：「无线调试」会被系统关闭，需要重新打开；配对关系保留，一般只需再点一次「启动」。
- 非 root 无法做到重启后零点击自动启动；只有 root 模式才支持 Shizuku 开机自启。
- 第三方 App 不能代点这次启动：Shizuku 的 `StarterActivity` / `AdbPairingTutorialActivity`
  未导出（manifest `exported=false`），只能打开 Shizuku 主界面。

## 证据

- `logs/shizuku-wireless-failure.txt`：配对失效时的证书错误。
- `logs/shizuku-pairing-recovery-20261204.txt`：配对成功、TLS 连接、服务启动与映射绑定的实际日志。
