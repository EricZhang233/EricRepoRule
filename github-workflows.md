# GitHub 自动构建和发布

按需参考 [EricGameLauncher 的工作流](https://github.com/EricZhang233/EricGameLauncher/tree/master/.github/workflows)。各应用保留自己的版本来源、构建命令和附件类型。

| 工作流 | 触发 | 职责 |
| --- | --- | --- |
| `build_release.yml` | 发布流程调用或手动运行 | 检出指定标签，构建并校验附件，将产物保存为本次运行的 Artifact |
| `post_release.yml` | Release 的 `published` 事件 | 显示构建状态，调用构建，上传同一次运行的附件，最后写入 Release 标题和正文 |
| `promote_prerelease.yml` | 每日 22:00 UTC 或手动运行 | 检查最新符合版本规则的已发布版本，满足门槛后将预发布转为正式版 |

## 构建与发布

1. 使用小写 `v` 前缀。支持 `vX.Y.Z` 和 `vX.Y.Z.W`，具体格式由应用的版本来源决定。标签去掉 `v` 后必须与该标签内的应用版本完全一致。普通提交、PR 和仅推送标签不触发附件发布。
2. 从标签检出源码，在运行器临时目录打包。ESI 应用通过各自的安装配置构建 Setup。有便携版的项目可以同时生成 ZIP。附件从同一次构建的 Artifact 获取。
3. 标签中的 `.releasenote.md` 第一行写入 GitHub Release 标题，第二行起写入正文。标题和正文均须非空，具体写法遵循[发布说明编写规范](./releasenoteguide.md)。附件全部上传后才写入标题和正文。
4. 构建、上传或更新说明失败时，将本次 Release 退回草稿。变更前核对 Release ID、标签和发布时间。保留已有附件和 Actions 记录，修复后可重新发布。手动构建只保留 Artifact。
5. 构建只授予仓库内容读取权限。发布阶段使用 `GITHUB_TOKEN` 写入 Release。普通构建和发布无需提交临时产物到仓库。

## 预发布自动转正

- 以 `published_at` 计算 48 小时。只有最新的已发布版本是预发布时，才检查自动转正。
- Release 标题或正文包含 `[no-release]` 时暂停转正，大小写不敏感。正式说明写入前的 `[build-in-progress]` 也会阻止转正。已手动设置的 `[no-release]` 会在更新说明时保留。
- 该版本的发布附件必须齐全且非空。按标签及其提交检查最新一次发布流程，只有成功完成的 Release 触发运行可以授权转正。
- 存在开放的 `block-release` Issue 时暂停转正。转正前再次读取 Release，核对它仍是同一次发布并且仍符合条件。
