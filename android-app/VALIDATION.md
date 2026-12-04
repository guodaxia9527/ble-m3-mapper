# 真机验证记录

## 0.1.31-test Shizuku 无线调试配对恢复（2026-12-04）

- 现象：Shizuku 点“启动”失败，server 未运行；logcat 报
  `SSLV3_ALERT_CERTIFICATE_UNKNOWN`（`rikka.shizuku.U0.b`），adbd 侧 `host-25: offline`。
  与 `logs/shizuku-wireless-failure.txt` 一致，判定为无线调试配对失效。
- 根因：Shizuku 13.6 主界面“配对”与“启动”为两个按钮，配对码需在 Shizuku 通知中
  输入；此前只点“启动”未完成配对。
- 恢复：Shizuku“配对”→ 无线调试“使用配对码配对设备”（824554 / 端口 37273）→
  通知栏“输入配对码”发送 → `AdbPairingService: Pair succeed` → Shizuku“启动”→
  `shizuku_server` 以 shell 身份常驻（pid 13570）。
- 首次“启动”时 mDNS 未发现服务（VPN 开启，无线调试广播 10.255.0.2）；
  关/开一次“无线调试”后出现 `onServiceFound`，TLS 连接被信任
  （`Received WIFI TLS connected key message: ... shizuku`）。
- 映射 App 绑定成功：`send binder to user app`、`BleMapper: 手机端映射已启动`、
  `MappingForegroundService isForeground=true`。
- 结论：VPN 会提高 mDNS 首次发现失败概率但非硬阻断；非 root 无法零点击自启；
  Shizuku `StarterActivity` / `AdbPairingTutorialActivity` 均 exported=false。
- 详见 `android-app/SHIZUKU_WIRELESS.md`，原始日志 `logs/shizuku-pairing-recovery-20261204.txt`。

## 0.1.15-test 自适应文稿控制验证（2026-11-12）

- 改动前 Git 备份为 `2c09667`（0.1.10 字幕导航基线）。本次整合此前尚未完成的
  0.1.11–0.1.14 面板开关尝试，版本代码为 16。
- 修正当前 YouTube 实际入口“内容转文字”，通过真实标题容器的 ACTION_CLICK 展开简介，
  仅滚动简介的 results 列表；通过 close_button 关闭文稿。移除猜测坐标和标题文本前提。
- UiAutomation 开启视图 ID 和交互窗口检索，界面状态查询刷新缓存；键盘通过窗口类型识别，
  不再对每次字幕跳转执行 dumpsys input_method。
- 文稿行时间支持整分钟/小时、中文秒/秒钟、英文时长及冒号时间。读取文稿的 results 子树，
  再用 MediaSession.seekTo 跳到目标时间，避免滚动、搜索框遮挡引起的误点。
- 同一生产 MediaControl 的 shell CLI 真机验证：文稿打开时 44s → 52s → 44s，
  confirmed=true；查询 27ms、确认 67–76ms。关闭文稿后左右动作按 ±10s 跳转，
  44s → 54s → 44s，confirmed=true。
- 主动打开搜索键盘后，下一句跳转 44s → 52s 成功，键盘 mInputShown 从 true 变为 false；
  查询及收键盘 450ms，跳转确认 68ms。
- 文稿简介从顶部滚动寻找入口、重复开关均已实测；YouTube 加载时间会波动，
  自动测试打开约 1.7–4.2 秒，关闭约 0.5–0.7 秒。等待标题加载的上限为 5 秒。
- 中键采用输入抵达时间识别 320ms 双击，先处理队列再结算单击；断连、进程结束和输入溢出
  取消待决中键。慢前台查询和夹杂状态行不会把已到达的双击拆成播放/暂停。
- 主机回归：CenterClickCheck 12 项、ProfileConfigTest 17 项、TranscriptTimestampCheck 57 项通过。
  assembleDebug 成功（既有 Shizuku/AndroidX 注解与废弃 API 警告）；APK 已覆盖安装。
- 用户实体测试反馈“三项都正常”：第六键关闭/打开、中键单击播放/暂停、中键双击点赞且
  不改变播放状态。日志确认 PHOTO 关闭 1005ms、打开 2269ms；CENTER 单击产生一次 toggle，
  后续两次双击各产生一次 like，没有夹杂 toggle。评分接口不回传 userRating，点赞效果由用户确认。
