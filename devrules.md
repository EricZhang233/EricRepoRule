# 开发习惯

本文件存储本人常用开发习惯。

## 持久化配置

- **小配置**：进注册表 `HKCU\software\EricSoft\<项目名>\`（用户）；或 `HKLM\software\EricSoft\<项目名>\`（全局）
- **大配置**：进 `%ProgramData%\EricSoft\<项目名>\`（用户）；或 `%APPDATA%\EricSoft\<项目名>\`（全局）
- 同一项目内一般只使用一种存储方案

## 缓存文件

- `%TEMP%\EricSoft\<项目名>\`
