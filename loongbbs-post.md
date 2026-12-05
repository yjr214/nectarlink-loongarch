【项目】给 NectarLink 做了个 LoongArch 原生构建（附带 x86 转译崩溃的排查结论）

---

## 前情

NectarLink 是一个 Android ↔ PC 互联的开源工具（通知、短信、通话、剪贴板、文件、投屏、手机 App 独立窗口），作者 thtbee，GPL-3.0-or-later。

上游 Linux 版**只发 x86-64 包**。在龙芯上用 LATX 转译跑了几天，踩到一个稳定的崩溃：

```
panic: assertion failed: next.is_notified()
location=tokio/src/runtime/task/state.rs:120:13
sig=cf3942db69f9 kind=panic version=0.1.6-nightly.13
```

出在 tokio 任务调度器的原子状态断言。判断是 LATX 转译 x86 原子指令时的语义差异（同一份程序在 x86/ARM 上正常），跟程序自身逻辑无关。

表现：能连上手机、能收发通知，但**大约 30–60 分钟崩一次**。

---

## 那就原生编一个

环境：Loongnix 25 (loongarch64)，4 核。

- Rust **1.100.0**（官方有 loongarch64 构建，项目 rust-toolchain.toml 就是锁这个版本）
- Qt **6.8.2**（系统包：qt6-base-dev / qt6-declarative-dev / qt6-tools-dev / qt6-shadertools-dev / qt6-wayland-dev）
- gcc/g++ 14.2、cmake 3.31、ninja

源码只改了两行——`MessagesPage.qml:1142` 的参数名 `short` 是 QML 保留字，Qt 6.12 的 qmlcachegen 能过，Qt 6.8 会报 `Unexpected token 'reserved word'`，改名为 `shortMode` 即可，行为不变。

```sh
cargo build --release -p nectarlink-desktop -p nectarlink-mcp -p nectarlink-cli
bash desktop/packaging/linux/build-deb.sh
```

4 核实测：debug 17 分钟，release 28 分钟。

---

## 结果

```
nectarlink_0.1.6_loong64.deb     14 MB（装完 60 MB）
架构     loong64 原生 ELF，interpreter = ld-linux-loongarch-lp64d.so.1
依赖     ldd 缺失 0 个（系统 Qt 6.8）
翻译     2914 条，含简体中文
```

实测启动：

```
starting version=0.1.6
app language chosen=zh_CN
node started lan=true
stderr 0 字节
```

**零 x86 库、零私有 glibc、零 LATX 转译**。那条崩溃路径直接不存在了。

---

## 安装

```sh
sudo dpkg -i nectarlink_0.1.6_loong64.deb
sudo apt-get -f install   # 缺依赖时自动补 Qt6
```

---

## 说明与限制（重要）

1. **这是非官方的 LoongArch 构建**，作者是 thtbee，上游仓库：https://github.com/thtbee/nectarlink
2. 上游名称与 Logo 受 `TRADEMARKS.md` 约束，本构建不主张任何商标权利
3. 依赖 **系统 Qt 6.8**，不是上游验证过的 Qt 6.12，极端情况下 C++ 侧行为可能有差异
4. 构建基线是近期 `main` 快照，跟 `v0.1.6` tag 不完全一致
5. 无 GPU 的机器建议软件渲染（我也是软件渲染下验证的）

---

## 想说的

如果上游能出原生 loongarch64 构建，会比在转译层上跑稳得多（也不只是 tokio，任何依赖弱内存序的地方都可能出问题）。

我把 deb 和构建脚本放出来了，有愿意测的同好可以试试，反馈我接着改。

—— 一个龙芯用户