- 安装后检查持久化配置：YouTube 上下仍为 -3/+3 秒，左右为字幕动作且带 -10/+10 秒；
  抖音、抖音精选和快手配置未改变。迁移前 JSON 存在本地备份键中。
- 本轮文稿开关适配和验证范围为当前 YouTube 竖屏视频详情页；横屏打开文稿未适配。
  对无文稿或不支持的页面显示失败原因，不猜测屏幕位置。

## 0.1.14-test 中键双击点赞与转写面板控制

- 中键单击沿用播放／暂停；YouTube 中键 320ms 内双击映射为点赞请求。
- YouTube 左右键映射采用自适应行为：转写面板打开时选择相邻字幕行，未打开时 ±10 秒。
- 第六键配置默认迁移为 `transcript_toggle`；关闭通过转写面板标题栏关闭按钮，打开尝试
  展开视频简介并点击“显示转写文稿”。
- 非 YouTube 旧方案中的转写开关清为“不执行”、字幕动作还原为 ±10 秒；新建的非 YouTube
  方案默认保留左右 ±10 秒和第六键不执行，避免不支持的 YouTube 操作阻止映射启动。
- 0.1.12-test 已验证第六键能关闭转写面板；打开时曾误点广告“更多”菜单并滑离视频页。
  0.1.14-test 要求先在可见详情区域定位当前视频标题，再尝试简介“更多”，最多滚动四次。
- 等待真机验证双击识别和 YouTube 转写面板打开／关闭路径。

## 0.1.10-test 字幕裁切与行选择诊断

- 读取转写行时把节点边界裁剪到屏幕内，保留部分露出的行，避免丢掉当前字幕行；
  RESULT 调试记录当前可见字幕时间，便于核对邻接行选择。
- 真机右键从 2:57 到 3:05，检测到行 `177,185,193`，确认延迟 `723ms + 180ms`；
  键盘从可见变为隐藏。随后左键测试后播放器回到 2:57，但该次左键的 RESULT 行未留在
  当前日志缓冲区，故暂缺同等精度的目标行和耗时数据。

## 0.1.9-test YouTube 输入法窗口检测回退

- realme GT Neo2 的 `UiAutomation.getWindows()` 未报告正在显示的输入法窗口；加入
  `dumpsys input_method` 回退状态检查。检测到字幕搜索框存在且输入法可见时发送返回键，
  以展示完整字幕行和时间戳。
- 等待真机验证键盘收起、左右连续定位和耗时。

## 0.1.8-test YouTube 字幕键盘遮挡修正

- 只要 YouTube 转写页搜索框存在且输入法窗口仍显示，就先发送返回键收起输入法，
  即使搜索框已失去焦点；这样上一句的时间戳也不会被键盘遮住。
- 真机右键从 3:05 到 3:13 成功确认，查找 134ms、点按与确认 182ms；但输入法窗口
  检测漏报，屏幕键盘仍可见，0.1.9-test 增加 OEM 状态检查回退。

## 0.1.7-test YouTube 字幕定位修正

- 播放过程中 YouTube 会自动滚动转写列表，旧坐标可能落到固定搜索框。现在点按前
  刷新播放器位置和字幕行坐标，过滤搜索栏上方的裁切行；跳转未确认且搜索框获得焦点时，
  会重新定位并重试一次。
- 搜索框获得焦点且软键盘可见时，先尝试收起键盘，再读取列表坐标；真机观察到失焦后
  键盘仍可见，因此上一句偶尔被遮挡、出现跳过一行的现象，已在 0.1.8-test 针对修复。
- 真机右键能跳至下一句（约 3:13 到 3:21），左键当次跳回 3:05，漏过 3:13；左键查找约
  1189ms、点按与确认约 181ms。收起键盘后可见 3:13，证实被遮挡行是本次左键跳过原因。

## 0.1.6-test YouTube 字幕定位修正

- 版本代码 7 的安装测试确认右键可跳到 3:13；该次操作后观察到软键盘已弹出，
  说明前一版没有在操作开始前处理残留的搜索框焦点。
