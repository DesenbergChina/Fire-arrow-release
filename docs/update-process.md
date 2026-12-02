# 我的世界 Mod 更新流程

本文根据项目的 Git 更新记录和当前 Gradle 发布配置整理。每次准备发布新版本时按“每次必做”检查；只有涉及 Minecraft 版本迁移或内容变化时，才执行对应的按需步骤。

## 每次必做

### 1. 完成并检查本次改动

- 明确本次更新的内容：新功能、问题修复或 Minecraft/Fabric 兼容性更新。
- 检查 Java 源码、客户端代码、数据生成器、配方和其他资源是否都已覆盖。
- 若更新 Minecraft 大版本，按下文“大版本兼容性更新”检查 API 和资源格式。

### 2. 同步版本与依赖配置

在 `gradle.properties` 中核对并按本次目标更新：

- `mod_version`：本次 Mod 版本号。
- `minecraft_version`：目标 Minecraft 版本。
- `loader_version`、`fabric_api_version`：目标 Fabric Loader 和 Fabric API 版本。
- `fabric_api_version_range`：Mod 元数据允许的 Fabric API 版本范围。
- `loom_version`：仅在 Loom 版本需要调整时更新。
- 其他实际使用的依赖版本。

同时检查以下联动项，避免只改了 Gradle 属性而发布信息仍指向旧版本：

- `src/main/resources/fabric.mod.json` 中的 Minecraft、Fabric Loader、Fabric API 和 Java 依赖范围。
- `build.gradle` 中 `modmenu_versions` 占位符及 Modrinth、CurseForge 的 Minecraft 版本配置。
- `gradle/wrapper/gradle-wrapper.properties`：仅在本次需要升级 Gradle 时更新。

`fabric.mod.json` 的版本字段由构建时的 `mod_version` 占位符生成，无需重复手动填写 Mod 版本号。

### 3. 更新 changelog

- 将旧的 `docs/changelog.md` 内容按项目现有命名顺序归档到下一个未使用的 `docs/changelogN.md`，不要覆盖已有历史文件。
- 更新 `docs/changelog.md`，使其只描述本次版本；按现有格式同时维护英文和中文标题、更新类型及要点。
- 确认版本号与 `gradle.properties` 中的 `mod_version` 一致。

发布配置从 `docs/changelog.md` 读取发布说明，因此归档后必须保留并更新这个当前版本文件。

### 4. 构建验证

在项目根目录执行：

```powershell
.\gradlew.bat clean build
```

确认命令成功，并检查生成的 Mod 包及其元数据、版本号和资源。若构建失败，先修复再发布。

### 5. 检查发布目标并发布

发布前检查 `build.gradle` 的 `publishMods` 配置：

- Modrinth 和 CurseForge 中的 Minecraft 版本范围/版本列表与本次目标一致。
- 发布类型（`STABLE`、`BETA` 或 `ALPHA`）与本次版本阶段一致。
- Fabric Loader、Fabric API、Mod Menu 等依赖声明正确。
- 发布说明取自本次更新后的 `docs/changelog.md`。
- 如果配置了项目描述同步，确认 `docs/description.md` 内容正确。

确认构建产物无误、发布凭据已通过本机 Gradle 属性等安全方式配置后，再运行：

```powershell
.\gradlew.bat publishMods
```

发布后检查 Modrinth 和 CurseForge 上的版本号、游戏版本、发布说明及文件是否正确。

### 6. 整理提交

- 检查 `git diff`，确认本次代码、配置和文档变更完整且没有无关文件。
- 确认未提交访问令牌、密钥或本机私有配置。
- 提交信息清楚说明版本更新内容；如兼容性、版本号和 changelog 是同一轮更新，应一并提交。

## 大版本兼容性更新（按需）

Minecraft/Fabric 大版本更新通常不只是改版本号。根据提交记录，还需检查：

- Minecraft、Fabric Loom、Fabric Loader、Fabric API 和 Mod Menu 之间的版本兼容性。
- Minecraft/Fabric API 的类、方法、事件、渲染和注册接口变化；同步更新主端与客户端代码。
- 数据生成器、配方、进度、物品/实体定义及资源格式变化。
- `fabric.mod.json` 中的依赖范围，以及 Modrinth 和 CurseForge 的游戏版本配置。
- 重新构建并在目标游戏版本中启动验证；重点检查新增或修改的箭、配方、渲染和相关行为。

若升级 Gradle 或 Fabric Loom，也要检查 Gradle Wrapper 和构建脚本是否需要同步调整。

## 按更新内容同步文档（按需）

- 新增、移除或改变玩家可见功能时，更新 `Readme.md`、`Readme_EN.md` 和相关说明。
- 更新功能说明或版本亮点时，同步写入本次 changelog。
- 项目简介发生变化时，更新 `docs/description.md`；仅在需要同步平台简介时调整发布配置。
- 待办事项变化时，更新中英文 README 中对应的待办列表。

## 发布前快速检查

- [ ] 本次代码、资源和数据变更已检查
- [ ] Mod 版本及依赖版本/范围已核对
- [ ] `fabric.mod.json`、Modrinth 和 CurseForge 版本配置已核对
- [ ] `docs/changelog.md` 已更新，旧记录已按顺序归档
- [ ] `.\gradlew.bat clean build` 成功，产物已检查
- [ ] 发布类型、目标游戏版本、依赖和凭据已核对
- [ ] 发布后平台信息和文件已验证
- [ ] README/项目简介已按需同步，提交中不含密钥
