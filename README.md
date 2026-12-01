<p align="center"><img src="Scale/Assets.xcassets/AppIcon.appiconset/Scale_1024.png" width="96" alt="Scale · 蚂蚁阿福体脂秤 app icon"></p>

<h1 align="center">Scale · 蚂蚁阿福体脂秤</h1>

<p align="center"><strong>从体重到趋势，留在自己的设备里。</strong></p>
<p align="center">A native Bluetooth scale companion with optional Apple Health sync.</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-16.0%2B-202B3A?style=flat-square" alt="iOS: 16.0+">
  <img src="https://img.shields.io/badge/UI-SwiftUI-087EA4?style=flat-square" alt="UI: SwiftUI">
  <img src="https://img.shields.io/badge/IPA-unsigned-A66321?style=flat-square" alt="IPA: unsigned">
  <img src="https://img.shields.io/badge/license-GPL--3.0-52616B?style=flat-square" alt="license: GPL-3.0">
</p>

<p align="center">
  <a href="#preview">界面与流程</a> · <a href="#features">功能</a> · <a href="#download">下载安装</a> · <a href="#development">开发</a> · <a href="#privacy">隐私</a> · <a href="https://github.com/Nathanielguo/ant-afu-scale-ios/issues">反馈问题</a>
</p>

Scale 通过 CoreBluetooth 直接连接兼容沃莱 Scale27 协议的体脂秤，读取体重与阻抗，在本机估算身体成分。确认测量归属后，可把结果写入 Apple「健康」，无需项目自建服务器。

<a id="preview"></a>

## 从测量到记录

```mermaid
flowchart LR
    A[兼容体脂秤] --> B[蓝牙读取]
    B --> C[稳定体重与阻抗]
    C --> D[本机估算]
    D --> E[确认测量归属]
    E --> F[本机记录]
    F --> G[可选 Apple 健康同步]
```

<a id="features"></a>

## 主要功能

| 能力 | 使用体验 |
| --- | --- |
| 前台自动连接 | 扫描服务 UUID `FFB0`，记住已连接设备，失败后按策略重试 |
| 稳定读数 | 解析 Scale27 体重与阻抗包，等待稳定测量结果 |
| 本机估算 | 根据阻抗、体重和身体资料估算体脂、BMI、水分与去脂体重等指标 |
| 测量归属确认 | 首次、偏离本人基线或过期基线先确认；共用秤可开启每次确认 |
| 健康同步 | 可选写入体重、体脂率、BMI、去脂体重；失败记录排队重试并去重 |
| 原生界面 | SwiftUI、系统字体与材质；iOS 26 使用 Liquid Glass，旧系统保留回退 |

身体成分来自本地 BIA 公式估算，可能与原厂 App 不同，仅供日常趋势参考。体重接近也不能证明测量来自同一个人。

<a id="download"></a>

## 下载与安装