- 真机复测数据见上一个版本条目更新。

## 0.1.5-test YouTube 字幕跳转延迟优化

- 0.1.4-test 原型通过每次按键启动 `uiautomator dump` 读取界面，真机测得单次命令约 2.4 秒，
  再加跳转确认，主观延迟达到数秒。
- 改为映射期间复用 shell 身份的 `UiAutomation` 会话，直接读取当前可见字幕节点，
  通过 Shizuku shell 执行点按；离开映射时断开会话。未添加 Android 无障碍服务或权限。
- YouTube 转写文稿保持打开时，实体 BLE-M3 方向键真机跳转通过。
  日志记录的查找耗时约 66～133ms，点按与确认约 179～185ms，总计约 0.25～0.32 秒。
  视频暂停和播放状态均完成了方向键验证。
- 快速会话仅在 YouTube 方案包含字幕动作时预热；失败不影响普通媒体按键。
  当前样本来自 realme GT Neo2 / Android 13 / YouTube 21.43.523；其他版本布局仍待验证。

## 0.1.3 配置删除与 YouTube 点赞

实现内容：

- 可删除当前 App 的配置，确认框显示目标 App 名称；删除后持久保存剩余配置。
  映射运行时更新剩余方案，删除最后一个配置则停止映射并释放遥控器。
  空列表重新打开后仍为空，可再次添加 App。
- 手机 App 新建配置的 `PHOTO` 默认为 `like`。升级时仅一次将旧 `PHOTO=none`
  改为 `like`，保留其他已分配动作；用户之后自行选择 `none` 会保留。
  旧数据不能区分默认未分配与用户曾主动选择 `none`，此次迁移会统一处理这些 `none`。
- 点赞仅允许 YouTube，检查 `ACTION_SET_RATING` 和 `RATING_THUMB_UP_DOWN`，
  发送 `Rating.newThumbRating(true)`，不发送取消、点踩或切换点赞的操作。
  `METADATA_KEY_USER_RATING` 已表明点赞时直接返回；没有同一内容的确认回传时，
  日志只显示已发送请求，不将命令发出视为已成功点赞。
- 电脑联机原型的 `config/profiles.json` 仍保留 `PHOTO=none`，本次不扩展其点赞能力。
  抖音兼容性留待后续处理，快手不在本轮范围内。

当前验证状态：

- `:app:assembleDebug :app:lintDebug` 通过；0.1.3 已安装，版本代码 4。
- 手机只读检查 YouTube 当前会话：`ratingType=2`、`actions=8615`，
  包含点赞评分能力；但 `userRating=null`，也没有媒体 ID。
  这证明播放器声明支持请求，不能证明实际点赞成功或重复按键效果。
- 真机 UI 已验证取消删除、删除一项保留其他配置及自定义秒数、删最后一项停止前台服务、
  删空后重开仍为空且开始按钮不可用、重新添加的第六键默认点赞、之后改 `none` 不再被迁移。
  使用临时配置完成测试后，逐字核对原有四个用户配置已恢复。
  记录：`logs/013-profile-ui-test.log`、`logs/013-profile-readd-test.log`。
  初次自动化测试遇到无变化状态反复刷新，已改为仅在内容变化时更新界面；
  后续输入对话框随键盘移动的测试定位问题也已修正，未改动用户配置。
- APK 内生产代码的只读后端检查通过 16 项，新增验证空配置、点赞配置以及拒绝非 YouTube 点赞。
  记录：`logs/013-backend-smoke.log`。配置页截图核对通过：`logs/013-ui.png`。
- 实体第六键测试通过：用户选择愿意点赞的视频后按第六键并重复按，明确反馈
  “点赞成功，再按也没有取消”。实时日志记录多次 `PHOTO -> like`，包括 STOPPED 状态，
  每次只发送 `requestedThumbUp=true`。由于 YouTube 没有回传用户评分/媒体 ID，
  程序仍如实记录 `confirmed=false`，实际生效由用户确认。
  记录：`logs/013-like-physical-live.log`、`logs/013-like-confirmation.json`。

## 0.1.2 返回 YouTube 后的媒体状态修复

