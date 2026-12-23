# APLocalSkin

独立的 Cabbird 插件仓库，将 Kibo 的本地外观功能移植为可单独安装、单独发布的第三方插件。不需要修改或重新编译 Cabbird 主仓库，只依赖 Cabbird 正式发布的公开 SDK。

| 项目 | 内容 |
| --- | --- |
| 插件 ID | `aplocalskin.appearance` |
| 包名 | `APLocalSkin` |
| 窗口标题 | APLocalSkin |
| 许可证 | AGPL-3.0-only |
| 当前 SDK | Cabbird v1.6.1 |

## 功能

- **主角衣柜**：本地拦截并记录装扮请求，可恢复原衣柜数据
- **角色皮肤**：本地应用并记录角色皮肤，刷新编队后继续应用
- **奇波皮肤**：本地扩展可选皮肤集合并记录选择
- **宿舍外观**：本地记录并逐项切换角色宿舍背景与服装
- **记录管理**：自动保存；导出为兼容 Kibo 的 `kibo.skins.cfg` JSON；导入、恢复衣柜、刷新角色、清空本地记录

变更只作用于本机客户端。角色试用、等级、突破、星级和品阶覆盖不在本插件范围内。

## 安装

从本仓库 GitHub Release 下载 `aplocalskin.appearance-<版本>.zip`，解压到 Cabbird 运行包的 `Cabbird/plugins/APLocalSkin/`，确保该目录根下直接包含 `plugin.dll`、`manifest.json`、`locales/` 与 `profile/`，然后在 Cabbird 的插件管理器中加载并启用。

也可以在 Cabbird 的 **插件 → 第三方插件** 中添加本仓库发布源：

```text
https://github.com/OWNER/APLocalSkin/releases/latest/download/pluginmaster.json
```

把 `OWNER` 换成实际 GitHub 用户名或组织名。打开插件窗口后，四个开关分别控制主角衣柜、角色皮肤、奇波皮肤和宿舍外观；记录自动写入宿主配置，窗口下方的记录文件默认 `skins.cfg`。

## 本地构建（Windows x64）

需要 Visual Studio 2022、CMake 3.22+、PowerShell 7 和 GitHub CLI。Cabbird SDK 与工具从正式 Release 获取，不需要宿主源码：

```powershell
New-Item -ItemType Directory -Force .temp/dependencies | Out-Null
gh release download v1.6.1 --repo CabbirdAP/Cabbird `
  --pattern Cabbird-1.6.1-sdk.zip --pattern Cabbird-1.6.1-tools.zip --dir .temp/dependencies
Expand-Archive .temp/dependencies/Cabbird-1.6.1-sdk.zip .temp/dependencies/sdk
Expand-Archive .temp/dependencies/Cabbird-1.6.1-tools.zip .temp/dependencies/tools
cmake --preset windows-vs2022 "-DCabbirdSDK_DIR=$PWD/.temp/dependencies/sdk/lib/cmake/CabbirdSDK"
cmake --build --preset windows-relwithdebinfo --target APLocalSkin
./tools/package.ps1 -Repository OWNER/APLocalSkin
```

产物位于 `dist/`：可直接分发的 `aplocalskin.appearance-<版本>.zip` 和根据实际仓库生成的 `pluginmaster.json`。插件身份、名称、作者、版本由 `plugins/APLocalSkin/manifest.json` 统一生成到 DLL 描述符；版本只需改这一处。

## 发布到自己的 GitHub

1. 在 GitHub 创建空仓库，例如 `APLocalSkin`。
2. 将本目录推送到仓库默认分支 `main`。
3. 修改 `pluginmaster.json` 根模板中的 `OWNER`（或保留模板，发布时会由打包脚本重新生成 `dist/pluginmaster.json`）。
4. 打与 manifest 版本一致的标签并推送：

```powershell
git remote add origin https://github.com/OWNER/APLocalSkin.git
git push -u origin main
git tag v1.0.0
git push origin v1.0.0
```

`.github/workflows/plugin.yml` 在每次推送和 PR 时下载 SDK、运行官方本地化与兼容资料检查、构建并生成插件包；推送 `v*` 标签时自动创建 Release，上传 ZIP 与 `pluginmaster.json`。

## 跟随 Cabbird 更新

本插件不复制 Cabbird 宿主代码，也不修改主仓库，因此 Cabbird 更新时不需要合并上游源码。Cabbird 发布新的 SDK 版本后：

1. 修改 [.github/workflows/plugin.yml](.github/workflows/plugin.yml) 中 `CABBIRD_SDK_TAG` 为新的 Release 标签，例如 `v1.6.2`。
2. 在 `plugins/APLocalSkin/manifest.json` 提升插件版本，例如 `1.0.1`。
3. 提交、推送并推送对应的 `v1.0.1` 标签，工作流会使用新 SDK 重新构建并发布。

插件只消费安装后的公开头文件 `cabbird/sdk/`；如果新 SDK 调整了插件 API，构建阶段会直接指出需要适配的接口。第三方插件通过 `pluginmaster.json` 的固定版本 ZIP 更新，Cabbird 主仓库的源码变化不会覆盖本仓库。

## 目录

```text
.github/workflows/plugin.yml       CI 构建、校验、发布
CMakeLists.txt                     独立插件工程，find_package(CabbirdSDK)
cmake/plugin_metadata.hpp.in       从 manifest 生成静态描述符元数据
plugins/APLocalSkin/                 插件源码、本地化、兼容资料
third_party/nlohmann/              固定版本的 nlohmann/json 单头文件与 MIT 许可
tools/package.ps1                  暂存、校验、ZIP 与 pluginmaster.json 生成
pluginmaster.json                  插件源条目模板
```

## 来源与许可

本地外观行为移植自 CabbirdAP/Kibo 与 Cabbird 早期 AppearanceTools 实现，原作者署名为 Cabbird、CarolBicsi、DayDreamerDD。本仓库以 AGPL-3.0-only 发布，详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。第三方 nlohmann/json 使用 MIT 许可，见 `third_party/nlohmann/LICENSE.MIT`。
