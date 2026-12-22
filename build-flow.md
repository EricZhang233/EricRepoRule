# 编译流规范

按需引入的编译、打包与清理规范：不是所有仓库都要遵守，新项目按需取用。

通用永久守则见母法 [agents.md](./agents.md)。

---

## 目标

采用本流程的 Windows 应用从 Release 构建得到可部署的载荷，再使用 EricSoftInstaller（ESI）生成 `<项目名>_Setup_<版本>.exe`。项目明确提供便携版时，可从同一份载荷生成 `<项目名>_<版本>.zip`。

## 编译与打包

1. **版本号使用唯一来源**。构建期读取项目根目录的版本文件，应用载荷、Setup 文件名和发布标签使用同一版本。
   - .NET 项目：`Version.cs` 里 `Version = "X.Y.Z"`
   - CMake / C++ 项目：`Version.h` 里 `VERSION_STRING "X.Y.Z"` 与产品名
2. **发行包使用 Release 配置**。Debug 构建用于本地开发与验证。
3. **安装包使用项目的 ESI 配置构建**。打包入口将已校验的应用目录或 ZIP 交给 ESI 生成 Setup。标签使用小写 `v` 前缀，产物文件名中的版本号不带 `v`。
   - ESI 是打包依赖。应用仓库仅维护自己的配置、资源、扩展页面和构建代码。将 [bootstrap.ps1](https://raw.githubusercontent.com/EricZhang233/EricSoftInstaller/main/bootstrap.ps1) 和 [installer.yaml](https://raw.githubusercontent.com/EricZhang233/EricSoftInstaller/main/installer.yaml) 放在 `installer/` 下。由 `esiVersion` 指定版本标签，打包时拉取到独立临时目录。同名标签重新发布后直接使用修复版。
   - 通过 `-Config` 显式传入应用的 `installer.yaml` 或由它生成的临时副本。上游示例配置不得覆盖应用配置。ESS 单独分发，不嵌入宿主安装包。
4. **发布产物取自本次构建**。工作流将安装包及该项目配置的其他发行附件保存为 Artifact，再从该 Artifact 上传文件。

## 参考实现一：EricGameLauncher（.NET / MSBuild）

- `Version.cs` 提供版本。主工程编译应用和 CLI，并将更新组件嵌入主程序。
- Release 构建先生成便携 ZIP，再交给构建时拉取的 ESI 生成 Setup。两个附件由同一次构建产生。 [EGL 构建说明](https://github.com/EricZhang233/EricGameLauncher/blob/master/.github/BUILDING.md)

## 参考实现二：VolumeMixerExtender（CMake）

- `Version.h` 提供版本。CMake 的 `vmex_setup_payload` 目标将 Release 载荷汇集到暂存目录。
- 发布脚本校验载荷及其依赖，再调用锁定版本的 ESI 构建单个 Setup。 [VME 打包脚本](https://github.com/EricZhang233/VolumeMixerExtender/blob/master/.github/scripts/build-release.ps1)

## payload 机制：构建期嵌入内部组件

随程序分发且无需单独交付的更新器等内部组件，在构建期嵌入应用，运行时按需释放到项目临时目录。

两种实现路线：

| 路线 | 做法 | 清理负担 |
| --- | --- | --- |
| 暂存目录 + 嵌入资源（EGL） | 先把子项目发布到 `payload/<组件>/`，再把该目录收进主程序集的 `EmbeddedResource` | 有：嵌入完成后必须删除 `payload/` |
| 直接引用子目标产物（VMEX） | 生成资源脚本，用 `RCDATA` 直接引用子可执行文件的构建产物路径 | 无：不存在暂存目录 |

### EGL：payload + EmbeddedResource

三步，顺序不可颠倒：

1. `BuildMainUpdater` / `BuildCfgUpdater`（`BeforeTargets="BeforeBuild"`）：用 MSBuild 调用子项目的 `Restore;Publish`，产物落到 `payload/updater.main/`、`payload/updater.cfgver/`。
2. `EmbedPayloadResources`（`BeforeTargets="AssignTargetPaths"`）：把 payload 收进 `EmbeddedResource`，并指定 `LogicalName`。
3. `PostBuildCleanupPayload`（`AfterTargets="Build"`）：删除 `payload/`。

```xml
<Target Name="EmbedPayloadResources" BeforeTargets="AssignTargetPaths">
  <ItemGroup>
    <_PayloadMain Include="payload\updater.main\*.*" />
    <_PayloadCfg Include="payload\updater.cfgver\*.*" />
  </ItemGroup>
  <ItemGroup>
    <EmbeddedResource Include="@(_PayloadMain)" LogicalName="EricGameLauncher.updater.main.%(Filename)%(Extension)" />
    <EmbeddedResource Include="@(_PayloadCfg)" LogicalName="EricGameLauncher.updater.cfgver.%(Filename)%(Extension)" />
  </ItemGroup>
</Target>
```

**顺序是硬要求**：`BeforeBuild`（第 1 步）必须早于 `AssignTargetPaths`（第 2 步）。反过来的话嵌入时 payload 还不存在，资源会**静默缺失**——构建成功，但程序运行时解不出组件。

### VMEX：RCDATA 直接嵌入

`CMakeLists.txt` 通过生成的资源脚本，把独立更新器的构建产物写进 `RCDATA`：

```rc
200 RCDATA "<vmex_updater.exe 产物路径>"
```

CMake 将更新器声明为 Core 的构建依赖，并把资源编进 Core。

### 通用要求

- 内部组件**不散落在发布目录**，分发由构建期嵌入承担。
- 嵌入步骤必须早于资源收集阶段，且对子目标声明明确依赖。
- 若走了暂存目录路线，暂存目录用完即删，不留仓库。

## 清理

- 打包的载荷暂存和验证文件放在系统临时目录，使用完即清理。构建输出和缓存排除在版本控制和源码扫描之外。
- `clean` 清理工程及子组件的中间产物。新增子组件时，将其输出纳入对应的清理流程。
- 本地构建的 Setup 和便携 ZIP 保存在指定的产物目录供验证。云端发布的附件由对应的 GitHub Actions 运行保存和上传。

## 与发布工作流衔接

1. 更新项目版本，并按 [Release Note 编写规范](./releasenoteguide.md) 更新 `.releasenote.md`。
2. 在对应源码提交上使用 `v<版本>` 标签并发布 Release。
3. 工作流检出标签，构建并校验 Setup 及配置的其他附件，再上传文件和更新发布说明。具体触发条件和失败处理见 [GitHub 自动构建和发布](./github-workflows.md)。

## 通用检查清单

- [ ] 版本号只有一个来源文件，构建期自动解析，无重复书写
- [ ] Release 构建通过 ESI 生成 `<项目名>_Setup_<版本>.exe`
- [ ] Debug 构建不产出发布包
- [ ] 本地打包和发布工作流复用项目的 ESI 配置
- [ ] 需随程序分发的内部组件在构建期嵌入主程序，不散落在发布目录
- [ ] 嵌入步骤早于资源收集阶段，且对子目标声明依赖
- [ ] 打包结束后清理暂存目录，构建产物排除在版本控制和源码扫描之外
- [ ] 发布附件与标签版本一致，取自同一次构建
