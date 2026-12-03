# OpenRevo Plugins

中文 | [English](README_en.md)

> OpenRevo 社区插件生态仓库 —— 收录、展示与分享由社区开发者创作的各类 OpenRevo 插件、主题皮肤、桌面挂件与自动化脚本。

> [!NOTE]
> **仓库状态**：本仓库刚刚建立，目前尚未收录任何插件。欢迎各位开发者通过 Pull Request 提交你的作品，成为 OpenRevo 插件生态的首批共建者！

---

## 插件目录 (Plugin Directory)

> 提交新插件时，**请在同一个 PR 中顺手更新下方目录表格**，方便其他用户发现和安装你的插件。

| 插件名称 / Name | ID | 类型 / Type (`plugin_type`) | 简介 / Description | 作者 / Author | 目录 / Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *暂无插件，期待你的首个 PR！* | - | - | - | - | - |

<!--
添加示例（提交 PR 时请取消注释并按此格式追加到表格中）：
| EVA-01 能量核心 | `eva01-core` | `widget` | 异形拟态机甲桌宠挂件，支持结温呼吸与一键强冷切换 | @your-github-id | [eva01-core](plugins/eva01-core/) |
-->

---

## 如何提交你的插件 (Contributing via PR)

如果你已经完成了插件开发，欢迎按照以下步骤将其提交到本仓库：

1. **Fork 并克隆仓库**
   Fork 本仓库到你的 GitHub 账号，并克隆到本地。
2. **放置插件文件**
   在 `plugins/` 目录下创建以你的插件 `id` 命名的文件夹（例如 `plugins/<plugin-id>/`），并将插件文件放入其中：
   - 必须包含合法的 `manifest.json`（字段规范请参考 [插件清单权威规范](https://github.com/faintonce/open-revo/blob/main/docs/plugins/manifest-reference.md)）。
   - 建议附带一份 `README.md`，说明插件功能、预览截图、所需权限、适用机型/系统及最低兼容的宿主版本（`min_host_version`）。
   - 请勿提交临时构建缓存（如 `node_modules/`、`target/` 等）。
3. **更新本页目录**
   编辑本仓库根目录的 `README.md`，在上方 **插件目录** 表格中追加一行你的插件信息。
4. **发起 Pull Request**
   提交更改并向 `main` 分支发起 PR，在 PR 描述中简要说明：
   - 插件的核心功能与形态（`widget` / `skin` / `background` / `tab` / `slot` / `service` / `shell`）；
   - 你在哪个版本的 OpenRevo 上完成了实际测试。

---

## 收录基本准则

- **遵循沙盒与权限规范**：所有需要的硬件能力或系统权限必须在 `manifest.json` 的 `permissions` 中如实声明，禁止绕过宿主安全网关。
- **安全与透明**：严禁包含恶意代码、隐蔽遥测上传或未经说明的闭源可执行文件；若包含 `service` 伴随服务，需提供源码或可验证的构建说明。
- **版权合规**：确保代码、字体、图标与壁纸等素材拥有合法的开源或分发授权，建议在插件目录内附带 `LICENSE`。

---

## 开发参考资源

- **主项目仓库**：[faintonce/open-revo](https://github.com/faintonce/open-revo)
- **插件开发手册**：[OpenRevo 插件与扩展开发手册](https://github.com/faintonce/open-revo/blob/main/docs/plugins/README.md)
- **清单字段规范**：[插件清单权威规范 (`manifest.json`)](https://github.com/faintonce/open-revo/blob/main/docs/plugins/manifest-reference.md)
- **官方示例参考**：[OpenRevo 官方示例插件 (`plugins_sample`)](https://github.com/faintonce/open-revo/tree/main/plugins_sample)
