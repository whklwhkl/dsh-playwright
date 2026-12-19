# 事件报告:replayd(ReplayKit 守护进程)CPU 86% — 由本插件残留的无头浏览器引发

- **日期**:2026-12-19 22:28–22:33(Asia/Shanghai)
- **环境**:macOS 27.2.1 (26B131),Apple M5,`playwright-browser` v0.6.1,ms-playwright 缓存的 `chromium_headless_shell-1259`
- **影响**:闲置无头浏览器 + replayd 合计吃掉约 **125% CPU**(纯浪费,无任何页面工作)
- **处置**:关闭浏览器实例后 **10 秒内 replayd 从 86.1% → 0.0%**

---

## TL;DR

一个浏览器会话用完后被闲置(打开一篇文章后挂了 6–9 小时),其两个 `chrome-headless-shell`
进程持续以每秒数千次的频率向 macOS 的 ReplayKit 守护进程(`replayd`)申请/取消"共享会话"
(`com.apple.replaykit.sharingsession`),把 replayd 顶到 86% CPU。关闭该会话的浏览器实例后
风暴立刻停止。**根因大概率在 headless Chromium 的截图表面特性(`CDPScreenshotNewSurface`)
与 ReplayKit 的交互上;插件层最稳健的缓解是"闲置自动关闭浏览器"。**

## 现象

用户在活动监视器/`ps` 里发现 `replayd` CPU 高达 86%:

```
$ ps aux | grep [r]eplayd
philip  1054  86.1  0.0  ... ??  R  二12上午 297:51.94 /usr/libexec/replayd
```

- `replayd` 是 **ReplayKit 的用户会话守护进程**(launchd label `com.apple.replayd`,
  MachServices 含 `com.apple.replaykit.sharingsession`、`com.apple.replayd-cache-delete`、
  ReplayKit 通知委托;plist 见 `/System/Library/LaunchAgents/com.apple.replayd.plist`)。
  它本身**不是**病毒或异常软件,每个 GUI 登录会话都会有一个。
- 累计 CPU 时间 297 分钟 / 进程年龄 4 天 22 小时 ⇒ 平均仅 ~4%,**86% 是最近才出现的峰值**,
  即"有客户端在持续轰炸",不是守护进程自身故障。

## 排查过程与证据(可复现)

### 1. 定位调用方:两个 chrome-headless-shell

对 replayd 采样 + 读日志,发现它被两个 XPC 客户端(PID 13860、14250)以
"连接 → 立即取消"的死循环轰炸,同一毫秒内成批出现:

```
$ sample $(pgrep -x replayd) 3 -file /tmp/replayd_sample.txt
$ log show --last 10m --predicate 'process == "replayd"' --style compact
... [RPConnectionManager listener:shouldAcceptNewConnection:]:190
... activating connection: ... name=com.apple.replayd.peer[14250].0x75dac7df40
... processNewConnection:]:224 accepted client connection PID: 14250
... invalidated because the current process cancelled the connection by calling xpc_connection_cancel()
... accepted client connection PID: 13860          ← 同一毫秒内循环往复
```

```
$ ps -o pid,ppid,%cpu,etime,command -p 13860,14250
13860  1612  19.3  08:51:13  .../chromium_headless_shell-1259/chrome-headless-shell-mac-arm64/chrome-headless-shell \
        --enable-features=CDPScreenshotNewSurface ... --headless --no-startup-window --remote-debugging-pipe ...
14250  1612  19.3  06:32:34  ...(同上,另一个 user-data-dir)
```

- 两个进程的 **PPID 1612 是插件侧的 node 进程**(Playwright 启动器);
  可执行文件来自 `~/Library/Caches/ms-playwright/chromium_headless_shell-1259/`。
- 各吃 ~19.3% CPU,已存活 8h51m / 6h32m——**期间没有任何页面工作**(无头模式、
  `--no-startup-window`、打开过的文章页面早已关闭)。
- launch 参数里显式带着 **`--enable-features=CDPScreenshotNewSurface`**(截图表面新实现)。

### 2. replayd 侧没有真实计算

采样栈显示它的"热点"线程大部分停在 `__workq_kernreturn`(libdispatch 空闲等活),
零星工作全是消息处理开销:凭证(voucher)创建/销毁、对象分配、`proc_pidpath`(校验调用方身份)。
**结论:不是守护进程 bug,是外部高频消息轰炸。**

