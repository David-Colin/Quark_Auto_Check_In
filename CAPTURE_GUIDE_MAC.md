# 夸克签到抓包完整指南（macOS + Android 模拟器，实测验证版）

> 本指南基于 2026-12 在 macOS 27 + Apple Silicon 上**实际跑通**的流程整理。
> 原 README 推荐的 MuMu + ProxyPin 方案在新版夸克上可能遇到 `ssl handshake failed`。
> 本方案使用 **Android 11 模拟器 + mitmproxy + Frida 绕过证书绑定**，可稳定抓到 `drive-m.quark.cn` 的签到请求。

## 为什么新版夸克难抓

- 近期夸克 App 对 HTTPS 做了**证书绑定（SSL Pinning）**：即使把抓包 CA 装成 Android 系统证书，`drive-m.quark.cn` 仍会拒绝代理证书，报 `certificate unknown` / `ssl handshake failed`。
- 因此仅"装系统证书"不够，还需要用 Frida hook 掉 OkHttp 的 `CertificatePinner`。
- 另外，Android 16 / API 36 上 Frida 16 会导致 `system_server` 崩溃，Frida 17 的 Python 绑定在部分 macOS 上会段错误。**Android 11 / API 30 是目前验证稳定的组合**。

## 环境准备

| 组件 | 版本 / 说明 |
| --- | --- |
| 模拟器 | Android 11（API 30）arm64 AVD，必须以 `-writable-system` 启动 |
| 夸克 | 10.6.5.1040（社区验证可抓包的旧版，豌豆荚历史版本下载） |
| 抓包 | mitmproxy（Python 安装到工作区） |
| 绕过 | frida-server 16.7.19（arm64）+ frida-tools 16.x，OkHttp CertificatePinner hook |
| CA | mitmproxy CA，以 MD5 旧式 subject_hash 命名装入系统证书目录 |

## 步骤 1：准备 Android 11 模拟器

安装 commandline-tools 与 Android 11 镜像（国内网络可走代理/镜像）：

```bash
export JAVA_HOME="/opt/homebrew/opt/openjdk@21"
export PATH="$JAVA_HOME/bin:$PATH"
SDK="$HOME/Library/Android/sdk"

# 若 sdkmanager 无法联网下载，可从下面地址直接下载镜像 ZIP 手动解压：
# https://dl.google.com/android/repository/sys-img/android/arm64-v8a-30_r02.zip
# 解压到：$SDK/system-images/android-30/default/arm64-v8a/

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

## 步骤 2：安装 CA 证书与代理

```bash
# 生成 mitmproxy CA（首次运行 mitmdump 会自动生成）
export PYTHONPATH="$HOME/Library/Android/tools/mitmproxy"
python3 "$HOME/Library/Android/tools/mitmproxy/bin/mitmdump" --version

# 计算 Android 系统证书名（注意：必须用 subject_hash_old，即 MD5）
openssl x509 -in mitm-ca/mitmproxy-ca-cert.pem -noout -subject_hash_old   # 例：c8750f0d

adb push mitm-ca/mitmproxy-ca-cert.pem /system/etc/security/cacerts/c8750f0d.0
adb shell 'chmod 644 /system/etc/security/cacerts/c8750f0d.0; chown root:root /system/etc/security/cacerts/c8750f0d.0'
adb reboot

# 重启后恢复 root 与代理
adb root
adb shell settings put global http_proxy 10.0.2.2:8080
```

## 步骤 3：安装夸克 10.6.5.1040

从豌豆荚历史版本下载（社区验证可抓包）：
https://m.wandoujia.com/apps/7457948/history_v1040

```bash
adb install -r quark-10.6.5.1040.apk
```

> 若提示 `INSTALL_FAILED_VERSION_DOWNGRADE`，先 `adb uninstall com.quark.browser` 再装。

## 步骤 4：启动 mitmproxy 抓包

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

## 步骤 5：Frida 绕过证书绑定（关键）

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

保存以下脚本为 `ssl_bypass.js`（只 hook OkHttp CertificatePinner，避免 hook TrustManager 造成系统不稳定）：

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

用 frida 16.x 客户端注入：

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

看到 `LOADED` 且模拟器 `system_server` 仍为 `S`（sleep）状态即成功。

## 步骤 6：登录并抓取签到 URL

1. 在模拟器里打开夸克，登录账号。
   - 弹出「安全证书已过期或不可信」时点「是」（Frida + mitmproxy 的预期现象）。
2. 进入夸克网盘，点击「签到 / 领空间」（每日领空间）入口，点一下签到。
3. 检查 `captured_urls.log`，应能看到：

```text
https://drive-m.quark.cn/1/clouddrive/act/growth/reward?...&kps=...&sign=...&vcode=...
```

> **复制完整 URL**，不要改动其中的 `+`、`=`、`%xx`。新版参数含字面量 `+`，本项目脚本已兼容。

## 步骤 7：生成 Secret 并配置

可以用仓库里的 `sign_helper.py` 验证 URL 并直接生成 Secret 行：

```bash
python3 sign_helper.py --url 'https://drive-m.quark.cn/1/clouddrive/act/growth/reward?...' --user 你的账号名
```

输出中会有一段：

```text
=== 下面这一行填入 GitHub Secret：COOKIE_QUARK ===
user=你的账号名; kps=...; sign=...; vcode=...;
```

把这行填到 **Settings → Secrets and variables → Actions → New repository secret**：

- **Name 必须是 `COOKIE_QUARK`**（注意不是 `QUARK`、`COOKIE` 或其他名字；名字写错会导致 `COOKIE_QUARK: ` 为空而报"未配置 COOKIE_QUARK"）。
- Secret 为上面那整行。

也可使用 GitHub CLI 写入：

```bash
gh secret set COOKIE_QUARK --repo 你的用户名/Quark_Auto_Check_In --body "$(cat quark_secret.txt)"
```

## 步骤 8：验证

进入 **Actions → 夸克网盘每日签到 → Run workflow**。成功的日志类似：

```text
✅ 检测到共 1 个夸克账号
🙍🏻‍♂️ 第 1 个账号：普通用户 xxx
💾 网盘总容量：xx GB，签到累计容量：xx GB
✅ 今日已签到 +20.00 MB，连签进度（1/7）
----------执行完毕：成功 1，失败 0----------
```

## 常见问题

**Q：代理能抓到其他 App，但看不到 drive-m.quark.cn？**
A：证书绑定未绕过。确认 frida-server 以 root 运行、bypass 脚本已 `LOADED`、注入的是夸克**主进程**（`ps` 中不带 `:` 后缀的那个 PID）。

**Q：Frida 一加载脚本模拟器就卡死？**
A：不要用 Android 16/API 36，换 Android 11/API 30。也不要在 TrustManager 上做全局 hook，只 hook `okhttp3.CertificatePinner` 即可。

**Q：证书装了但 WebView 报"安全证书已过期或不可信"？**
A：点「是」继续即可，这是预期现象。

**Q：手动运行报"未配置 COOKIE_QUARK"？**
A：Secret 名字写错了。必须叫 `COOKIE_QUARK`，区分大小写。

**Q：凭证多久失效？**
A：不固定。失效时工作流失败，按步骤 5-7 重新抓包并更新 Secret 即可。抓包环境会保留，重抓只需重新登录 + 点签到。

## 免责声明

本项目仅用于学习交流。请遵守夸克网盘的服务条款，不要频繁手动触发签到，避免账号受限。
