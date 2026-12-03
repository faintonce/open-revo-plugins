# OpenRevo Plugins

[中文](README.md) | English

> Official community plugin repository for OpenRevo — collecting, showcasing, and sharing community-built plugins, themes/skins, desktop widgets, and automation scripts.

> [!NOTE]
> **Repository Status**: This repository was just created and currently has no plugins yet. Contributions via Pull Request are warmly welcome — be one of the first builders of the OpenRevo plugin ecosystem!

---

## Plugin Directory

To avoid maintaining duplicate tables across two files, the single shared **Plugin Directory** is maintained in [`README.md`](README.md#插件目录-plugin-directory) (with bilingual column headers).

👉 **[View the Plugin Directory](README.md#插件目录-plugin-directory)**

When submitting a new plugin, please **also add a row for your plugin to the directory table in `README.md`** in the same PR.

---

## How to Submit a Plugin (Contributing via PR)

If you have built a plugin for OpenRevo, please follow these steps to submit it:

1. **Fork & Clone**
   Fork this repository to your GitHub account and clone it locally.
2. **Add Your Plugin Files**
   Create a folder named after your plugin `id` under `plugins/` (e.g. `plugins/<plugin-id>/`) containing:
   - A valid `manifest.json` (see the [Plugin Manifest Reference](https://github.com/faintonce/open-revo/blob/main/docs/plugins/manifest-reference.md)).
   - A `README.md` explaining what the plugin does, screenshots/previews, required permissions, supported models/systems, and `min_host_version`.
   - Do **not** commit build caches or dependencies (such as `node_modules/` or `target/`).
3. **Update the Plugin Directory**
   Edit the **Plugin Directory** table in [`README.md`](README.md#插件目录-plugin-directory) and append a row with your plugin's details.
4. **Open a Pull Request**
   Submit a PR against `main` and briefly describe:
   - What the plugin does and its `plugin_type` (`widget` / `skin` / `background` / `tab` / `slot` / `service` / `shell`);
   - Which OpenRevo version you tested it on.

---

## Submission Guidelines

- **Follow Sandbox & Permission Rules**: Declare all required hardware capabilities and system permissions honestly in `manifest.json` (`permissions`). Do not bypass the host security gateway.
- **Safety & Transparency**: No malicious code, hidden telemetry uploads, or unexplained closed-source binaries. If your plugin includes a `service` sidecar binary, please provide source code or reproducible build instructions.
- **License & Assets**: Make sure your code, fonts, icons, and wallpapers are properly licensed for open distribution. Including a `LICENSE` file inside your plugin folder is recommended.

---

## Developer Resources

- **Main Repository**: [faintonce/open-revo](https://github.com/faintonce/open-revo)
- **Plugin Developer Bible**: [OpenRevo Plugin & Extension Guide](https://github.com/faintonce/open-revo/blob/main/docs/plugins/README.md)
- **Manifest Specification**: [Plugin Manifest Reference (`manifest.json`)](https://github.com/faintonce/open-revo/blob/main/docs/plugins/manifest-reference.md)
- **Official Examples**: [OpenRevo Sample Plugins (`plugins_sample`)](https://github.com/faintonce/open-revo/tree/main/plugins_sample)