复现：0.1.1 从 YouTube 回桌面再返回时，映射后台 PID 8020 保持不变，
原生捕获进程被正常释放并重新建立，日志显示已接管遥控器；但 YouTube 的媒体会话
报告 `STOPPED`（状态 1）。旧 `MediaControl` 只接受暂停和播放状态，因此会拒绝此时的按键。
该复现证明存在媒体状态判断问题，不能据此认定用户此前所有失效都由同一原因造成。

修复：允许 `STOPPED` 状态在明确提供 `ACTION_PLAY` 时由中键继续播放；
在提供 `ACTION_SEEK_TO` 且位置有效时由方向键跳转，不附带播放。
没有内容、错误或缓冲等其他状态仍不在本次放行范围内。

验证：

- `:app:assembleDebug :app:lintDebug` 通过；APK 已安装，版本号 0.1.2、版本代码 3。
- 通过真机 CLI 调用生产 `MediaControl`：状态 1、位置 170132 毫秒时执行后退 5 秒，
  观察到位置 165132 毫秒、状态 2（暂停），没有自动播放。
- 再回桌面并返回，状态 1、位置 165132 毫秒时执行播放／暂停操作，
  2 秒后观察到状态 3（播放）、位置 167315 毫秒。
- 安装后，以已安装 APK 优先的 `CLASSPATH` 运行 CLI 复核：回桌面再返回后，
  状态 1、位置 186682 毫秒，后退 5 秒得到位置 181682 毫秒、状态 2。
  再次回桌面并返回，状态为 1、位置仍为 181682 毫秒；映射后台 PID 11913 持续存活，
  原生捕获进程 PID 13079 已重新建立。证据：`logs/012-installed-stopped-seek.json`。

`logs/012-media-home-return.json` 中首次探索的第二轮未达到 `STOPPED`，且出现插播广告，
不能作为第二次停止状态跳转通过的证据。上述 CLI 测试验证实际媒体控制代码和前后台切换，
不等同于拔线后的完整实体按键联动；该项另于下述晚间复测确认。

同日稍晚继续测试时，手机开机时长约 23 分钟，版本仍为 0.1.2，
但无线调试已关闭、Shizuku/映射后台未运行，且 `persist.sys.permission.enable=true`。
这是与下午复现不同的运行环境，需要恢复已获授权的系统设置及启动服务后再测试；
不能将此次未启动状态记作 0.1.2 媒体修复失败，也不能推断所有重启都会恢复该权限设置。

晚间恢复及实体复测：

- 用户重新打开 USB 调试及“禁止权限监控”后，实读 `persist.sys.permission.enable=false`，
  无线调试开启。恢复仅充电模式后 `sys.usb.config=adb`，USB 与无线 ADB 均可连接。
- 从 Shizuku 自身无线启动按钮成功启动，界面“正在运行”；再点映射 App“开始使用”，
  日志显示 `已接管 BLE-M3 · YouTube`。Shizuku PID 11093、映射后台 PID 11683。
- 用户按要求拔掉 USB、回桌面再打开 YouTube，不先手动播放，测试上键和中键，
  明确反馈“后退和播放都正常”。无线侧记录 USB 已断开，两后台保持原 PID，
  捕获进程重新建立；另记录到实体上/下键的媒体控制结果。保存于
  `logs/012-wireless-presence.json`、`logs/012-physical-buttons.log`、
  `logs/012-physical-confirmation.json`。
- 本次确认了拔线与桌面往返后的完整联动；未作长期后台续航或跨厂商验证。

## 0.1.1 生命周期修复

真实故障：Shizuku 已运行，但同时存在两个旧映射后台；一个持有遥控器，
另一个反复 `GRAB_FAILED errno=16`。`.daemon(false)` 不能单独保证在 Shizuku
被重新启动后回收旧 UserService。已定向清理本项目遗留进程，没有结束其他 App。

修复：

- 将 App 本地 Binder 与当前 Shizuku Binder 作为 owner 传给后台。
  后台监听两者死亡，先停止读取和释放捕获，再退出自身进程。