### 3. 处置与验证

```
$ browser_close        # 关闭本会话的浏览器实例(插件工具)
$ sleep 10 && ps -o pid,%cpu -p 1054
1054   0.0              ← 86.1% → 0.0%,10 秒内回落
```

关闭后系统里仍有 4–6 个 chrome-headless-shell 残留(属于**其他**会话的实例),replayd 保持
0%——确认风暴源就是本会话这两个进程。这也意味着:**每一个闲置的 headless 实例都可能
成为独立的风暴源**,多会话场景会叠加。

## 根因分析(含待验证假设)

- **确定的部分**:chrome-headless-shell 在 macOS 上反复与 ReplayKit 共享会话建立/取消连接,
  直到进程退出都不会停。与页面活动无关——纯进程存活即触发。
- **待验证的假设**:启动参数里的 `--enable-features=CDPScreenshotNewSurface` 使无头模式的
  截图表面走了一条与 ReplayKit 交互的新路径,且该路径在"无页面、无截图请求"的空闲态下
  仍在轮询/重建会话。具体触发点在 Chromium 侧,插件层无法根治,但可以验证与规避:

  ```bash
  # 实验:加 --disable-features=CDPScreenshotNewSurface 启动,观察 replayd 是否不再被轰炸
  ```

  (若禁用后截图功能仍正常,即可在插件里默认带上该 disable。)

## 对本插件的修复建议(按优先级)

1. **闲置自动关闭(launched 模式)** — 最稳健、与根因无关的兜底。
   `lib/index.js` 已记录每次工具调用;增加计时器:launched 浏览器空闲超过
   `PW_IDLE_CLOSE_MINUTES`(建议默认 30,0 = 不启用)即 `browser.close()`。
   **注意边界**:attached 模式(用户自己的浏览器)绝不能自动关,沿用现有
   "挂载模式绝不 `close()`"的约定。
2. **会话销毁时确保进程树回收**。正常路径 `browser.close()` 会带走 headless-shell;
   但需确认异常路径(node 侧 dispose、DSH 重启、abort)下 Playwright 的 helper 进程
   一定退出——必要时记录子进程 PID 并在 dispose 时按进程组补刀。
3. **提供透传参数**验证根因:如 `PW_EXTRA_ARGS`(拼进 `launchOptions.args`),
   便于用户/维护者实验 `--disable-features=CDPScreenshotNewSurface`。
4. **troubleshooting.md 增补条目**:现象(macOS `replayd` CPU 高)/ 诊断命令(下节)/
   处置(关闭闲置会话浏览器)。
5. **可选告警**:`browser_status` 是只读的,不适合塞检测逻辑;可考虑在文档/README
   的 macOS 小节提示该现象与诊断方法即可。

## 诊断 / 验证命令清单

```bash
# 1. 找到 replayd 与其 CPU
ps aux | grep [r]eplayd

# 2. 采样确认"消息风暴"而非真实计算
sample $(pgrep -x replayd) 3 -file /tmp/replayd_sample.txt

# 3. 看连接风暴 + 客户端 PID
log show --last 10m --predicate 'process == "replayd"' --style compact

# 4. 确认客户端是本插件的 headless shell
ps -o pid,ppid,%cpu,etime,command -p <客户端PID>   # PPID 应为插件 node 进程

# 5. 处置:关闭闲置会话的浏览器(或 killall chrome-headless-shell 后由会话重建)
#    验证:replayd %CPU 应在数秒内回落到 ~0
```

## 本仓库工作约定提醒(修复时适用)

- 改 `lib/` 后需重启 `dsh web`(host 插件不热重载);`npm test` 必须全绿
  (`scripts/test-session-isolation.mjs` 会真起 Chromium,注意它自身也会短暂产生
  headless-shell 进程——正好可以顺带观察本现象)。
- Conventional Commits:预计为 `fix(session): 闲置自动关闭浏览器` +
  `docs: 补充 replayd 事件报告与排查条目`。
- 会话隔离红线:闲置关闭只允许作用于 **launched 且属于本会话** 的浏览器;
  attached / shared 场景不得触碰。