**[下载 IPA](https://github.com/Nathanielguo/ant-afu-scale-ios/releases/download/ipa-20261201-v0.1-build3/Scale-0.1-build3-unsigned.ipa)** · [版本说明与校验文件](https://github.com/Nathanielguo/ant-afu-scale-ios/releases/tag/ipa-20261201-v0.1-build3) · [全部版本](https://github.com/Nathanielguo/ant-afu-scale-ios/releases)

| 版本 | 最低系统 | 分发方式 |
| --- | --- | --- |
| 0.1 · Build 3 | iOS / iPadOS 16.0+ | 未签名预发布包 |

1. 从同一 Release 下载 IPA 与 `SHA256SUMS.txt`，在下载目录执行 `shasum -a 256 -c SHA256SUMS.txt` 核对文件。
2. 使用自己的有效证书和描述文件重新签名，再按签名工具的流程安装。
3. 保留项目要求的能力；含小组件时，需要同时签名主 App 与扩展。

IPA 无法直接安装。签名能力和有效期取决于自己的 Apple 开发团队；覆盖安装还需要与原应用兼容的签名身份，操作前请保留重要数据。

2026-12-01 的安装包已通过 iPhoneOS Release 构建、包结构与下载 SHA-256 校验；本次未进行真机安装或完整硬件验收。

Release 附带 `signing-entitlements.zip`，供签名时参考；HealthKit、App Groups 等能力还需描述文件支持。

### 兼容设备

需要支持 **Scale27 协议与 `FFB0` 服务**的沃莱系列体脂秤，以及运行 iOS 16+ 的实体 iPhone。不能仅凭品牌名称判断兼容性；蓝牙与 HealthKit 需真机验收。

<details>
<summary><strong>自动连接、历史记录、测量归属与同步的完整边界</strong></summary>

### 自动同步的边界

秤需有电、唤醒并在蓝牙范围内；首次仍需授予蓝牙权限。当前在前台接收实时测量，以及秤主动发送的 `216` 历史包；不保证睡眠状态下连接或后台持续同步。参考协议未提供历史拉取命令，具体设备是否在连接后补传、是否补传完整，必须真机验收，不能保证未打开 App 时的所有记录可恢复。实时记录需先收到稳定体重包，再收到匹配的阻抗包；短时间重复读数会过滤。历史记录保留秤端 Unix 时间，拒绝无效时间、未来异常时间、损坏校验和或越界阻抗数量；按设备和原始记录信息生成固定标识防重。只处理协议已知的单包历史格式，不发送清除秤端记录的命令。体重接近不代表身份相同，共用秤建议开启每次确认。默认 3 kg 是可调整的产品过滤范围，不是医学判断标准。

待确认记录保存在本机，确认前不覆盖本人基线，也不写入健康；忽略后继续寻找秤。历史记录也经过相同的归属过滤，超过 30 天的历史记录需确认；已确认记录保留在本机（首页可展开最近 10 条），较早记录不会覆盖首页最新体重。健康同步需要四类数据的写入权限全部开启，否则保留记录并提示重试。若启用 HealthKit，Apple「健康」中的后续存储与同步由 iOS、Apple 健康和账户设置管理；本项目不提供远程同步服务。

> ⚠️ 体脂等身体成分由体脂秤原始阻值经本地公式估算，与原厂 App 的计算公式不完全一致，仅供日常趋势参考，不能用于医疗诊断或治疗决策。

</details>

<a id="privacy"></a>

## 隐私与数据

测量结果和身体资料在本机处理与保存，项目不提供远程数据服务。蓝牙权限用于连接设备，HealthKit 写入是可选项；关闭健康同步会暂停待同步队列。写入 Apple「健康」后的存储和同步受 iOS 与账户设置管理。

<a id="development"></a>

## 开发与运行

2026-12-01 的 Release 使用 Xcode 26.3 构建，部署目标为 iOS 16。源码包含 iOS 26 API 的可用性判断，建议使用 Xcode 26 或更新版本开发。

```sh
git clone https://github.com/Nathanielguo/ant-afu-scale-ios.git
cd ant-afu-scale-ios
open Scale.xcodeproj
```

选择共享 Scheme **Scale App**，为主 App 设置自己的 Team 并保留 HealthKit capability，再在实体 iPhone 上运行。首次使用按需授予蓝牙和健康权限，填写身高、年龄和性别后唤醒体脂秤。

```sh
xcodebuild build \
  -project Scale.xcodeproj \
  -scheme "Scale App" \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO
```

<details>
<summary><strong>项目结构与本地回归检查</strong></summary>

## 项目结构

| 路径 | 作用 |
| --- | --- |
| Scale.xcodeproj/ | Xcode 工程、共享 Scheme 与构建设置 |
| Scale/BodyScaleApp.swift | SwiftUI 应用入口 |
| Scale/ContentView.swift | 测量状态、结果展示、本人确认与资料设置界面 |
| Scale/BluetoothManager.swift | CoreBluetooth 扫描、连接、通知订阅、资料下发与测量状态管理 |
| Scale/Scale27.swift | Scale27 蓝牙数据包的编码与解析 |
| Scale/BodyComposition.swift | 根据阻抗和用户资料估算身体成分 |
| Scale/HealthKitManager.swift | 请求 HealthKit 写入权限并同步测量结果 |
| Scale/UserProfile.swift | 本机用户资料、自动连接和归属确认设置 |
| Scale/SyncPolicy.swift | 记录归属判断、历史记录去重和待同步状态管理 |
| Scale/Scale.entitlements | 应用能力声明，包括 HealthKit |
| Tests/SyncPolicyTests.swift | 同步策略逻辑的本地回归检查 |
| LICENSE | GNU General Public License v3.0 |

## 同步验证

本地逻辑回归（不连接蓝牙或写入健康）：

```bash
xcrun swiftc -module-cache-path /tmp/afu-swift-test-cache Scale/UserProfile.swift Scale/BodyComposition.swift Scale/Scale27.swift Scale/SyncPolicy.swift Tests/SyncPolicyTests.swift -o /tmp/afu-sync-policy-tests
/tmp/afu-sync-policy-tests
```

真机验收需覆盖：打开 App 后再唤醒秤、蓝牙先关闭再开启、离开范围后返回、连续两次上秤、异常体重确认/忽略、待确认时退出重开、同体重家人的每次确认、健康权限拒绝后补授权重试、同步途中退出后重开并检查四类数据无重复、秤主动发送历史包时的原始时间/归属过滤、相同历史重复发送、较早历史不覆盖最新记录。App 开发版本更新后也应检查原有资料与最近记录保留。

</details>

## 反馈

请在 [Issues](https://github.com/Nathanielguo/ant-afu-scale-ios/issues) 提供秤型号、系统版本、连接阶段及复现步骤。报告健康数据问题时，请遮蔽个人测量记录。2026-12-01 仅完成 Release 打包验证，没有重跑蓝牙、HealthKit 或完整逻辑回归。

## 参考项目：ant-afu-welland-scale

本项目的蓝牙协议与估算逻辑参考了 [`ant-afu-welland-scale`](https://github.com/Mzdyl/ant-afu-welland-scale) —— 一个用 Python 写的 macOS 命令行读秤工具。Scale 把它的核心算法移植成了 Swift，具体借鉴的部分：

- **"Scale27" 蓝牙协议解析**：[Scale27.swift](Scale/Scale27.swift) 移植自其 `protocol.py`，包括 20 字节数据包的包头 / 包类型判定、体重编码的取整与刻度换算（`gunit`）、阻抗归一化，以及下发时间 + 用户资料（`encode_time_and_user_info_27`）以触发体脂测量的逻辑。
- **身体成分估算公式**：[BodyComposition.swift](Scale/BodyComposition.swift) 的 BIA 公式源自其使用的 `ha-miscale2` 算法，用体重、阻抗、身高、年龄、性别估算体脂率、水分、骨量、肌肉率等。
  

区别在于：`ant-afu-welland-scale` 是 macOS 上跑的 Python CLI，而 Scale 是 iOS 原生 App（靠 CoreBluetooth + SwiftUI），并额外接入了 Apple「健康」。参考项目自身的用法请见其仓库：<https://github.com/Mzdyl/ant-afu-welland-scale>。

## 许可证

本项目按 GNU General Public License v3.0 发布，详见 [LICENSE](LICENSE)。协议解析与身体成分估算参考了下文列出的上游项目；上游项目及其依赖适用各自的许可证和归属要求。