- 映射期间使用包名专用 abstract socket 互斥，避免两个后台同时运行。
- 输入设备被占用时停止本次映射并保留具体错误，不再无限重试。
- 连接回调、开始/停止和状态轮询检查操作序号及绑定身份，拒绝过期结果。
- 前台服务的取消、启动超时与旧回调不会覆盖新的运行状态或重复停止新会话。

验证：

- 构建与 `lintDebug` 成功。
- 接管 YouTube 中的遥控器时，结束确切的 Shizuku server 测试故障：
  2秒后旧后台与捕获进程均消失，`--probe` 可重新接管并释放两个接口。
  主页保留“Shizuku 已停止，请重新启动后再开始映射”。
  证据：`logs/011-owner-death-test.json`。
- 手机无线启动再次成功后，重新开始映射，只出现一个后台与一个捕获进程。
- 强制结束 App 测试另一 owner：旧后台及捕获进程退出，Shizuku 继续运行。
  证据：`logs/011-client-death-test.json`。
- 已恢复正常映射，日志确认 `已接管 BLE-M3 · YouTube`。
  用户按要求打开普通视频并播放后测试上、下、中键，明确反馈“跳转和暂停都正常”。
  记录：`logs/011-physical-buttons.log`。

本轮还观察到无线启动偶尔停留在搜索服务；关闭再打开“无线调试”后恢复发现并启动。
这与映射后台占用问题独立，不应将“Shizuku已安装”当作“服务正在运行”。

## 0.1.0 初始验证

验证设备：realme GT Neo2（Android 13，ARM64）；测试时 YouTube 版本 21.43.523。

已通过：

- `gradlew :app:assembleDebug :app:lintDebug`：构建成功、Lint 无错误。
  仍有中文硬编码、内部 API 兼容性、仅 ARM64 等警告，本版为定向测试版。
- APK 安装，原生可执行文件正确解包到 `nativeLibraryDir`，shell 身份可执行。
- APK 内的原生程序回放真实六键记录：UP=2、DOWN=7、LEFT=4、RIGHT=90、
  CENTER=16、PHOTO=14，最后五次均为 PHOTO。
- `tools/BackendSmokeCheck.java` 在 Android app_process 中执行：13 项检查通过。
  覆盖默认第六键、无效配置边界、精确包名限制、媒体服务初始化、真实窗口/锁屏解析。
  真机发现并修正 ICU 正则需要转义右花括号的问题。
- Shizuku UserService 启动，双接口接管，进程运行在手机 shell 身份，父进程不是电脑脚本。
- 切出 YouTube 后释放捕获进程；主页停止后 `--probe` 可接管并释放两接口。
- 强制结束 App 后 UserService 与捕获进程消失，`--probe` 再次成功，无遗留占用。

首次拔线测试未通过：USB 文件传输模式下，断开后 Shizuku server 与 UserService
消失，遥控器恢复原始滑动。按照官方建议将默认 USB 改为不传输数据、当前仅充电，
重新启动 Shizuku 后复测。用户明确反馈“连接和拔线后都正常”，独立运行实测通过。
物理拔线后的效果由用户确认；电脑断开后未继续采集手机日志。

权限：Shizuku 授权与普通通知权限；没有无障碍服务、通知读取、存储、定位或网络权限。
本机最初被厂商权限监控拦截 Shizuku 授权，用户明确同意后打开了“禁止权限监控”。
该设置和 USB 默认模式是系统设置，不包含在 APK 权限列表里。

无线调试启动需要按 Shizuku 应用提示完成配对。曾遇到配对认证错误，重新配对后恢复。
当时系统无线调试列表只有电脑记录；允许 Shizuku 通知后开始配对排查。
下一次继续时已存在 `shizuku` 配对记录，无线调试关闭。通过系统 UI 重新开启，
点击 Shizuku 自身“启动”按钮，日志出现 `Service started`，管理界面显示“正在运行”。
恢复 USB 仅充电模式后，再次从手机 UI 无线启动成功，并恢复映射运行。
本轮没有通过电脑执行 Shizuku 的启动二进制。

未验证：其他品牌/系统、其他媒体 App、长期耗电与后台稳定性。
无线配对记录已确认可用，但最初那次从输入配对码到记录建立的全部过程未连续观察。
