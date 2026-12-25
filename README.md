# ClassLock 课堂防退出管控系统 v3.0.0

学校局域网 Windows 机房管控 C/S 系统。教师端对多台学生机进行远程控制、屏幕广播、屏幕监视、文件分发、锁屏/息屏、网络与进程管理；学生端默认**禁止退出进程、禁用任务管理器、开机自启**，仅凭教室密码可解除。

## 审查结论

| 审查项 | 结论 | 实现位置 |
|---|---|---|
| 控制学生电脑 | 支持。教师发起即生效，无需学生二次确认；鼠标/键盘/滚轮/文字输入经 TCP 9999 下发，64 位 SendInput 执行 | `app/teacher.py` `_on_toggle_control`、`app/student.py` `_execute_control`、`app/input_sim.py` |
| 禁用学生任务管理器 | 支持。HKCU 策略 `DisableTaskMgr=1` + 0.6 秒轮询结束 `taskmgr.exe`，教师端实时收到上报 | `app/settings.py` `disable_taskmgr_policy`、`app/student.py` `_anti_taskmgr_loop` |
| 默认开机自启 | 支持。首次启动写入 HKCU `Run\ClassLockStudent`，配置 `autostart=true` | `app/settings.py` `enable_autostart`、`app/student.py` `_apply_lock_policy_local` |
| 无法退出进程（教室密码除外） | 支持。托盘「退出…」需教室密码；密码通过后签发带密码哈希签名的授权退出令牌；同 exe 的 `--guard` 守护进程与主进程互检，非授权退出立即拉起；管理员计划任务 `ClassLockGuard` 兜底 | `app/student.py` `_confirm_quit`、`app/guard.py`、`app/common.py` `write_exit_token` |
| 教师输入密码后设置关闭 | 支持。教师端「🔓 密码解除锁定」输入教室密码，仅回传 SHA-256 哈希；匹配学生端 `password_hash` 后关闭防退出、任务管理器禁用与自启，并让守护进程退出；「🔒 恢复锁定」可重新开启。学生端托盘「打开设置⚙」同样需教室密码 | `app/teacher.py` `_apply_lock_policy`、`app/student.py` `_handle_lock_policy` |

## 默认教室密码

`teacher123`（SHA-256 存于 `%APPDATA%/ClassLock/config.json` 的 `password_hash`）。学生端托盘「设置⚙」可修改教室密码，教师端需输入相同密码方可远程解除锁定。

## 使用

1. 教师机运行 `teacher.exe`，学生机运行 `student.exe`（首次可填姓名、选教师，或点「稍后连接」）。
2. 学生端启动后自动开启自启、禁用任务管理器并启动守护进程；托盘全程可见。
3. 教师端选中学生后可广播 / 监视 / 远程控制 / 发文件 / 锁屏 / 息屏 / 网络与进程管理。
4. 解除学生端保护：选中学生（不选则全体）→「🔓 密码解除锁定」→ 输入教室密码；恢复保护用「🔒 恢复锁定」。

## 架构与端口

| 端口 | 协议 | 用途 |
|---|---|---|
| 9999 | TCP | 控制长连接（签到 / 指令 / ACK / 举手 / 锁定策略） |
| 9998 | UDP | 教师上线发现广播 |
| 9997 | UDP | 屏幕广播组播（239.255.0.1，TTL=2） |
| 9996 | TCP | 截屏短连接 |
| 9995 | TCP | 文件分发短连接（保存到桌面） |
| 9994 | TCP | 作业提交短连接（按机位归档） |

分层：`protocol.py` → `input_sim.py` / `imaging.py` / `netutil.py` → `student.py` / `teacher.py` → `settings.py` / `guard.py` / `config.py`。

## 本轮 bug 修复

1. **启动窗口关闭即退出进程**：`WM_DELETE_WINDOW` 原调用 `win.quit()` 使 `_setup_connection_gui()` 返回 False、`run()` 直接返回；改为「稍后连接」，进入托盘不退出。
2. **任务管理器可抢先结束客户端**：原仅 1.5 秒轮询 `taskkill`；改 0.6 秒轮询 + HKCU `DisableTaskMgr` 策略 + 守护进程 + 计划任务兜底。
3. **禁用程序列表误杀防护**：单次 `tasklist` 快照代替逐程序 `taskkill`，并跳过客户端自身与 `taskmgr.exe`。
4. **含空格网卡名断网/恢复失败**：`netsh interface show interface` 原按 `parts[-2]` / `parts[-1]` 解析，"以太网 2"被截断；改为 `split(None, 3)` 取完整接口名。
5. **守护进程误判存活**：Windows 下使用 `OpenProcess(QUERY_LIMITED_INFORMATION)` + `GetExitCodeProcess` 只读查询，不使用 `os.kill(pid, 0)`。
6. **授权退出令牌防伪造**：令牌以 `sha256(password_hash|ts|nonce|reason)` 签名，60 秒有效且一次性消费，未掌握教室密码无法伪造。
7. **教师端密码回执可见**：新增 `lock_policy_denied` / `lock_policy_enabled` / `lock_policy_disabled` ACK 处理与状态栏提示。

## 测试

8 套测试全通过：`test_protocol`、`test_integration`、`test_features`、`test_imaging`、`test_v14`、`test_e2e`(23 项)、`test_remote_control_runtime`(15 项)、`test_classlock`(7 项)。

打包：`build.bat`（Python 3.8+ + PyInstaller），产物 `dist/teacher.exe`、`dist/student.exe`。

## 不适用范围

| 项 | 说明 |
|---|---|
| 加密传输与完整身份认证 | 该项不适用 |
| 公网穿透 / 跨网段管控 | 该项不适用 |
| Linux / macOS 学生端 | 该项不适用 |
| 内核级进程保护 / 反病毒对抗 | 该项不适用 |
