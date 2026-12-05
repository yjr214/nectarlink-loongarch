# NectarLink — 非官方 LoongArch (loong64) 原生构建

本目录是 [thtbee/nectarlink](https://github.com/thtbee/nectarlink) 的
**LoongArch64 原生构建**，非官方。

## 为什么值得用原生版

官方只在 x86-64 上发布 Linux 包，在龙芯机器上要靠 LATX 转译 x86。
实测该路径下程序约 30–60 分钟会崩溃一次：

```
panic: assertion failed: next.is_notified()
location=tokio/src/runtime/task/state.rs:120:13
sig=cf3942db69f9
```

出在 tokio 任务调度器的原子状态断言，是 LATX 转译 x86 原子指令的语义问题，
与 NectarLink 自身逻辑无关（上游在 x86/ARM 上正常）。

原生构建由 LoongArch CPU 直接执行，**这条崩溃路径不存在**。

## 产物

| 文件 | 大小 | 说明 |
|---|---|---|
| `nectarlink_0.1.6_loong64.deb` | 14 MB | 桌面端 + agent，装机即用 |
| `nectarlink-cli-0.1.6-loong64` | 29 MB | 命令行客户端 |
| `nectarlink-agent-0.1.6-loong64` | 2.9 MB | AI/自动化桥接（MCP） |
| `SHA256SUMS.txt` | — | 校验和 |

deb 内容：`/usr/bin/nectarlink-desktop`、`/usr/lib/nectarlink/`、
`/usr/share/nectarlink/`（含 2914 条翻译，含简体中文）。

## 安装

```sh
sudo dpkg -i nectarlink_0.1.6_loong64.deb
sudo apt-get -f install   # 如有缺依赖，自动补齐系统 Qt 6
```

装完在应用菜单里找 **NectarLink**，或终端 `nectarlink-desktop`。

## 构建环境与步骤

实测通过的环境（Loongnix 25 / loongarch64）：

- Rust **1.100.0**（项目 `rust-toolchain.toml` 要求；官方有 loongarch64 构建）
- Qt **6.8.2**（系统包：`qt6-base-dev qt6-declarative-dev qt6-tools-dev
  qt6-shadertools-dev qt6-wayland-dev`）
- `ninja-build`、`gcc/g++ 14.2`、`cmake 3.31`

```sh
cargo build --release -p nectarlink-desktop -p nectarlink-mcp -p nectarlink-cli
bash desktop/packaging/linux/build-deb.sh     # 产出 dist/nectarlink_<ver>_loong64.deb
```

实测耗时（4 核）：debug 17 分钟，release 28 分钟。

## 对源码的唯一改动

见 `0001-qml-reserved-word-short.patch` —— 两行：

`desktop/app/qml/pages/MessagesPage.qml` 里 `function loadOlderIfNeeded(short)`
的参数名 `short` 是 **QML 保留字**。Qt 6.12 的 qmlcachegen 能过，Qt 6.8 会报：

```
error: Unexpected token `reserved word'   (MessagesPage.qml:1142:40)
```

改名为 `shortMode` 即可，行为不变。

## 已知限制

- **不是上游官方发布**，请勿当作官方版对待，问题优先反馈给我，或者同时附给上游。
- 构建基线是 **2025-12-02 抓取的 `main` 快照**，与 `v0.1.6` / `v0.1.6-nightly.13`
  tag 不完全一致。需要严格版本对应的话，请用对应 tag 重新编。
- 桌面端 `ldd` 依赖 **0 缺失**，但依赖系统 Qt 6.8 而非上游验证过的 6.12；
  个别 C++ 侧行为可能有差异。
- 界面语言跟随 `LANG`，`zh_CN` 下日志确认为 `language=zh_CN`。
- 无 GPU 的机器建议软件渲染（本机验证用的就是软件渲染）。

## 许可

上游按部件分许可，全部原文在源码 `LICENSES/` 下：

- 桌面端 / CLI / Android：**GPL-3.0-or-later**（含 `APP-STORE-EXCEPTION.md` 附加许可）
- 核心库：**MPL-2.0**
- 协议与文档：**CC-BY-4.0**
- `third_party/iroh-mdns-address-lookup`：MIT OR Apache-2.0

**名称与 Logo 受上游 `TRADEMARKS.md` 约束**，本构建不主张任何商标权利。
再分发请一并带上上述许可证原文与商标政策。
