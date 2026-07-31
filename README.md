# Ontology Playground — HarmonyOS 原生壳

一个极简的 HarmonyOS（ArkUI / ArkTS）应用，作为 Ontology Playground Web 包的**原生容器**。它唯一的工作，就是在一个全屏的 ArkWeb `Web` 组件中呈现那份单文件、离线构建的 Web 应用，使其可以在 HarmonyOS 设备与模拟器上**无需任何网络依赖**地运行，并天然适配手机、平板、PC 2-in-1、折叠屏等多种设备形态。

> 该应用已上架华为应用市场，可直接下载安装：
> https://appgallery.huawei.com/app/detail?id=com.janeconan.ontologyplayground&channelId=SHARE&source=appshare

## 架构

- **框架**：HarmonyOS ArkUI（ArkTS），使用标准 HarmonyOS 工具链（hvigor）构建。
- **入口模块（`entry`）：**
  - `pages/Index.ets` — 渲染全屏 `Web({ src: $rawfile('index.html'), controller })`，并开启 `javaScriptAccess`、`domStorageAccess`、`fileAccess`、`databaseAccess`，为内嵌的 SPA 提供必要的运行时能力。
  - `entryability/EntryAbility.ets` — 标准 `UIAbility`，加载 `pages/Index`，系统色彩模式保持默认。
  - `entrybackupability/EntryBackupAbility.ets` — 备份/恢复钩子。
- **`build-profile.json5`**：目标 HarmonyOS SDK **6.1.1（API 24）**；**未**携带签名配置，因此构建产出的是 **未签名** 的 `entry-default-unsigned.hap`（签名在下游 / DevEco 中完成）。
- **`oh-package.json5`**：HarmonyOS 模块清单（modelVersion 6.1.1）。

## Web 包从何而来

本仓库是 `OntologyPlayground-Harmony` 超级工程的**子模块**。Web 应用（即 `app` 子模块）通过 `npm run build:harmony` 产出单文件 `build/index.html`；超级工程的 `sync-build.sh` 会把它拷贝到 `entry/src/main/resources/rawfile/index.html`，再由 `hvigorw assembleHap` 打包。**请勿手动编辑 `rawfile/index.html`**——它由构建生成。

## 构建与运行

在 DevEco Studio 中打开本工程（需 HarmonyOS SDK 6.1.1）。确保 `entry/src/main/resources/rawfile/index.html` 已存在（运行超级工程的 `sync-build.sh`，或手动拷贝 Web 构建产物），然后：

```bash
# 在本仓库根目录执行
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
  /Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw assembleHap --no-daemon
```

产出的 HAP 位于 `entry/build/default/outputs/default/entry-default-unsigned.hap`。

## 状态

稳定的原生壳。消费 Web 应用子模块提供的离线 Web 构建；本仓库内不含应用逻辑。
