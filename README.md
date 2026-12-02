# ⭐️ 夸克网盘自动签到

![GitHub stars](https://img.shields.io/github/stars/Liu8Can/Quark_Auot_Check_In) ![GitHub forks](https://img.shields.io/github/forks/Liu8Can/Quark_Auot_Check_In) ![License](https://img.shields.io/github/license/Liu8Can/Quark_Auot_Check_In) ![Last Commit](https://img.shields.io/github/last-commit/Liu8Can/Quark_Auot_Check_In) ![GitHub Actions](https://github.com/Liu8Can/Quark_Auot_Check_In/actions/workflows/quark_signin.yml/badge.svg) ![CI](https://github.com/Liu8Can/Quark_Auot_Check_In/actions/workflows/ci.yml/badge.svg)

通过 GitHub Actions 自动完成夸克网盘每日签到并领取空间奖励，支持单账号和多账号。

## 🚀 功能

- 北京时间每天约 **09:00** 执行签到，**13:00** 进行失败兜底。
- 当天所有账号成功后写入日期缓存，第二次任务自动跳过。
- 多账号逐个执行；某个账号失败不会阻断其他账号。
- 任何账号失败时工作流返回失败，并保留当天第二次重试机会。
- 每月在独立的 `heartbeat` 分支生成保活提交，不污染 `main` 历史。

## 📋 使用方法

### 1. Fork 并启用 Actions

Fork 本仓库后进入 **Actions** 页面。如果 GitHub 显示工作流尚未启用，请点击 **I understand my workflows, go ahead and enable them**。

工作流已经声明所需的最小权限：签到工作流仅使用 `contents: read`，保活工作流使用 `contents: write`。通常不需要手动把整个仓库的 Workflow permissions 改成读写权限；如果组织策略禁止保活分支写入，请联系组织管理员调整。

### 2. 获取签到参数（抓包）

> ⚠️ **重要：为什么旧方法会失效？**
>
> 近期版本的夸克 App 对 `drive-m.quark.cn` 做了**证书绑定（SSL Pinning）**。此时即使把抓包 CA 装成 Android 系统证书，夸克仍会拒绝代理证书，报 `ssl handshake failed` / `certificate unknown`。因此**仅装系统证书是不够的**，还需要用 Frida hook 掉 OkHttp 的 `CertificatePinner`。
>
> 下面这套 **macOS + Android 11 模拟器 + mitmproxy + Frida** 流程是 2026-12 实测跑通的组合。

#### 环境要求

| 组件 | 版本 / 说明 |
| --- | --- |
| 模拟器 | Android 11（API 30）arm64 AVD，必须以 `-writable-system` 启动 |
| 夸克 | 10.6.5.1040（社区验证可抓包的旧版） |
| 抓包 | mitmproxy |
| 绕过 | frida-server 16.7.19（arm64）+ frida-tools 16.x |

> 💡 **为什么不用 Android 16 / API 36？** 实测在 Android 16 上 Frida 16 会导致 `system_server` 崩溃，Frida 17 的 Python 绑定在部分 macOS 上会段错误。**Android 11 / API 30 是目前验证稳定的组合**。

#### 步骤 1：准备 Android 11 模拟器

安装 commandline-tools 与 Android 11 镜像。若 `sdkmanager` 无法联网下载，可直接下载镜像 ZIP 解压到 `$SDK/system-images/android-30/default/arm64-v8a/`：

```text
https://dl.google.com/android/repository/sys-img/android/arm64-v8a-30_r02.zip
```

```bash
export JAVA_HOME="/opt/homebrew/opt/openjdk@21"
export PATH="$JAVA_HOME/bin:$PATH"
SDK="$HOME/Library/Android/sdk"

echo "no" | "$SDK/cmdline-tools/latest/bin/avdmanager" create avd \
  -n Quark11 -k "system-images;android-30;default;arm64-v8a" -d "pixel_4" --force

env ANDROID_AVD_HOME="$HOME/Library/Android/avd" \
    TMPDIR="$HOME/Library/Android/tmp/emu-runtime" \
    HOME="$HOME/Library/Android/tmp/emu-cache" \
    "$SDK/emulator/emulator" -avd Quark11 -no-snapshot-load -no-audio -writable-system &
sleep 35

adb root
adb remount
```

#### 步骤 2：安装 CA 证书与代理

```bash
# 首次运行 mitmdump 会自动在 confdir 生成 CA
export PYTHONPATH="$HOME/Library/Android/tools/mitmproxy"
python3 "$HOME/Library/Android/tools/mitmproxy/bin/mitmdump" --version

# 计算 Android 系统证书名：必须用 subject_hash_old（MD5），不是 subject_hash（SHA1）
openssl x509 -in mitm-ca/mitmproxy-ca-cert.pem -noout -subject_hash_old   # 例：c8750f0d

adb push mitm-ca/mitmproxy-ca-cert.pem /system/etc/security/cacerts/c8750f0d.0
adb shell 'chmod 644 /system/etc/security/cacerts/c8750f0d.0; chown root:root /system/etc/security/cacerts/c8750f0d.0'
adb reboot

# 重启后恢复 root 与代理
adb root
adb shell settings put global http_proxy 10.0.2.2:8080
```

> 证书文件名必须用 **MD5 旧式 subject_hash**（`openssl x509 -subject_hash_old`）。用新式的 `subject_hash` 命名会导致系统不信任该证书，所有 HTTPS 请求都握手失败。

#### 步骤 3：安装夸克 10.6.5.1040

从豌豆荚历史版本下载：https://m.wandoujia.com/apps/7457948/history_v1040

```bash
adb install -r quark-10.6.5.1040.apk
```

若提示 `INSTALL_FAILED_VERSION_DOWNGRADE`，先 `adb uninstall com.quark.browser` 再装。

#### 步骤 4：启动 mitmproxy 抓包

保存以下 addon 为 `quark_capture_addon.py`，把目标 URL 写入 `captured_urls.log`：

```python
import datetime, os
LOG = os.path.join(os.path.dirname(os.path.abspath(__file__)), "captured_urls.log")
KEYS = ("growth", "reward", "sign", "capacity", "act/")

def request(flow):
    url = flow.request.pretty_url
    if "quark.cn" not in url:
        return
    if any(k in url.lower() for k in KEYS):
        line = "%s %s %s\n" % (datetime.datetime.now().strftime("%H:%M:%S"), flow.request.method, url)
        with open(LOG, "a", encoding="utf-8") as f:
            f.write(line)
```

```bash
export PYTHONPATH="$HOME/Library/Android/tools/mitmproxy"
python3 "$HOME/Library/Android/tools/mitmproxy/bin/mitmdump" \
  --listen-port 8080 \
  --set confdir="$HOME/Library/Android/mitm-ca" \
  -s "$HOME/Library/Android/quark_capture_addon.py" > mitmproxy.log 2>&1 &
```

#### 步骤 5：Frida 绕过证书绑定（关键）

```bash
# 下载 frida-server 16.7.19 android-arm64，push 到模拟器
adb push frida-server-16.7.19-android-arm64 /data/local/tmp/frida-server16
adb shell "chmod 755 /data/local/tmp/frida-server16"
adb root
adb shell "/data/local/tmp/frida-server16 -l 0.0.0.0:27042 >/data/local/tmp/frida16.log 2>&1 &"

# 启动夸克
adb shell "am start -n com.quark.browser/com.ucpro.MainActivity"
sleep 12
PID=$(adb shell "ps -A | grep 'com.quark.browser$' | awk '{print \$2}'" | head -1 | tr -d '\r')
```

保存以下脚本为 `ssl_bypass.js`（**只 hook OkHttp CertificatePinner**，不要 hook TrustManager，否则可能造成系统不稳定）：

```javascript
'use strict';
Java.perform(function () {
  try {
    var CP = Java.use('okhttp3.CertificatePinner');
    CP.check.overloads.forEach(function (o) {
      o.implementation = function () {};
    });
    console.log('[bypass] okhttp CertificatePinner hooked');
  } catch (e) { console.log('[bypass] ' + e.message); }
});
```

用 frida 16.x 客户端注入并保持：

```bash
venv-frida16/bin/python -u -c "
import frida,time
d=frida.get_usb_device(timeout=5)
s=d.attach($PID)
sc=s.create_script(open('ssl_bypass.js').read())
sc.load()
print('LOADED',flush=True)
time.sleep(86400)   # 保持注入
" > frida_bypass.log 2>&1 &
```

看到 `LOADED` 且模拟器 `system_server` 仍正常运行即成功。

#### 步骤 6：登录并抓取签到 URL

1. 在模拟器里打开夸克，登录账号。弹出「安全证书已过期或不可信」时点「是」（这是预期现象）。
2. 进入夸克网盘，点击「签到 / 领空间」（每日领空间）入口，点一下签到。
3. 检查 `captured_urls.log`，应能看到：

```text
https://drive-m.quark.cn/1/clouddrive/act/growth/reward?...&kps=...&sign=...&vcode=...
```

> **请原样复制完整 URL**，不要修改其中的 `+`、`=`、`%xx`。新版参数中可能包含字面量 `+`，本项目脚本已兼容这种格式。

本项目会从完整 URL 中自动解析 `kps`、`sign`、`vcode` 三个核心参数，**不需要手动拆解**。

#### 兼容的配置格式

抓到的 URL 可以直接用，也兼容旧格式：

```text
# 新版完整 URL（推荐）
user=张三; url=https://drive-m.quark.cn/1/clouddrive/act/growth/reward?...;

# 手动填写参数
user=张三; kps=abcdefg; sign=hijklmn; vcode=111111111;
```

> `kps`、`sign`、`vcode` 以及完整抓包 URL 都属于敏感账号凭证。不要提交到代码、Issue 或公开截图中，只应保存到自己仓库的 GitHub Actions Secret `COOKIE_QUARK`。如果怀疑凭证已经泄露，请重新获取参数并及时更新 Secret。

### 3. 配置 GitHub Secret

进入 Fork 仓库的 **Settings → Secrets and variables → Actions → New repository secret**：

- **Name：`COOKIE_QUARK`**（⚠️ 必须是这个名字，区分大小写。写成 `QUARK`、`COOKIE` 等都会导致脚本读到空值，报"未配置 COOKIE_QUARK"）
- Secret：粘贴上一步整理的账号配置

多账号可以用换行分隔：

```text
user=账号一; url=https://...;
user=账号二; url=https://...;
```

也可以使用 `&&` 分隔：

```text
user=账号一; url=https://...; && user=账号二; url=https://...;
```

也可以用 GitHub CLI 写入：

```bash
gh secret set COOKIE_QUARK --repo 你的用户名/Quark_Auto_Check_In --body "$(cat quark_secret.txt)"
```

### 4. 手动测试

进入 **Actions → 夸克网盘每日签到 → Run workflow**。成功的日志类似：

```text
✅ 检测到共 1 个夸克账号
🙍🏻‍♂️ 第 1 个账号：普通用户 xxx
💾 网盘总容量：xx GB，签到累计容量：xx GB
✅ 今日已签到 +20.00 MB，连签进度（1/7）
----------执行完毕：成功 1，失败 0----------
```

当天全部账号成功后，再次运行将显示"今日已全部签到成功，跳过重复执行"。

## 🔁 执行与重试逻辑

1. 工作流按北京时间生成当天的缓存键。
2. 如果缓存命中，签到相关步骤全部跳过。
3. 如果没有命中，逐个处理 `COOKIE_QUARK` 中的账号。
4. 所有账号成功或已签到时，保存当天成功标记。
5. 任一账号配置错误、凭证失效或接口异常时，工作流失败且不保存标记，13:00 会再次尝试。

## ❓ 常见问题

### 提示"未配置 COOKIE_QUARK，或变量内容为空"

Secret 名字写错了。必须是 `COOKIE_QUARK`，区分大小写。检查 Settings → Secrets and variables → Actions 里的名字是否完全一致。

### 代理能抓到其他 App，但看不到 drive-m.quark.cn

证书绑定未绕过。确认：
- frida-server 以 root 运行；
- bypass 脚本已显示 `LOADED`；
- 注入的是夸克**主进程**（`ps` 中不带 `:` 后缀的那个 PID，如 `com.quark.browser`，而不是 `com.quark.browser:push`）。

### Frida 一加载脚本模拟器就卡死

不要用 Android 16 / API 36，换 Android 11 / API 30。同时不要 hook TrustManager，只 hook `okhttp3.CertificatePinner`。

### 证书装了但 WebView 报"安全证书已过期或不可信"

点「是」继续即可，这是 Frida + mitmproxy 环境下的预期现象。

### 提示"缺少必要参数"

检查每个账号是否都包含 `kps`、`sign`、`vcode`，或者完整 URL 是否确实带有这三个查询参数。空行会自动忽略。

### 单账号正常，多账号失败

请确认账号之间使用换行或 `&&` 分隔，并且每个账号都是一套完整参数。新版脚本会继续处理后续账号，并在日志中明确指出失败的是第几个账号。

### 提示"获取成长信息失败"或"凭证失效"

通常表示抓取的参数已经过期或不完整，请按上面步骤重新抓包并更新 `COOKIE_QUARK`。接口临时异常也会让工作流失败，但不会写入当日成功缓存，因此仍会保留第二次重试机会。

### 凭证多久失效？

不固定。失效时工作流失败，按抓包步骤重新抓一次、更新 Secret 即可。抓包环境会保留，重抓只需重新登录 + 点签到。

### 定时任务没有准点运行

GitHub Actions 的计划任务可能延迟数分钟到数十分钟，这是平台调度机制导致的正常现象。工作流还会加入最多 60 秒的随机延迟。

### 保活分支为什么每月被强制更新

`heartbeat` 是专门的孤儿分支，每月仅保留最新一条空提交，用于避免长期无活动的 Fork 被 GitHub 自动停用定时任务；它不会改动 `main`。

## ⚠️ 注意事项

- 本项目仅供学习交流，请勿用于非法用途。
- 夸克接口和参数可能随官方更新而变化；出现集中失效时请先查看 Issues。
- 频繁手动触发可能被服务限制，请谨慎操作。
- 本项目采用 MIT License。复制和分发时请保留原作者版权及许可声明。

本项目基于 [BNDou/Auto_Check_In](https://github.com/BNDou/Auto_Check_In) 的夸克签到功能修改而来。

## 🙏 贡献者

感谢以下贡献者对项目的改进：

- [@Spectrollay](https://github.com/Spectrollay) — 优化签到工作流与自动化逻辑（[#1](https://github.com/Liu8Can/Quark_Auot_Check_In/pull/1)）
- [@haozihong](https://github.com/haozihong) — 将保活提交迁移至独立分支，保持主分支历史整洁（[#4](https://github.com/Liu8Can/Quark_Auot_Check_In/pull/4)）
- [@HSSkyBoy](https://github.com/HSSkyBoy) — 优化签到流程结构与按日期缓存机制（[#16](https://github.com/Liu8Can/Quark_Auot_Check_In/pull/16)）
- [@David-Colin](https://github.com/David-Colin) — 实测并整理 macOS + Android 11 + mitmproxy + Frida 的证书绑定绕过抓包流程，重写抓包章节与常见问题（解决新版夸克 `ssl handshake failed` 抓不到包的问题）

📧 联系邮箱：[liucan01234@gmail.com](mailto:liucan01234@gmail.com)

欢迎提交 Issue、PR 和 Star 支持项目发展。
