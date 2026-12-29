# Erbium-Studio

Erbium 纯本地在线工坊（[studio.er.zct-studio.cn](https://studio.er.zct-studio.cn)），使用 [Astro](https://astro.build) 构建并部署于 GitHub Pages。

当前内置**在线图标包工坊**：支持上传资源包封面 `pack.png`、上传与重命名 PNG 图标、自制像素画板与 JSON / JSON5 源码双向实时同步、可选中英翻译，并纯本地一键打包下载可直接放进 Minecraft 的 `.zip` 资源包。

## Erbium 站点与仓库导航

| 项目 | 在线地址 | GitHub 仓库 | 许可证 | 说明 |
| --- | --- | --- | --- | --- |
| **Erbium** | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/erbium-ukm) · [Releases](https://github.com/ZCT-Studio/erbium/releases) | [ZCT-Studio/erbium](https://github.com/ZCT-Studio/erbium) | MPL-2.0 | Minecraft 现代键位管理模组、服务端插件与公共 API |
| **Erbium-Web** | [er.zct-studio.cn](https://er.zct-studio.cn) | [ZCT-Studio/erbium-web](https://github.com/ZCT-Studio/erbium-web) | Source-Available · All Rights Reserved | Erbium 官方网站首页 |
| **Erbium-Wiki** | [wiki.er.zct-studio.cn](https://wiki.er.zct-studio.cn) | [ZCT-Studio/erbium-wiki](https://github.com/ZCT-Studio/erbium-wiki) | 站点保留所有权利，文章 CC BY-SA 4.0 | Erbium 官方双语文档站 |
| **Erbium-Studio**（本仓库） | [studio.er.zct-studio.cn](https://studio.er.zct-studio.cn) | [ZCT-Studio/erbium-studio](https://github.com/ZCT-Studio/erbium-studio) | GNU AGPL-3.0 | 纯本地在线图标包工坊与辅助工具 |

## 本地开发

```bash
npm install
npm run dev
```

构建静态产物：

```bash
npm run build
```

## 许可说明

- 本仓库采用 **GNU Affero General Public License v3.0 (AGPL-3.0)**（详见 [LICENSE](LICENSE)）。
- 源自 Erbium 主项目的配色变量遵循 [MPL-2.0](https://github.com/ZCT-Studio/erbium/blob/main/LICENSE.md)。
- `public/proprietary/` 下的专有美术资源遵循 [public/LICENSE.md](public/LICENSE.md)。
