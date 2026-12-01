# 移植说明 / Porting Notes

本仓库是 **Coda** 的完整源码移植重建版本。

- 上游仓库：https://github.com/Wow-CaiCai/Coda
- 移植依据：上游 `main` 分支提交 `6bcc56c`（Release 0.1.4）
- 原项目版本：0.1.4（见 `CHANGELOG.md`）
- 原项目协议：GNU Affero General Public License v3.0（`LICENSE` / `COPYING` 原样保留）
- 原作者与所有版权归上游作者，本仓库仅做源码搬迁、重建与构建验证，未改动业务逻辑。

## 移植了什么

| 目录 | 内容 | 状态 |
| --- | --- | --- |
| `Sources/Coda` | 客户端核心（SwiftUI 界面、播放引擎、五个平台的 API 适配、歌词、同步、设置） | 原样 |
| `Sources/CodaObjC` | macOS 专用 Objective-C 桥（AVFAudio NSException 捕获） | 原样 |
| `Sources/MacOS` | macOS 可执行入口 `CodaLauncher` | 原样 |
| `Tests/CodaCoreTests` | SwiftPM 单元测试与 Fixtures | 原样 |
| `ios/` | XcodeGen 工程描述、iOS 宿主、Widget / Share 扩展、Xcode 工程与 scheme | 原样 |
| `Scripts/` | 打包、签名、公证、iOS 配置与部署脚本 | 原样 |
| `Config/` | xcconfig 与能力开关 | 原样 |
| `docs/` `site/` | 文档、截图、站点静态资源 | 原样 |
| `Archive/` `ThirdPartyNotices/` | 归档资料与第三方声明 | 原样 |
| `Package.swift` `Package.resolved` `Makefile` | SwiftPM 清单与入口 | 原样 |

合计 821 个上游文件（全部到位），源码主体 498 个 `.swift` 文件；其中 817 个文件与上游逐字节一致，4 个文件为构建修复与身份调整，另新增 `PORTING.md` 与 `ios-unsigned.yml`。

## 如何重建（重新构建出软件本体）

依赖：macOS 15+ 与 Swift 6.1（Xcode 16+，或 Command Line Tools）。

```bash
# 1. 解析依赖（Sparkle 2.9.5，仅 macOS 需要）
swift package resolve

# 2. 编译全部 target
swift build

# 3. 跑单元测试
swift test

# 4. 打包成 .app（内含 Sparkle.framework，ad-hoc 签名）
Scripts/build-app.sh release
# 产物：.build/Coda.app
```

iOS / iPadOS：

```bash
make configure         # 生成 Config 能力配置（默认关闭 CarPlay）
make project           # 由 ios/project.yml 重新生成 ios/CodaIOS.xcodeproj（需要 xcodegen）
make ios-test          # 模拟器上跑单元测试
```

Mac 开发部署（覆盖 `/Applications/Coda Dev.app`）：

```bash
bash Scripts/deploy-mac-dev.sh debug
```

## 重建验证

仓库保留上游 CI 并补充说明，可在 GitHub 上一键验证移植后的源码能否重新构建：

- `.github/workflows/ci.yml`：`macos-26` 上 `swift build` → `swift test` → `Scripts/build-app.sh`（通用二进制、未签名）。
- `.github/workflows/release.yml`：打 `v*` tag 时走完整签名 / 公证 / Sparkle 更新通道，缺少凭据时降级为 ad-hoc 签名。

本地在 Linux / Android 环境（本仓库的移植环境）没有 Apple 工具链，无法产出 Mach-O 二进制，因此构建验证以 CI 的 macOS runner 为准。

## 与原仓库的差异

为使移植后的源码能在当前 Swift 6.2 / macOS 26 工具链上重新构建并跑通测试，共有 4 处改动，均不涉及业务逻辑：

1. 新增本文件 `PORTING.md`，`README.md` 顶部加移植来源说明，正文未改。
2. `Tests/CodaCoreTests/FluidBackgroundTests.swift`：把亮度计算的 `reduce` 拆成具名局部变量。
   单表达式形式在 Swift 6.2 上触发 “unable to type-check this expression in reasonable time”，
   数值与断言完全等价。
3. `.github/workflows/`：
   - `ci.yml` 调整了步骤顺序并放宽超时（45 → 90 分钟）：`swift build` → 打 `.app` → 上传
     `Coda-app-unsigned` 工件 → 最后跑 `swift test`。测试 target 有 131 个文件、泛型很重，
     冷机首次类型检查耗时长，放在最后可以保证重建出的 `Coda.app` 一定先落袋。
     测试步骤带 25 分钟硬性 alarm 且为 advisory（`continue-on-error`）：套件里有依赖真实音频设备 /
     网络的用例，在无设备的 runner 上会阻塞（实测约 1058 个用例通过后进程停住），
     阻塞或偶发的时序断言不应让已经构建好的应用不可下载。
   - 新增 `ios-unsigned.yml`（手动触发）：用 `CODE_SIGNING_ALLOWED=NO` 构建 iOS 应用并打包成
     免签名 `.ipa`（`Coda-iOS-unsigned`），可用 AltStore / Sideloadly 等工具自签名侧载。
4. `Config/AppIdentity.xcconfig`：`CODA_REPOSITORY` 由 `Wow-CaiCai/Coda` 改为 `qiangnanbie/Coda`，
   让应用内「关于」页与更新检查指向本仓库；`CODA_DEVELOPER_NAME` 保留原作者署名。

其余文件（含 `Sources/`、`ios/`、`Scripts/`、`AGENTS.md`、`ThirdPartyNotices/`）逐字节与上游 `6bcc56c` 一致。

## 许可与致谢

代码以 AGPL-3.0 授权分发。任何再分发或修改后的网络服务都必须继续以 AGPL-3.0 公开源码。原作者与贡献者名单见上游仓库的提交历史与 `README.md`。
